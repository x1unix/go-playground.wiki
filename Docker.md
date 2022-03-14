This page describes how to use Better Go Playground Docker image.

## Using prebuilt image

Prebuilt Docker image is available in [Docker Hub](https://hub.docker.com/r/x1unix/go-playground)

### Environment variables

Playground server can be configured using environment variables described below.

| Environment Variable | Example                        | Description                                            |
| -------------------- | ------------------------------ | ------------------------------------------------------ |
| `GOROOT`             | `/usr/local/go`                | Go root location. Uses `go env GOROOT` as fallback.    |
| `APP_DEBUG`          | `false`                        | Enables debug logging.                                 |
| `APP_PLAYGROUND_URL` | `https://play.golang.org`      | Official Go playground service URL.                    |
| `APP_GOTIP_URL`      | `https://gotipplay.golang.org` | GoTip playground service URL.                          |
| `APP_GTAG_ID`        | `US-123456789-0`               | Google Analytics Tag ID. Disables analytics if empty.  |
| `APP_CLEAN_INTERVAL` | `10m`                          | WebAssembly build files cache cleanup interval.        |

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
| 

