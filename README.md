# Zenith Vega

A server panel that grows with you. Vega shows your whole server as a disk of dust around a black hole: every app is a bright clump in orbit, and one that stops answering turns red and drifts off. From one place you can run your media apps, downloads, game servers and Discord bots.

## What it does

- **Home:** every app at a glance, what needs you, who's watching, and the processor, memory, drive and heat.
- **Media:** your library with sizes (shows, anime, movies, music, books, manga), delete a show, season, movie, album or artist, downloads from qBittorrent, Transmission, Deluge, SABnzbd or NZBGet, requests through Zenith Umbra, people on Solara or Jellyfin, and a Streaming page that checks your public address from around the world.
- **Games:** start Minecraft or Terraria servers with mods.
- **Bots:** the console, code, secrets and backups of any Discord bot in Docker.
- **Server:** containers and their logs, app connections, automations, sharing, a terminal and who can sign in.
- **Automations:** a stuck-download cleaner, keep my picks, disk guard, pause downloads while watching and nightly backups. Each is off until you turn it on.

## What you need

- A Linux server with Docker and Docker Compose.
- Vega is meant to stay private. Reach it over your home network or Tailscale, and don't put it on the open internet: it can start and stop everything on the server.

## Install

1. Make a folder for Vega, for example `/srv/vega`, and save this as `docker-compose.yml` in it:

```yaml
services:
  vega:
    image: ghcr.io/glitchthekillah/zenith-vega:latest
    container_name: vega
    restart: unless-stopped
    ports:
      - "8470:8470"            # to keep it on Tailscale only: "100.x.y.z:8470:8470"
    environment:
      - TZ=America/Toronto       # your time zone
      # - TERM_USER=yourname     # the account the Terminal opens as (default: the first user on the server)
      # - GAMES_DIR=/srv/games   # where game worlds are kept on the server
    volumes:
      - ./data:/data
      - /var/run/docker.sock:/var/run/docker.sock
      - /path/to/your/media:/media-root      # the folder your media and downloads live in
      # - /path/to/your/bots:/bots           # optional: a folder holding your Discord bot folders
    # If your media apps run in Docker, put Vega on the same network so it can reach them by name:
    # networks: [your_media_network]
# networks:
#   your_media_network:
#     external: true
```

2. Start it:

```sh
docker compose up -d
```

3. Get your setup code:

```sh
docker logs vega
```

You'll see a line like `Vega setup code: 1A2B-3C4D`.

4. Open `http://your-server:8470`, enter the setup code and pick your password.

## Connect your apps

Open **Server**, then **Apps**. Every app Vega knows is listed under "Apps you can add". Fill in its address and its key or sign-in, then press **Connect**.

- If Vega shares a Docker network with your apps, the address is the container name and port, like `http://sonarr:8989`.
- Otherwise use the server's address, like `http://192.168.1.20:8989`.
- Keys: Sonarr, Radarr, Lidarr, Prowlarr and SABnzbd keep theirs in their settings under General. Jellyfin: Dashboard, API Keys. Solara: make a key for Vega in its admin page. Umbra: set `UMBRA_LINK_KEY` in Umbra's compose file to a long random text and paste the same here.

Then open **Settings** and check **Media folder**: it's the path your Sonarr, Radarr and download app use for the folder you gave Vega as `/media-root` (often `/data`). Vega needs it to clear leftover files when it deletes something.

## Update

```sh
docker compose pull vega && docker compose up -d vega
```

## Forgot your password

Delete `owner.json` from Vega's `data` folder and restart Vega. It will ask you to set a new password, with a new setup code in its log.

## Good to know

- Use Vega only with media you have the right to access. It comes with no sources or indexers.
- Backups from the Nightly backups automation are kept in `data/backups/nightly`.
- Releases and what changed in each are listed on this page under Releases.
