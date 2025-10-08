create an empty directory
```bash
mkdir -p ~/temp/qa-catalogue-test
cd ~/temp/qa-catalogue-test
```

install necessary files
```bash
curl -fsSL https://raw.githubusercontent.com/pkiraly/qa-catalogue/main/scripts/install/install.sh | sh
```

copy bibliographic files to the input directory
```bash
cp /path/to/koha.xml input
```

download Docker images and launch containers
```bash
./service.sh up
```
run the analyses (adjust the parameters according to the files)
```bash
./docker/qa-catalogue --params "--marcxml" --mask "koha.xml" all
```

Open the result in a browser: http://localhost:90

Shut down Docker containers
```bash
./service.sh down
```
(you can launch them again with the `up` command)

If you do not need it anymore, delete everything
```bash
./service.sh uninstall
```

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

