# broker

Mosquitto on a Raspberry Pi.
This is the thing the sensor box talks to.
This is pretty standard mosquitto configuration.

## What's here

| File | Purpose |
| :--- | :--- |
| `mosquitto.conf` | Listener on 8883 with TLS, anonymous access off, password file |
| `aclfile` | Topic permissions per client |
| `setup.sh` | Installs Mosquitto and copies the config into place |
| `certs/` | Where your certificates live (gitignored) |

Nothing in this folder contains a real credential or hostname.
Those live only on the Pi.

## Setup

**1. Install**

```bash
sudo apt update && sudo apt install mosquitto mosquitto-clients -y
```

**2. Create the users**

One for the sensor box, one for the ingestion service.
Never share a credential between them.

```bash
sudo mosquitto_passwd -c /etc/mosquitto/passwd allotment-box1
sudo mosquitto_passwd /etc/mosquitto/passwd ingest
```

**3. Generate certificates**

Self-signed is fine for a private project.
See `certs/README.md` for the `openssl` commands.
You need a CA, a server cert, and optionally a client cert per device.

**4. Install the config**

```bash
sudo cp mosquitto.conf /etc/mosquitto/conf.d/
sudo cp aclfile /etc/mosquitto/
sudo systemctl restart mosquitto
sudo systemctl status mosquitto
```

If anything goes wrong, check the logs:

```bash
sudo cat /var/log/mosquitto/mosquitto.log
sudo journalctl -u mosquitto -f
```

Check your config:

```bash
sudo mosquitto -c /etc/mosquitto/mosquitto.conf -v
sudo mosquitto -c /etc/mosquitto/conf.d/mosquitto.conf -v
```

**5. Test with TLS**

```bash
mosquitto_sub -h localhost -p 8883 --cafile certs/ca.crt -u ingest -P 'yourpassword' -t 'allotment/#' -v
```

In another terminal:

```bash
mosquitto_pub -h localhost -p 8883 --cafile certs/ca.crt -u allotment-box1 -P 'otherpassword' -t 'allotment/box1/telemetry' -m '{"s":45,"v":3.9}'
```

The subscriber should print the message.

## Exposing it

**Do not forward port 8883 on your router.** 
Use an outbound tunnel instead (Tailscale Funnel or Cloudflare Tunnel). 
This means no port is open and your home IP is never exposed. 
The sensor box, and all other clients, connect to the tunnel hostname, not to your house.

## Rules

- **Port 1883 never faces the internet.** It's plaintext. Credentials and
  payloads go over the wire in the clear.
- **`allow_anonymous false` always.** An open broker is an open door.
- **One credential per client.** If one is compromised, revoke it without
  touching the others.
- **Rotate by restarting.** `mosquitto_passwd` then
  `sudo systemctl restart mosquitto`. Takes a minute.

## Troubleshooting

| Symptom | Cause |
| :--- | :--- |
| `Connection refused` on 8883 | Mosquitto isn't running, or the listener didn't load |
| `unable to load server key` | The key file isn't readable by the `mosquitto` user. `chmod 644` the key |
| `not authorised` | ACL doesn't match the topic. Check the `#` wildcard |
| Works locally, not via tunnel | The tunnel is forwarding to 1883, not 8883. Check the tunnel config |

## Licence

AGPL-3.0, same as the rest of the server repo. See [../LICENSE](../LICENSE).