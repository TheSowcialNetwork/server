# certs

Everything here is gitignored. You generate it on the Pi, it stays on the Pi,
and it never goes into a repo. 
If you're reading this in a fresh clone, the folder should be empty.

## What you'll end up with

| File | What it is | Who needs it |
| :--- | :--- | :--- |
| `ca.key` | The CA private key | You, kept secret. Never leaves the Pi |
| `ca.crt` | The CA certificate | The broker **and** every client |
| `server.key` | The broker's private key | The broker only |
| `server.crt` | The broker's certificate | The broker only |
| `client.key` / `client.crt` | Optional per-device certs | Only if you set `require_certificate true` |

The CA is the root of trust. The broker presents `server.crt`, the client
checks it against `ca.crt`. If you enable client certificates, the broker
checks the client's cert against the same CA.

**Never commit `ca.key` or `server.key`.** If either leaks, anyone can
impersonate your broker.

## Generate everything

Run from the `broker/certs/` directory on the Pi.

**1. The CA**

```bash
openssl genrsa -out ca.key 2048
openssl req -new -x509 -days 3650 -key ca.key -out ca.crt -subj "/CN=The Sowcial Network CA"
```

Ten years is fine for a hobby CA. Write the CA key down nowhere, if you lose it, you regenerate everything and update every client.

**2. The server key and certificate**

Replace the `CN` and the SANs with your actual broker hostname. If you're using a tunnel, the hostname the sensor box connects to is what matters.

```bash
openssl genrsa -out server.key 2048
openssl req -new -key server.key -out server.csr -subj "/CN=raspberrypi.local"

openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key \
  -CAcreateserial -out server.crt -days 3650 \
  -extfile <(printf "subjectAltName=DNS:raspberrypi.local,DNS:localhost,IP:192.168.0.24")
```

Modern TLS clients ignore the `CN` field and check the subject alternative names.
If the hostname the client connects to isn't in the SAN, you get a certificate error that looks like a config problem but isn't.

**3. Optional: a client certificate per device**

Only needed if you set `require_certificate true` in `mosquitto.conf`.
This is a strong extra layer because a client without a valid cert can't even complete the TLS handshake.

```bash
openssl genrsa -out allotment-box1.key 2048
openssl req -new -key allotment-box1.key -out allotment-box1.csr \
  -subj "/CN=allotment-box1"
openssl x509 -req -in allotment-box1.csr -CA ca.crt -CAkey ca.key \
  -CAcreateserial -out allotment-box1.crt -days 3650
```

Do this per device, with a distinct `CN`. Then you can revoke one device without touching the others.

**4. Permissions**

Mosquitto runs as the `mosquitto` user and must be able to read the server key.
The safest arrangement:

```bash
sudo chown mosquitto:mosquitto server.key server.crt ca.crt
sudo chmod 640 server.key
sudo chmod 644 server.crt ca.crt
```

If you see `unable to load server key` in the logs, this is why. `chmod 644` on the key is the quick fix; `640` with the right owner is the better one.

## Pointing Mosquitto at them

In `mosquitto.conf`:

```
cafile   /etc/mosquitto/certs/ca.crt
certfile /etc/mosquitto/certs/server.crt
keyfile  /etc/mosquitto/certs/server.key

# only if you're using client certs
# require_certificate true
```

Copy the files to `/etc/mosquitto/certs/` and restart the broker.

## Copying the CA to clients

Every client needs `ca.crt` and nothing else. The sensor box gets `ca.crt` plus, if you're using client certs, its own `.crt` and `.key`.
Your Go ingestion service and your laptop's `mosquitto_sub` get `ca.crt`.

`ca.crt` is public. It's safe to copy around, email to yourself, or put on a USB stick. `ca.key` is not, and never leaves the Pi.

## Testing

```bash
mosquitto_sub -h raspberrypi.local -p 8883 --cafile ca.crt \
  -u ingest -P 'yourpassword' -t 'allotment/#' -v
```

If this works, TLS is configured correctly.
If it fails with a certificate error, check the SAN line first (nine times out of ten the hostname you're connecting to isn't in it).

## Renewal

These certs are valid for ten years. When they expire:

1. Regenerate `server.crt` from the existing `ca.crt` and `ca.key`.
2. Restart Mosquitto.
3. Clients don't need to change because the CA is the same.

You only need to regenerate the CA if `ca.key` is compromised, which means updating every client.
That's the expensive one, which is why `ca.key` stays on the Pi.

## Rules

- **`ca.key` never leaves the Pi.** Not in a repo, not in a backup on a cloud drive, not in a chat message.
- **`server.key` is readable only by the `mosquitto` user.**
- **One client cert per device** if you're using them. Never share.
- **The SAN must contain the hostname the client actually connects to.**


## Expose the box to the world

Do not open the port 8883 on you router and fdorward it to the PI, prefer to use a tunnel service like Cloudflare Tunnel (not sponsored)

Setup guide: https://developers.cloudflare.com/tunnel/
