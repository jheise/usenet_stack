# AGENTS.md — Usenet Stack

This repo is a Docker Compose stack deployed as a Portainer GitOps stack (endpoint ID 12) to `usenet.evilcouncil.org`.

## Architecture

| Service          | Image                      | Port           |
|------------------|----------------------------|----------------|
| prowlarr         | linuxserver/prowlarr       | 9696           |
| nzbget           | linuxserver/nzbget         | 6789           |
| sonarr           | linuxserver/sonarr         | 8989           |
| radarr           | linuxserver/radarr         | 7878           |
| lidarr           | linuxserver/lidarr         | 8686           |
| navidrome        | deluan/navidrome           | 4533           |
| exportarr-sonarr | ghcr.io/onedr0p/exportarr  | 10.1.0.11:9707 |
| exportarr-radarr | ghcr.io/onedr0p/exportarr  | 10.1.0.11:9708 |
| exportarr-lidarr | ghcr.io/onedr0p/exportarr  | 10.1.0.11:9709 |
| nzbget-exporter  | frebib/nzbget-exporter     | 10.1.0.11:9452 |

- **Networking**: All services share `usenet_management_default` (external bridge) for inter-container DNS and publish their direct ports on `usenet.evilcouncil.org` (`10.1.0.11`). Exporters talk to `sonarr`, `radarr`, `lidarr`, and `nzbget` over Docker DNS on this network.
- **Exporter secrets**: Provided via Portainer stack environment variables (`SONARR_API_KEY`, `RADARR_API_KEY`, `LIDARR_API_KEY`, `NZBGET_USERNAME`, `NZBGET_PASSWORD`, sourced from Infisical `prod`) — never committed to Git.
- **Download sharing**: `/srv/nzbget-data` is bind-mounted into nzbget (writes), sonarr, radarr, and lidarr (read).
- **Media mounts** (host paths):
  - Sonarr → `/media/autofs/nas/video/TV_Shows`
  - Radarr → `/media/autofs/nas/video/Films`
  - Lidarr → `/media/autofs/nas/audio`
  - Navidrome → `/media/autofs/nas/audio` (ro)
- **Config dirs** (all on host under `/srv/`): prowlarr, nzbget, sonarr, radarr, lidarr, navidrome.
- **Startup order**: sonarr, radarr, lidarr depend on prowlarr + nzbget.

## Gotchas

- **Image pinning**: All services pinned to specific versions. Update by checking upstream releases.
- **Media mounts reference the NAS via autofs** — if the NAS is unreachable, containers that mount those paths may hang on startup.

## Operational notes

- Deployed as a Portainer GitOps stack (`https://github.com/jheise/usenet_stack`, `refs/heads/main`, 5m polling) to endpoint ID 12 (`usenet.evilcouncil.org`).
- No build, test, lint, or CI steps — edits to `docker-compose.yml` are the only change surface.
- Logging: all containers use `json-file` driver capped at 10m × 10 files.
