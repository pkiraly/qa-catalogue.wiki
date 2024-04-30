# Install the application

## Prerequisites
1. You should have Docker Engine installed. If you don't have it, check its installation guide at https://docs.docker.com/engine/install/.
2. You should have the `docker-compose.yml` and `qa-catalogue` files. You can have those with cloning the whole git project, or downloading the necessary files.

  a. cloning the repository
```
git clone https://github.com/pkiraly/qa-catalogue.git
cd qa-catalogue
```
or
```
wget https://github.com/pkiraly/qa-catalogue/archive/refs/heads/main.zip
unzip main
cd qa-catalogue-main
```
  b. downloading only the necessary files
```
wget https://raw.githubusercontent.com/pkiraly/qa-catalogue/main/docker-compose.yml
wget https://raw.githubusercontent.com/pkiraly/qa-catalogue/main/docker/qa-catalogue
chmod +x qa-catalogue
```

## Installation
In docker there are two main concepts: `image` is a packaged version of the application (think of it as an installation package), `container` is an instance of the executable application. QA catalogue's container contains a full Ubuntu operating system, and all components the application needs: Java, PHP, R, Apache web server, Apache Solr, SQLite, the application itself and default configuration.

The following process will download the image and create a container with default values:

```
docker compose up -d
```

If you would like to modify the configuration you have three options: using a) global environmental variables b) local environmental variables c) storing variables to a docker file.

a) global environmental variables

```
export WEBPORT=9000
export CONTAINER=qa-catalogue
docker compose up -d
```

b) local environmental variables

```
WEBPORT=9000 CONTAINER=qa-catalogue docker compose up -d
```

c) storing variables to a docker file

The file should be named `.env`. Here is a sample `.env` file

```
IMAGE="ghcr.io/pkiraly/qa-catalogue:main"
WEBPORT=9000
CONTAINER=qa-catalogue
```

once you save it, you can run
```
docker compose up -d
```

The `WEBCONFIG` variable contains a name of a directory, which contains a `configuration.cnf` file, that will be used by the web application.

A sample `web-config/configuration.cnf` file:
```
default-tab=completeness
label=My custom Catalogue
url=https://my-catalogue.org
linkTemplate=https://my-catalogue.org/catalogue/{id}
language=de
```
Check the documentation of [configuration parameters](https://github.com/pkiraly/qa-catalogue-web?tab=readme-ov-file#configuration) of QA catalogue UI.

The properties of the library are: `label`, `url`, `schema`, `language`and `linkTemplate`. The rest configure the behaviour of the application.

At the end of the process we will have the image and a running container. You can check these with `docker images -a` and `docker ps -a` commands.

# Running analyses

Once we have the running container, we can run the analyses
