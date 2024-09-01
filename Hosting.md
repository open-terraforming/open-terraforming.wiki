Easiest way to host Open Terraforming is using Docker. The project provides images through DockerHub or Github:

 - https://hub.docker.com/r/openterraforming/open-terraforming
 - https://github.com/open-terraforming/open-terraforming/pkgs/container/open-terraforming

## Docker compose

```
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