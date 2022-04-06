A collection of potentially wrong and outdated notes from mainteiners for maintainers.

## Build wasmd docker image

### Natively (build architecture == runtime architecture)

* Intel: `docker build --pull -t "cosmwasm/wasmd:manual" .`
* ARM: `docker build --pull -t "cosmwasm/wasmd:manual" --build-arg arch=aarch64 .`

### Cross (build architecture != runtime architecture)

* On ARM for Intel: `docker buildx build --platform linux/amd64 --pull -t "cosmwasm/wasmd:manual" .`
* On Intel for ARM: `docker buildx build --platform linux/arm64/v8 --pull -t "cosmwasm/wasmd:manual" --build-arg arch=aarch64 .`