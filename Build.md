# Summary

## Requirements

- [Docker](https://docs.docker.com/install/)
- [Docker Compose](https://docs.docker.com/compose/install/)

## Building the TerraMA² Docker Image

We have prepared a script `build-images.sh` that generate all required images to execute TerraMA². In order to execute that script, you must configure version of Docker Images with following command:

```bash
./configure-version.sh
```

After that, just run script **build-images.sh** to build:

```bash
./build-images.sh
```