Once you have a running instance named `metadata-qa-marc`...

The root directory of QA catalogue backend is `/opt/qa-catalogue/`.

The root directory of QA catalogue frontend is `/var/www/html/qa-catalogue/`.

enter the shell
```bash
docker container exec -ti metadata-qa-marc /bin/bash
```

list the content of the QA catalogue directory
```bash
docker container exec -ti metadata-qa-marc ls -la
```

copy a file from the current directory on the host (local machine) to docker
```bash
docker container cp myfile.txt metadata-qa-marc:/opt/qa-catalogue/setdir.sh
```

copy a file from docker container to the current directory of the host (local machine) 
```bash
docker container cp metadata-qa-marc:/opt/qa-catalogue/setdir.sh .
```