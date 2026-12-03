# vps-builder

Deploy a Remnawave / Xray node to a VPS with Ansible.

## Setup

Create the local environment file and fill in the values:

```bash
cp .env.example .env
```

`.env` is local only and is not cloned from the repository, so create it on every machine.
Save it as UTF-8 without BOM. CRLF line endings are handled by `run.sh`.

| Variable | Purpose |
| --- | --- |
| `VPS_HOST` | Server IP address |
| `VPS_USER` | SSH user |
| `VPS_PASSWORD` | SSH password |
| `DOMAIN_NAME` | Domain for the SSL certificate |
| `ADMIN_EMAIL` | Email for Let's Encrypt |
| `NODE_SECRET_KEY` | Node secret key from the Remnawave panel |
| `CLOUDFLARE_API_TOKEN` | Optional. Cloudflare token for automatic DNS records |

Keep passwords and keys in single quotes (`VPS_PASSWORD='...'`) so bash does not interpret backslashes.

## Run

Run from WSL, Linux, or macOS (native Windows is not supported as an Ansible controller):

```bash
chmod +x run.sh
./run.sh
```

`run.sh` loads `.env` and runs `ansible-playbook -i hosts.ini playbook.yml`. Extra arguments are passed through, for example `./run.sh --check`.

## Cloudflare DNS

With `CLOUDFLARE_API_TOKEN` set, the playbook manages the A record of `DOMAIN_NAME` (for example `pl01.example.com`), so there is no need to open the Cloudflare dashboard.

Create a separate token for this project: dash.cloudflare.com → **My Profile** → **API Tokens** → **Create Token** → template **Edit zone DNS** → pick your domain in **Zone Resources**.

- The record is created, or rewritten to `VPS_HOST` (an IPv4 address), as DNS only (grey cloud) with TTL 60. Other A records of the same name are deleted.
- Moving a node to a new server: change `VPS_HOST` (and the SSH credentials), keep `DOMAIN_NAME`, run `./run.sh`.
- AAAA records are not touched. Remove a stale one by hand, otherwise the certificate request may fail.

Without the token, set the A record by hand.

## Changing the domain

1. Without a Cloudflare token, point the new domain's DNS A record to the VPS **before** running (certbot standalone needs it).
2. Update `DOMAIN_NAME` in `.env`.
3. In the Remnawave panel, update the domain and certificate paths (`/etc/letsencrypt/live/<new-domain>/...`) in the node's Xray profile.
4. Run `./run.sh`.

The playbook issues a new certificate, then deletes certificates for every other domain (`certbot delete`, including renewal configs) and restarts `remnanode`. If the domain hasn't changed, these steps are skipped.

With a Cloudflare token, the old domain's A record is deleted too, if it points to this server. Old domains are found by the certificates on the server, so when you change the server and the domain at once, delete the old record by hand.

## macOS

Install Ansible and `sshpass` (needed for password-based SSH on older Ansible versions):

```bash
brew install ansible sshpass
```

The full `ansible` package includes `community.general`, which provides the `ufw` module. If you use `ansible-core` instead, install the collection:

```bash
ansible-galaxy collection install community.general
```

`run.sh` works with the system bash 3.2 on macOS.

## Security

`.env` is listed in `.gitignore` and must never be committed or uploaded manually.
