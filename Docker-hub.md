[![Docker Cloud Build Status Frontend](https://img.shields.io/docker/cloud/build/flaxo/frontend.svg?label=frontend)](https://hub.docker.com/r/flaxo/frontend)
[![Docker Cloud Build Status Backend](https://img.shields.io/docker/cloud/build/flaxo/backend.svg?label=backend)](https://hub.docker.com/r/flaxo/backend)
[![Docker Cloud Build Status data2graph](https://img.shields.io/docker/cloud/build/flaxo/data2graph.svg?label=data2graph)](https://hub.docker.com/r/flaxo/data2graph)

Flaxo is a system which consists of several independent services. Each one of them has its own docker image.

- backend server, [flaxo/backend](https://hub.docker.com/r/flaxo/backend)
- web client server, [flaxo/frontend](https://hub.docker.com/r/flaxo/frontend)
- data2graph tool, [flaxo/data2graph](https://hub.docker.com/r/flaxo/data2graph)
- postgres database, [postgres](https://hub.docker.com/_/postgres)

## Autobuilds

Flaxo docker hub organization is configured to automatically build flaxo services. Each time a new version of the flaxo platform is pushed to the repository then the automated builds are triggered. New flaxo version is basically a git tag starts with `v`. Some version examples are `v1`, `v1.2`, `v1.2.34`.

## Build and publish

As long as flaxo images are built automatically there are several handy scripts in `docker/images` directory to build images manually:

- `./build.sh` builds all flaxo images with *tag* specified as a first argument.
- `./publish.sh` publishes all flaxo images to dockerhub by *tag* as a first argument.

To build all images with `1.2.3` tag.

```bash
./build.sh 1.2.3
```

It will build the following images:
- `flaxo/frontend:1.2.3`
- `flaxo/backend:1.2.3`

To build all images with the current flaxo version.

```bash
./build.sh $(../../../gradlew -q -p ../../.. version)
```

To publish all built images with `1.2.3` tag.

```bash
./publish.sh 1.2.3
```