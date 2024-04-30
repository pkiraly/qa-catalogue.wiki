# Docker

a sample `.env` file

```
IMAGE="ghcr.io/pkiraly/qa-catalogue:main"
WEBPORT=9000
CONTAINER=qa-catalogue
```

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
