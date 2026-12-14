# Tailscale tunnel — how we got here

Notes from the session that connected the Raspberry Pi to the Steam Deck
over Tailscale. Written down because several steps were not obvious and
one of them was a genuinely weird ARMv7 bug.

## The shape of it

- **Pi 3 Model B** at home, running Mosquitto on 8883 (TLS + password + ACL).
- **Steam Deck** (SteamOS, immutable) running Tailscale inside an Ubuntu
  Distrobox container in **userspace networking mode**.
- The Pi runs Tailscale normally (kernel TUN, systemd service).
- The Deck reaches the Pi over the tailnet and validates the broker's TLS
  certificate properly — no `--insecure`.


## Gotchas hit along the way

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `apt-get update`: `Method https has died unexpectedly! Sub-process https received a segmentation fault` | `apt`'s HTTPS helper crashing on ARMv7 | Bypass apt: install Tailscale from the static tarball |
| `wget`: `Illegal instruction` | GnuTLS trying CPU crypto extensions the Pi 3's Cortex-A53 doesn't have | `GNUTLS_CPUID_OVERRIDE=0x1` |
| `dpkg`: `Structure needs cleaning` | ext4 corruption on the SD card | `sudo touch /forcefsck` → reboot (or `fsck.ext4 -f` the card on another Linux machine). Then repair dpkg state |
| `tailscaled.service` fails: `Result: resources` | Missing `/etc/default/tailscaled` and binaries in the wrong path | Copy `tailscaled.defaults` → `/etc/default/tailscaled`, binaries → `/usr/sbin/` |
| `mosquitto_pub -h raspberrypi.tailXXXX.ts.net`: `Lookup error` | MagicDNS names not resolvable from inside the Distrobox container | Use the Tailscale IP (`100.x.y.z`) directly, or add an `/etc/hosts` entry |
| `ALL_PROXY=socks5://... mosquitto_pub` hangs | `mosquitto_pub` doesn't read `ALL_PROXY` | Use Mosquitto's own `--proxy socks5://localhost:1055` |
| TLS: `IP address mismatch` / `certificate verify failed` | New connection name (Tailscale IP / MagicDNS name) not in the server cert's SAN | Regenerate `server.crt` with the Tailscale IP + name in the SAN |
| Local `-h localhost` test breaks after SAN regeneration | `DNS:localhost` was dropped from the SAN | Add it back, plus `IP:127.0.0.1` |

## Pi: install Tailscale from the static tarball

The apt repo segfaults on this Pi 3, so we use the static binaries, which is the path Tailscale provides for exactly this situation.

```bash
# On the Pi
cd /tmp
wget https://pkgs.tailscale.com/stable/tailscale_1.106.5_arm.tgz
tar xvf tailscale_1.106.5_arm.tgz
cd tailscale_1.106.5_arm

# The systemd unit expects binaries in /usr/sbin and a defaults file
sudo cp tailscale tailscaled /usr/sbin/
sudo cp systemd/tailscaled.service /etc/systemd/system/
sudo cp systemd/tailscaled.defaults /etc/default/tailscaled

# State and runtime directories
sudo mkdir -p /var/lib/tailscale /run/tailscale /var/cache/tailscale
sudo chown root:root /var/lib/tailscale /run/tailscale /var/cache/tailscale

sudo systemctl daemon-reload
sudo systemctl enable --now tailscaled
sudo systemctl status tailscaled        # expect: active (running)

sudo tailscale up                       # open the printed URL to authenticate
tailscale status                        # both nodes should show up
```

If `wget` on the Pi dies with `Illegal instruction`, prefix it:

```bash
GNUTLS_CPUID_OVERRIDE=0x1 wget https://pkgs.tailscale.com/stable/tailscale_1.106.5_arm.tgz
```

To make that permanent:

```bash
echo 'GNUTLS_CPUID_OVERRIDE=0x1' | sudo tee -a /etc/environment
```

## Deck: Tailscale inside the Ubuntu Distrobox container

SteamOS is immutable and doesn't do systemd as PID 1 from inside a container, so Tailscale runs in **userspace networking mode** in the Ubuntu Distrobox box.

```bash
# Inside the Ubuntu container
curl -fsSL https://tailscale.com/install.sh | sh


# Userspace mode: no TUN device, exposes a SOCKS5 proxy on localhost:1055
sudo tailscaled --tun=userspace-networking --socks5-server=localhost:1055 --outbound-http-proxy-listen=localhost:1055 &

sudo tailscale up    # authenticate
tailscale status     # Deck + Pi should both be listed
```

**Userspace mode means normal apps can't route to tailnet addresses on their own.** Mosquitto has a `--proxy` flag for this:

```bash
mosquitto_pub -h 100.94.177.18 -p 8883 \
  --cafile ./broker/certs/ca.crt \
  --proxy socks5h://localhost:1055 \
  -u allotment-box1 -P 'password' \
  -t 'allotment/box1/telemetry' -m '{"s":4,"v":3.9}'
```

Notes:
- `ALL_PROXY` does **not** work with `mosquitto_pub`, it needs `--proxy`.
- `socks5h://` lets the proxy resolve hostnames; `socks5://` resolves locally.
- If the proxy resets the connection, check `tailscale ping 100.94.177.18` first, it's usually a tailnet connectivity issue, not Mosquitto.

## Certificate SAN for the tailnet

The broker's `server.crt` originally had only `raspberrypi.local` and the LAN IP.
Connecting via the Tailscale IP or MagicDNS name failed TLS verification until the SAN was updated.

On the Pi, in `~/broker/certs/`:

```bash
cat > tailscale-san.ext <<'EOF'
subjectAltName = DNS:localhost, DNS:raspberrypi.local, DNS:<machine>.<tailscalenamespace>.ts.net, IP:127.0.0.1, IP:192.168.0.24, IP:<tailscaleip>
EOF

openssl x509 -req -in server.csr \
  -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out server.crt -days 3650 \
  -extfile tailscale-san.ext

sudo cp server.crt /etc/mosquitto/certs/server.crt
sudo chown mosquitto:mosquitto /etc/mosquitto/certs/server.crt
sudo chmod 644 /etc/mosquitto/certs/server.crt
sudo systemctl restart mosquitto
```

Verify the SAN:

```bash
openssl x509 -in /etc/mosquitto/certs/server.crt -noout -ext subjectAltName
```

`DNS:localhost` and `IP:127.0.0.1` must stay in the list or local loopback tests break.
The tailnet IP and MagicDNS name let remote clients verify properly without `--insecure`.

## Test it

From the Deck, inside the Ubuntu container:

```bash
# Subscribe as ingest
mosquitto_sub -h 100.94.177.18 -p 8883 \
  --cafile ./broker/certs/ca.crt \
  --proxy socks5h://localhost:1055 \
  -u ingest -P 'ingestpassword' \
  -t 'allotment/#' -v

# In another terminal, publish as the box
mosquitto_pub -h 100.94.177.18 -p 8883 \
  --cafile ./broker/certs/ca.crt \
  --proxy socks5h://localhost:1055 \
  -u allotment-box1 -P 'boxpassword' \
  -t 'allotment/box1/telemetry' -m '{"s":45,"v":3.9}'
```

The subscriber should print the message. No `--insecure` anywhere.

## What this does and doesn't solve

- Deck (and any tailnet device) can reach Mosquitto over TLS with full
  certificate verification.
- No ports forwarded on the router. No home IP exposed.
- The cellular sensor box is **not** a tailnet device. It will not have
  a Tailscale client. Exposing Mosquitto to it needs a different mechanism
  (Funnel + MQTT over WebSocket on 443/8443).

## References

- Tailscale static binaries: <https://pkgs.tailscale.com/stable/#static>
- `deck-tailscale` (SteamOS system-extension install): <https://github.com/diericx/deck-tailscale>
- Tailscale userspace networking: <https://tailscale.com/kb/1112/userspace-networking>