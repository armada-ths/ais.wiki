# Getting started with Docker
## Table of content
* [Windows](https://github.com/armada-ths/ais/wiki/Get-started-with-Docker#Windows)
* [Mac](https://github.com/armada-ths/ais/wiki/Get-started-with-Docker#Mac)
* [Linux](https://github.com/armada-ths/ais/wiki/Get-started-with-Docker#Linux)
* [FAQ](https://github.com/armada-ths/ais/wiki/Get-started-with-Docker#FAQ)

## Windows
1. Download and install [Docker Desktop](https://hub.docker.com/editions/community/docker-ce-desktop-windows).
2. Open Powershell and clone the repository.
```bash
$ git clone git@github.com:armada-ths/ais.git
$ cd ais
```
3. Make sure you have two files in the repository,  `Dockerfile` and `docker-compose.yml`.
```dockerfile
# Dockerfile

FROM python:3

ENV PYTHONUNBUFFERED 1

RUN apt-get update -y
RUN apt-get -y install binutils libproj-dev gdal-bin

RUN mkdir /ais
WORKDIR /ais/

ADD requirements.txt /ais/
RUN pip install -r requirements.txt

ADD . /ais/
```

```yml
# docker-compose.yml
version: "3.3"

services:
  db:
    image: postgis/postgis
    environment:
      - POSTGRES_DB=ais_dev
      - POSTGRES_USER=ais_dev
      - POSTGRES_PASSWORD=ais_dev
    volumes: 
      # - './volume/:/var/lib/postgresql/data' #Uncomment for persistent database storage
      - './init.sql:/docker-entrypoint-initdb.d/init.sql'

  ais:
    build: .
    environment: 
      - DJANGO_SETTINGS_MODULE=ais.local.settings
    command: python manage.py runserver 0.0.0.0:8080 --settings local_settings
    volumes:
      - .:/ais
    ports:
      - "8080:8080"
    depends_on:
      - db
```
4. And change host variable value in `ais/local/settings.py` to `'HOST': 'db',` in `DATABASES`-dictionary.
```python
# ais/local/settings.py
...
       'NAME': 'ais_dev',
        'USER': 'ais_dev',
        'PASSWORD': 'ais_dev',
        'HOST': 'db',  # Docker
    }
}
...
```

## Mac
1. Download and install [Docker Desktop](https://hub.docker.com/editions/community/docker-ce-desktop-mac).
2. Open Terminal and clone the repository.
```bash
$ git clone git@github.com:armada-ths/ais.git
$ cd ais
```
3. Make sure you have two files in the repository,  `Dockerfile` and `docker-compose.yml`.
```dockerfile
# Dockerfile

FROM python:3

ENV PYTHONUNBUFFERED 1

RUN apt-get update -y
RUN apt-get -y install binutils libproj-dev gdal-bin

RUN mkdir /ais
WORKDIR /ais/

ADD requirements.txt /ais/
RUN pip install -r requirements.txt

ADD . /ais/
```

```yml
# docker-compose.yml
version: "3.3"

services:
  db:
    image: postgis/postgis
    environment:
      - POSTGRES_DB=ais_dev
      - POSTGRES_USER=ais_dev
      - POSTGRES_PASSWORD=ais_dev
    volumes: 
      # - './volume/:/var/lib/postgresql/data' #Uncomment for persistent database storage
      - './init.sql:/docker-entrypoint-initdb.d/init.sql'

  ais:
    build: .
    environment: 
      - DJANGO_SETTINGS_MODULE=ais.local.settings
    command: python manage.py runserver 0.0.0.0:8080 --settings local_settings
    volumes:
      - .:/ais
    ports:
      - "8080:8080"
    depends_on:
      - db
```
4. And change host variable value in `ais/local/settings.py` to `'HOST': 'db',` in `DATABASES`-dictionary.
```python
# ais/local/settings.py
...
       'NAME': 'ais_dev',
        'USER': 'ais_dev',
        'PASSWORD': 'ais_dev',
        'HOST': 'db',  # Docker
    }
}
...
```

## Linux
1. Check if your distro is compatible with [Docker Engine](https://docs.docker.com/engine/install/)
2. If you are using Ubuntu, please follow these [instructions](https://docs.docker.com/engine/install/ubuntu/).
3. Open Terminal and clone the repository.
```bash
$ git clone git@github.com:armada-ths/ais.git
$ cd ais
```
4. Make sure you have two files in the repository,  `Dockerfile` and `docker-compose.yml`.
```dockerfile
# Dockerfile

FROM python:3

ENV PYTHONUNBUFFERED 1

RUN apt-get update -y
RUN apt-get -y install binutils libproj-dev gdal-bin

RUN mkdir /ais
WORKDIR /ais/

ADD requirements.txt /ais/
RUN pip install -r requirements.txt

ADD . /ais/
```


```yml
# docker-compose.yml
version: "3.3"

services:
  db:
    image: postgis/postgis
    environment:
      - POSTGRES_DB=ais_dev
      - POSTGRES_USER=ais_dev
      - POSTGRES_PASSWORD=ais_dev
    volumes: 
      # - './volume/:/var/lib/postgresql/data' #Uncomment for persistent database storage
      - './init.sql:/docker-entrypoint-initdb.d/init.sql'

  ais:
    build: .
    environment: 
      - DJANGO_SETTINGS_MODULE=ais.local.settings
    command: python manage.py runserver 0.0.0.0:8080 --settings local_settings
    volumes:
      - .:/ais
    ports:
      - "8080:8080"
    depends_on:
      - db
```
5. And change host variable value in `ais/local/settings.py` to `'HOST': 'db',` in `DATABASES`-dictionary.
```python
# ais/local/settings.py
...
       'NAME': 'ais_dev',
        'USER': 'ais_dev',
        'PASSWORD': 'ais_dev',
        'HOST': 'db',  # Docker
    }
}
...
```

## FAQ
### Q: I'm getting "missing table" in the database, what should I do?
**Answer**<br />
Run this command in the repository directory. 
```bash
# Make sure you have the ais-developer-database.sql saved under the directory scripts/vagrant/
$ docker exec -i ais_db_1 psql -U ais_dev < scripts/vagrant/ais-developer-database.sql
```
And reload the docker-compose with the command
1. `docker-compose stop` in another terminal.
2. `docker-compose up` to restart the docker environnement.