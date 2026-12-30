# Personal two-phone control server

One Linux host runs Headscale 0.29.9 and its embedded DERP relay. The two registered Android phones try direct encrypted WireGuard connectivity first. When relay is required, encrypted packets traverse our DERP. The designated phone (not the server) is the internet exit node.

## Deploy

Prerequisites: Docker Engine with Compose v2, a dedicated public IPv4 address (static IP recommended), and a hostname with a DNS-only A record pointing to it. No HTTP proxy on this hostname. Allow inbound TCP 443, TCP 80 (Let's Encrypt HTTP-01), and UDP 3478 (STUN). Restrict SSH to the administrator; do not expose the administration socket, metrics, or gRPC ports. Use an unprivileged container's high internal HTTP(S) ports via the published host ports.

From this directory:

1. Copy `config.example.yaml` to `config.yaml`; change both occurrences of `vpn.example.com` and the example IPv4 `192.0.2.10`. Leave IPv6 blank unless it is publicly reachable.
2. Run `docker compose config --quiet` and `docker compose run --rm headscale configtest`.
3. Run `docker compose up -d`. Check `docker compose logs headscale` and verify `curl --fail https://YOUR_HOSTNAME/health` from outside the server (valid TLS required). Never bypass TLS validation.

## Shared server with existing Caddy

Use this alternative when the server already hosts HTTPS services. It does not replace the standalone deployment above. The existing Caddy stays responsible for TCP 80/443 and certificates, and Headscale publishes only STUN on UDP 3478.

1. Verify resource headroom (CPU, RAM, traffic allowance), that UDP 3478 is free and allowed in the host/provider firewall, and that the service will not interfere with existing sites. Obtain operator approval before changing production.
2. Add a DNS-only A record for the chosen hostname pointing at the server's public IPv4. Do not use an HTTP CDN proxy or tunnel for this endpoint.
3. Copy `config.example.yaml` to `config.shared.yaml`; replace the server URL hostname and DERP example IPv4. Set `listen_addr: 0.0.0.0:8080` and `tls_letsencrypt_hostname: ""`. Leave both manual TLS paths empty: Caddy terminates TLS, not Headscale. Ensure the config file is readable inside the capability-restricted container (e.g. mode `0644` for this non-secret configuration; never put auth keys in this file).
4. Have the administrator create the dedicated bridge network `personal-headscale-proxy` and attach **only** Headscale and the existing Caddy (use the external network in the persistent Caddy Compose specification; plan a live network attachment and graceful configuration reload, not an unplanned production container recreation). Do not join the ERP or database networks or mount the Docker socket. Verify private production container addresses/ports are inaccessible from the new service; enforce any necessary host firewall rules.
5. Use the separate Compose project:
   ```sh
   docker compose -f compose.shared.yaml config --quiet
   docker compose -f compose.shared.yaml run --rm headscale configtest
   docker compose -f compose.shared.yaml up -d
   ```
6. Adapt `Caddyfile.example` to the approved hostname as a separate virtual host. Validate the complete Caddy configuration and reload gracefully. Check the new HTTPS health endpoint and the existing production sites; roll back only the new virtual host/service if checks fail. Make the Caddy network and site configuration persistent through future production deployments.
7. Register the two phones as below, using `docker compose -f compose.shared.yaml exec headscale headscale ...` for the CLI.

Initial limits are 0.5 CPU and 512 MiB RAM; these are trial limits, not capacity guarantees. Monitor CPU/memory, traffic and production health during direct and DERP-relayed connections. Docker network separation does not grant VM-grade isolation; confirm firewall boundaries and restrict DERP to registered nodes. The host is not configured as an exit node.

To stop the trial, stop only this Compose project (no volume deletion). Remove its virtual host from Caddy via a validated graceful reload if reverting. Leave existing services and their networks untouched.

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
- https://headscale.net/stable/ref/integration/reverse-proxy/
- https://github.com/juanfont/headscale/blob/v0.29.9/config-example.yaml
- https://headscale.net/stable/ref/derp/
- https://headscale.net/stable/ref/tls/
- https://headscale.net/stable/usage/connect/android/
- https://headscale.net/stable/ref/routes/
