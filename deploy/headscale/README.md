# Personal two-phone control server

One Linux host runs Headscale 0.29.9 and its embedded DERP relay. The two registered Android phones try direct encrypted WireGuard connectivity first. When relay is required, encrypted packets traverse our DERP. The designated phone (not the server) is the internet exit node.

## Deploy

Prerequisites: Docker Engine with Compose v2, a dedicated public IPv4 address (static IP recommended), and a hostname with a DNS-only A record pointing to it. No HTTP proxy on this hostname. Allow inbound TCP 443, TCP 80 (Let's Encrypt HTTP-01), and UDP 3478 (STUN). Restrict SSH to the administrator; do not expose the administration socket, metrics, or gRPC ports. Use an unprivileged container's high internal HTTP(S) ports via the published host ports.

From this directory:

1. Copy `config.example.yaml` to `config.yaml`; change both occurrences of `vpn.example.com` and the example IPv4 `192.0.2.10`. Leave IPv6 blank unless it is publicly reachable.
2. Run `docker compose config --quiet` and `docker compose run --rm headscale configtest`.
3. Run `docker compose up -d`. Check `docker compose logs headscale` and verify `curl --fail https://YOUR_HOSTNAME/health` from outside the server (valid TLS required). Never bypass TLS validation.

## Register two phones only

Use a single personal Headscale user. Create one single-use auth key at a time (defaults: one hour, not reusable):

```sh
docker compose exec headscale headscale users create personal
docker compose exec headscale headscale users list
# Replace USER_ID with the numeric ID from the list.
docker compose exec headscale headscale preauthkeys create --user USER_ID
```

On the first phone, in the Android app account settings select an alternate server, enter the HTTPS URL, then choose the auth-key login and enter the key privately. Repeat the key generation and login on the second phone. Never commit keys or share them in issues or logs. Do not approve any other registrations.

On the gateway phone enable the exit-node advertisement. Identify that phone in the server's route list and approve its exit route only (the IPv6 default route is approved with IPv4):

```sh
docker compose exec headscale headscale nodes list
docker compose exec headscale headscale nodes list-routes
# Replace NODE_ID with the gateway phone's numeric ID.
docker compose exec headscale headscale nodes approve-routes --identifier NODE_ID --routes 0.0.0.0/0
```

On the client phone select the gateway as the exit node and use the Android per-app routing settings. Validate on two physical phones: correct external IP for selected apps, unaffected excluded apps, DNS, gateway unavailability, and reconnect. Check direct connectivity and relay fallback separately; this is not a claim of tested functionality.

## Operations

The named volume holds the SQLite database, server keys, and ACME certificates. Keep it through restarts and upgrades; never run `docker compose down -v` unless intentionally deleting the tailnet. Back it up securely with the service stopped before upgrades. Headscale admins control registrations; the default policy permits peer traffic between registered nodes. DERP verifies registered clients. Only the private DERP is advertised, so a server outage can affect connection and relay availability. A relay-heavy workload can consume substantial cloud transfer bandwidth.

No hosting resources or DNS are created by these files. Configuration validation and end-to-end testing are required during deployment.

Official references:
- https://github.com/juanfont/headscale/blob/v0.29.9/config-example.yaml
- https://headscale.net/stable/ref/derp/
- https://headscale.net/stable/ref/tls/
- https://headscale.net/stable/usage/connect/android/
- https://headscale.net/stable/ref/routes/
