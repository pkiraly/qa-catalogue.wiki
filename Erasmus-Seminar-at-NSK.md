This is a quick start guide for the participant of the Erasmus Akreditacija NSK Seminar (National and University Library in Zagreb, 2026-04-27)

# Setup a virtual Linux inside Windows (optional)

1. Open command line or PowerShell and enter:

```
wsl --install -d Ubuntu
wsl --set-default-version 2
wsl --set-default ubuntu
```

2. Download [Docker Desktop](https://docs.docker.com/desktop/features/wsl/#turn-on-docker-desktop-wsl-2) and follow the installation instructions.

3. Once installed, start Docker Desktop from the Windows Start menu, then select the Docker icon from the hidden icons menu of your taskbar. Right-click the icon to display the Docker commands menu and select "Settings".

4. Ensure that "Use the WSL 2 based engine" is checked in Settings > General. 

5. in Docker Desktop go to Settings > Resources > WSL Integration and enable integration with Ubuntu, then restart Docker Desktop.

6. in Windows search enter `Ubuntu` and click on the Ubuntu icon, or in command line/PowerShell enter

```
ubuntu
```
When you enter this virtual Ubuntu the first time, you should give a user name (which might be the same or different as your Windows user name), and a password.

7. To confirm that Docker has been installed, open a WSL distribution (e.g. Ubuntu) and display the version and build number by entering: ```docker --version```

8. Test that your installation works correctly by running a simple built-in Docker image using: ```docker run hello-world```

You can find more details and troubleshooting in the following documentation pages:
* [WSL Installation](https://learn.microsoft.com/en-us/windows/wsl/install)
* [Get started with Docker remote containers on WSL 2](https://docs.microsoft.com/en-us/windows/wsl/tutorials/wsl-containers)
* [Docker Desktop WSL 2 backend](https://docs.docker.com/desktop/windows/wsl/)
* [Install and run Docker natively on Windows 10 Home](https://www.padok.fr/en/blog/docker-windows-10)

# QA Catalogue

To start QA Catalogue in your machine with Docker containers, please follow the steps.

1. create an empty directory
```bash
mkdir -p ~/temp/qa-catalogue-test
cd ~/temp/qa-catalogue-test
```

2. install the necessary files
```bash
curl -fsSL https://raw.githubusercontent.com/pkiraly/qa-catalogue/main/scripts/install/install.sh | sh
```

It will print the following text:

> The stage is yours! Typical next steps follow as
>   1) copy bibliographical records to `input` directory, optionally adjust `qa-catalogue.env`, and `web-config/configuration.cnf`
>   2) start services with `./service.sh up`
>   3) run analyses with `docker/qa-catalogue ...`
>   4) check it at http://localhost:90
> 
>   if you do not need it anymore
>
>   5) shut services down with `./service.sh down`
>   6) remove all files with `./service.sh clear-files`
> 
> more info:
>   - https://pkiraly.github.io/qa-catalogue (documentation)
>   - https://github.com/pkiraly/qa-catalogue (back-end code)
>   - https://github.com/pkiraly/qa-catalogue-web (front-end code)
> 
> Happy analyses!


3. copy bibliographic files to the input directory
```bash
cd input/
wget http://pkiraly.github.io/assets/bib.xml.gz
cd ..
```
In this example I used a MARCXML file, but you can use any supported formats (see the `--format` parameter in [documentation](https://pkiraly.github.io/qa-catalogue/usage.html)).

4. download Docker images and launch containers
```bash
./service.sh up
```
run the analyses (adjust the parameters according to the files)
```bash
./docker/qa-catalogue \
  --params "--marcxml --solrForScoresUrl http://solr:8983/solr/scores" \
  --mask "koha.xml" all
```
You can find the description of the options in QA Catalogue [documentation](https://pkiraly.github.io/qa-catalogue/usage.html).

5. Once it is done, the generated interactive report is available in the following URL: http://localhost:90. (Note: you can change the default port with WEB_PORT variable when you launch the Docker container.)

6. Clean up things.

To stop Docker containers:
```bash
./service.sh stop
```

To (re)start Docker containers again:
```bash
./service.sh start
```

Stop and remove Docker containers:
```bash
./service.sh down
```
(you can launch them again with the `up` command)

If you do not need it anymore, delete everything
```bash
./service.sh uninstall
```

## Customization

### Docker variables

Before launching Docker with `./service.sh up` you can customize the containers with the following variables. In order to do that you should edit the `qa-catalogue.env` file.

| variable | description | default value |
| --- | --- | --- |
| SOLR_PORT | the Solr port | 8983 |
| SOLR_DATA | the local directory on the host where Solr data wil be stored | ./solr-data |
| SOLR_ENTRY | the directory where the Solr initialisation scripts take place | ./docker/solr-entrypoint |
| SOLR_CONTAINER | the name of Solr Docker container | qa-catalogue-solr |
| SOLR_PROTOCOL | the Solr internet protocol | http |
| SOLR_DOMAIN | the Solr server's domain name | solr |
| CLI_IMAGE | the backend Docker image | ghcr.io/pkiraly/qa-catalogue-slim:main |
| CLI_CONTAINER | the name of backend Docker container | qa-catalogue |
| INPUT | the input directory where bibliographical records take place | ./input |
| OUTPUT | the output directory of the process | ./output |
| LOGS | the directory where logs will take place | ./logs |
| WEB_IMAGE | the frontend Docker image | ghcr.io/pkiraly/qa-catalogue-web:main |
| WEB_CONTAINER | the name of frontend Docker container | qa-catalogue-web |
| WEB_PORT | the port where the frontend can be accessed | 90 |
| WEB_CONFIG | the directory where web config take place | ./web-config |

### Customizing the web interface

The `web-config/configuration.cnf` file contains settings for the web interface. You can find the documentation of the configuration [here](https://github.com/pkiraly/qa-catalogue-web#configuration). Feel free to adjust according to your catalogue.

Change the content of the file's `label`, `url` and `linkTemplate`, so the configuration looks like this:
```
id=qa-catalogue
default-tab=completeness
label=National and University Library in Zagreb / Nacionalna i sveučilišna knjižnica u Zagrebu
url=https://www.nsk.hr/
linkTemplate=https://katalog.nsk.hr/permalink/385BUKINET_ZANSK/ksmp77/alma{id}
language=en
```

Then refresh the page in the browser.

## service.sh

Managing docker services and files for QA Catalogue

usage:
```bash
./service.sh <command>
```

commands:
- `up`|`u` - create and start docker containers
- `down`|`d` - stop and remove docker containers
- `start` - start docker containers
- `stop` - stop docker containers
- `uninstall` - remove docker images and all the files in the current directory

