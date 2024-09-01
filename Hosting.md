# Docker

Easiest way to host Open Terraforming is using Docker. The project provides images through DockerHub or Github:

 - https://hub.docker.com/r/openterraforming/open-terraforming
 - https://github.com/open-terraforming/open-terraforming/pkgs/container/open-terraforming

## Docker compose

```yaml
services:
  open_terraforming:
    image: openterraforming/open-terraforming
    container_name: open_terraforming
    ports:
      - 8000:80
    volumes:
      - data:/data
    restart: unless-stopped

volumes:
  data:
```

Data volume is used to store ongoing games data, it should be persistent or you players can lose their data.

## Docker
```sh
# Persitent volume
docker volume create open_terraforming_data

# Run OT
docker run -d \
  --name open_terraforming \
  -p 8000:80 \
  -v open_terraforming_data:/data \
  --restart unless-stopped \
  openterraforming/open-terraforming
```

# Non docker setup

_TODO_

# Configuration

| Environment variable | Default value | Description |
| --- | --- | --- |
| `PORT` | `80` | Port on which HTTP server will listen |
| `OT_SLOTS` | `20` | Maximum number of simultaneous games running |
| `OT_PLAYERS_MAX` | `20` | Maximum number of players per game |
| `OT_SPECTATORS_MAX` | `20` | Maximum number of spectators |
| `OT_PUBLIC_GAMES_ENABLED` | `true` | Enable players to create a public server listed in server list |
| `OT_BOTS_ENABLED` | `true` | Enable bots |
| `OT_BOTS_MAX` | `5` | Maximum number of bots |
| `OT_STORAGE_USE_COMPRESSION` | `true` | Compress games when storing them |
| `OT_STORAGE_CLEAN_AFTER` | `6w` | After how long should game be removed from storage when there's no activity, see https://www.npmjs.com/package/parse-duration for syntax |
| `OT_STORAGE_CLEAN_INTERVAL` | `1d` | How often to check for games that need to be removed, see https://www.npmjs.com/package/parse-duration for syntax |
| `METRICS_ENABLED` | `false` | Export prometheus metrics |
| `METRICS_ENDPOINT` | `/metrics` | Prometheus metrics export endpoint |
| `METRICS_USERNAME` | `metrics` | Prometheus metrics export username |
| `METRICS_PASSWORD` | `metrics` | Prometheus metrics export password |