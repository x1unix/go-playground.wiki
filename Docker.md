This page describes how to use Better Go Playground Docker image.

## Using prebuilt image

Prebuilt Docker image is available in [Docker Hub](https://hub.docker.com/r/x1unix/go-playground) and [GitHub Container Registry](https://github.com/x1unix/go-playground/pkgs/container/go-playground%2Fgo-playground)

### Starting container

Here is an example of minimal `docker-compose.yml` for starting a simple playground instance:

```yaml
version: '2'
services:
  playground:
    # 'latest' used only for example purposes.
    # It's strongly recommended to use a specific version (tag).
    image: x1unix/go-playground:latest

    # Also, you can use image from GitHub Container Registry
    #image: ghcr.io/x1unix/go-playground/go-playground:latest

    restart: always
    environment:
      APP_CLEAN_INTERVAL: 30m
    ports:
      # Bind port 80 to container
      - 127.0.0.1:80:8000
```

### Environment variables

Playground server can be configured using environment variables described below.

| Environment Variable  | Example                        | Description                                                    |
| --------------------- | ------------------------------ | -------------------------------------------------------------- |
| `GOROOT`              | `/usr/local/go`                | Go root location. Uses `go env GOROOT` as fallback.            |
| `APP_DEBUG`           | `false`                        | Enables debug logging.                                         |
| `APP_PLAYGROUND_URL`  | `https://play.golang.org`      | Official Go playground service URL.                            |
| `APP_GOTIP_URL`       | `https://gotipplay.golang.org` | GoTip playground service URL.                                  |
| `APP_GTAG_ID`         | `US-123456789-0`               | Google Analytics Tag ID. Disables analytics if empty.          |
| `APP_CLEAN_INTERVAL`  | `10m`                          | WebAssembly build files cache cleanup interval.                |
| `APP_PERMIT_ENV_VARS` | `GOSUMDB,GOPROXY`              | Restricts list of environment variables passed to Go compiler. |

## Building custom image

Use **make** to build Docker image from sources:

```
make docker [...params]
```

**Required params**

| Parameter     | Description                |
| ------------- | -------------------------- |
| `TAG`         | Image tag (version)        |
| `DOCKER_USER` | Docker repository user     |
| `DOCKER_PASS` | Docker repository password |

**Optional params**


| Parameter     | Defaults               | Description                |
| ------------- | ---------------------- | -------------------------- |
| `IMG_NAME`    | `x1unix/go-playground` | Image tag (version)        |
