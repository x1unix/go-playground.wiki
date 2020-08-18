This page describes how to use Better Go Playground Docker image.

## Using prebuilt image

Prebuilt Docker image is available in [Docker Hub](https://hub.docker.com/r/x1unix/go-playground)

### Environment variables

Playground server can be configured using environment variables described below.

* `GOROOT` - Go SDK source root (default: `/usr/local/go`)
* `APP_CLEAN_INTERVAL` - WebAssembly build artifacts clean interval (default: `10m`)
* `APP_DEBUG` - Controls debug mode
* `APP_PLAYGROUND_URL` - URL to original Go playground service that used to run Go programs by default. (default is `https://play.golang.org`)

## Building custom image

Use **make** to build Docker image from sources:

```
make docker [...params]
```

**Required params**

* `TAG` - Image tag (e.g. `1.2.3`)
* `DOCKER_USER` - Docker repository user
* `DOCKER_PASS` - Docker repository password

**Optional params**

* `GTAG` - Google Analytics tag
* `IMG_NAME` - Docker image name (default is `x1unix/go-playground`)
