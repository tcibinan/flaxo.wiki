# Publishing

Flaxo is a system which consists of several independent services. Each one of them has its own docker image.

- backend server, [flaxo/backend](https://hub.docker.com/r/flaxo/backend)
- web client server, [flaxo/frontend](https://hub.docker.com/r/flaxo/frontend)
- postgres database, [postgres](https://hub.docker.com/_/postgres)

Several handy scripts are in the `docker/images` directory:

- `./build.sh` builds all flaxo images with *tag* specified as a first argument.
- `./publish.sh` publishes all flaxo images to dockerhub by *tag* as a first argument.

To build all images with `some` tag.

```bash
./build.sh some
```

It will build the following images:
- `flaxo/frontend:some`
- `flaxo/backend:some`

To build all images with the current flaxo version.

```bash
./build.sh $(../../../gradlew -q -p ../../.. version)
```

To publish all built images with `some` tag.

```bash
./publish.sh some
```