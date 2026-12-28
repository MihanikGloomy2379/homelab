# Homelab

Docker Compose configs for my self-hosted services on a Debian server.

## Services

| Folder | Purpose |
|---|---|
| traefik | Reverse proxy, TLS via Let's Encrypt |
| authelia | Authentication / SSO |
| vaultwarden | Password manager |
| nextcloud | Files and sync |
| immich | Photo library |
| jellyfin | Media server |
| audiobookshelf | Audiobooks and podcasts |
| navidrome | Music server |
| paperless | Document management with OCR |
| freshrss | RSS reader (with RSSHub) |
| searxng | Metasearch engine |
| syncthing | File synchronization |
| livesync | Obsidian sync (CouchDB) |
| kitchenowl | Shopping list and recipes |
| dashdot | Server dashboard |
| watchtower | Container image updates |

## Usage

1. Create the external Docker networks:

        docker network create traefik
        docker network create nextcloud
        docker network create proxy_net

2. In a service folder, copy the template and fill in the values:

        cp .env.example .env

3. Start the service:

        docker compose up -d

Some services depend on files or containers that are not included here (for example, Traefik dynamic config and the Xray proxy used by FreshRSS).

## Adding files

The `.gitignore` ignores everything by default (`*`). To track a new file, allow its folder and the file itself:

    !service/
    !service/docker-compose.yml
