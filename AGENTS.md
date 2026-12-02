# AGENTS.md — Usenet Stack

This repo is a Docker Compose stack deployed via Portainer (endpoint ID 12) to `usenet.evilcouncil.org`.

## Architecture

| Service     | Image                          | Port | Domain                        |
|-------------|--------------------------------|------|-------------------------------|
| traefik     | traefik:v3.2                   | 80/443 | —                            |
| prowlarr    | linuxserver/prowlarr           | 9696 | prowlarr.evilcouncil.org      |
| nzbget      | linuxserver/nzbget             | 6789 | nzbget.evilcouncil.org        |
| sonarr      | linuxserver/sonarr             | 8989 | sonarr.evilcouncil.org        |
| radarr      | linuxserver/radarr             | 7878 | radarr.evilcouncil.org        |
| lidarr      | linuxserver/lidarr             | 8686 | lidarr.evilcouncil.org        |
| navidrome   | deluan/navidrome               | 4533 | navidrome.evilcouncil.org     |

- **Reverse proxy**: Traefik on the `traefik` network, routes to `usenet_management_default` (external).
- **TLS**: Let's Encrypt DNS-01 via Cloudflare. Token from `CF_DNS_API_TOKEN` env var. Certs stored in `acme.json` (gitignored).
- **Download sharing**: `/srv/nzbget-data` is bind-mounted into nzbget (writes), sonarr, radarr, and lidarr (read).
- **Media mounts** (host paths):
  - Sonarr → `/media/autofs/nas/video/TV_Shows`
  - Radarr → `/media/autofs/nas/video/Films`
  - Lidarr → `/media/autofs/nas/audio`
  - Navidrome → `/media/autofs/nas/audio` (ro)
- **Config dirs** (all on host under `/srv/`): prowlarr, nzbget, sonarr, radarr, lidarr, navidrome.
- **Startup order**: sonarr, radarr, lidarr depend on prowlarr + nzbget.

## Gotchas

- **`acme.json` contains Let's Encrypt private keys** — always gitignored. Never commit.
- **Image pinning**: All services pinned to specific versions. Update by checking upstream releases.
- **Media mounts reference the NAS via autofs** — if the NAS is unreachable, containers that mount those paths may hang on startup.

## Operational notes

- Deployed as a Portainer stack to endpoint ID 12 (`usenet.evilcouncil.org`).
- No build, test, lint, or CI steps — edits to `docker-compose.yml` are the only change surface.
- Logging: all containers use `json-file` driver capped at 10m × 5–10 files.
