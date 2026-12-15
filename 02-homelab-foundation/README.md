# 02 · Homelab Foundation: DNS, HTTPS, Reverse Proxy & Monitoring

> **Status: Phases 1–2 done.** Next: a password vault and a custom dashboard (see [What's next](#whats-next)).

My homelab had grown the way most do: a Proxmox server, a few VMs, some Raspberry Pis, and a list of IP addresses and ports I kept forgetting. This project rebuilt the base layer the way an IT team would. Every device has a name, every web app has a trusted HTTPS address, the always-needed services survive the main server being off, and the whole config lives in Git.

## Why I built it

The first instinct is a spreadsheet of IPs and passwords, which is exactly what I'd flag at work. I wanted to keep **where things are** separate from **how you log in**, and to practice the pieces that show up in sysadmin, cloud and DevOps job postings: DNS, certificates, reverse proxies, monitoring, secrets handling and infrastructure-as-code.

## Architecture

```
                         Internet
                            │
                   UniFi Dream Router 7
          DHCP reservations · local DNS (home.arpa + lab subdomain)
                            │
        ┌───────────────────┴─────────────────────┐
   pi01 (Raspberry Pi 4, always on)        pve01 (Proxmox, "workshop", often off)
    ├── Nginx Proxy Manager                  ├── Home Assistant VM*
    │     wildcard Let's Encrypt cert        ├── Docker LXC (experiments)
    ├── Homepage dashboard                   └── Windows AD lab (see 01)
    └── Uptime Kuma monitoring
```

\*Home Assistant has since moved to pi01 so the smart home stays up when the server is off. See [03 · Living Room Hub](../03-living-room-hub/).

Every web UI is reached at `https://<service>.lab.<my-domain>`. Local DNS sends all of those names to the proxy on pi01, and the proxy forwards each one to the right machine and port.

**Design choices**
- **Always-on vs workshop split.** The Proxmox server is loud and power-hungry, so it's off most of the time. Anything that must always work (the proxy, the dashboard and monitoring) runs on a low-power Pi.
- **IPs only in one place.** Addresses are set as DHCP reservations on the router and nowhere else. Devices stay on DHCP.
- **`home.arpa` for device names.** RFC 8375 reserves it for home networks, so it never clashes with a real domain, and it avoids `.local`, which breaks Apple's mDNS.
- **A subdomain of a domain I own for services**, with records that exist only on my local DNS. Nothing is published to the internet.
- **CNAMEs to a single proxy host name**, not separate A records. Moving the proxy from the server to the Pi took one edit per record, and no record had to be rebuilt.
- **Naming scheme `<type><number>`** (pi01, pve01, docker01, jetson01). Name = DNS record = hostname.
- **Rule:** a service isn't "live" until it has a DNS name, is on the dashboard, and is in the Git repo.

## What I did

### Phase 1: Names and an inventory
- Took inventory of every VM and container, and wrote down what each one ran.
- Deleted two empty Kubernetes (k3s) VMs after confirming an Ansible playbook could rebuild them.
- Gave every device a fixed IP and a local DNS name.

### HTTPS with a real certificate
- Moved my domain's DNS from the registrar to **Cloudflare**, keeping registration where it was. The registrar's API needed a minimum spend and an IP allow-list, which breaks on a home connection whose IP changes. Before the switch I checked that the email (MX/SPF/DKIM) records came across.
- Created a Cloudflare API token limited to **editing DNS on that one zone**.
- Issued a **wildcard Let's Encrypt certificate** through a **DNS-01 challenge** in Nginx Proxy Manager. No ports are open to the internet, and it renews automatically.

### Reverse proxy
- Put Snipe-IT, an ADS-B flight tracker, Portainer, Proxmox and Home Assistant behind **Nginx Proxy Manager**, each with a clean HTTPS name and no ports to remember.

### Phase 2: Move the foundation to the always-on Pi
- Stood up a fresh proxy on the Pi, reissued the certificate and recreated the proxy hosts, with the old proxy kept as a fallback.
- **Cut over** by repointing the CNAMEs, then **tested by powering off the server.** The dashboard stayed up, and only the server's own services showed as down.
- Added **Uptime Kuma** with HTTP, ping and certificate-expiry monitors. The server's services sit in a "Workshop" group with no alerts, since they're off on purpose.
- Built a **Homepage** dashboard showing live Pi stats, Proxmox VM counts (via a read-only `PVEAuditor` API token) and Kuma status.
- Put the configs in a **private Git repo**. Before the first commit, I moved secrets out of the YAML files into `.env` files that are excluded by `.gitignore`.

## Problems I hit and how I fixed them

| Symptom | Cause | Fix |
|---|---|---|
| DNS name resolved but the page wouldn't load | DNS has no concept of ports; Proxmox listens on 8006 | Use the port, or put it behind the proxy |
| Snipe-IT redirected to its old IP with an SSL error | `APP_URL` still pointed at `http://<ip>:8080` | Found the compose folder via `docker inspect` labels, then fixed `.env` and recreated the container |
| Proxmox: "redirected too many times" | Proxy forwarded over HTTP; Proxmox redirected back to HTTPS | Forward with scheme `https` and turn on WebSockets for the console |
| Home Assistant: 400 Bad Request behind the proxy | HA only trusts proxies it knows | Add the proxy's IP to `trusted_proxies` |
| Dashboard showed the Pi's stats twice | The `resources` widget only reads the host it runs on | Show the server through the Proxmox API widget with a read-only token |
| Proxmox widget showed 0/0 VMs | Token permission not propagated | Grant `PVEAuditor` at `/` with propagate on |
| "expected a single document in the stream" | Two `---` lines in a YAML file | Remove the extra document marker |

## What I learned
- **DNS only maps names to IPs.** Ports, TLS and routing to the right app are the reverse proxy's job.
- **DNS-01 vs HTTP-01 challenges:** wildcard certificates require DNS-01, which also means nothing has to be exposed to the internet.
- **A wildcard cert doesn't cover the bare name.** `*.lab.example` and `lab.example` both have to be on the certificate.
- **Least privilege for API tokens:** scope them to one zone or a read-only role, so each one can be revoked on its own.
- **Monitoring can't watch itself.** If the Pi dies, Kuma dies with it, so an external check is on the to-do list.
- **Test the failure case.** Turning the server off proved the always-on design actually worked.

## What's next
- Move the Pi to an SSD, then self-host **Vaultwarden** for credentials.
- Alerts from Kuma (ntfy or Discord), plus an external check for the Pi.
- Replace Homepage with **my own dashboard**: a Python backend that reads the Proxmox, UniFi, Home Assistant and Kuma APIs, with a clean Apple-style front end.
- A local, read-only "Jarvis" assistant on a Jetson Orin Nano that answers questions about the lab through that backend.

## Skills demonstrated
DNS (local zones, CNAMEs, `home.arpa`) · TLS / Let's Encrypt (DNS-01, wildcard) · Cloudflare · Nginx Proxy Manager / reverse proxy · Docker Compose · Proxmox API · Uptime Kuma monitoring · Raspberry Pi (ARM64) · Git / secrets hygiene · troubleshooting
