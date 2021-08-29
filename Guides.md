# Get started

All code for the AIS and other applications that we have in THS Armada can be found here on our Github. When we develop the AIS, the main testing environment is on your own computer. To have a local version of the AIS you want to run it within a virtual machine. This document contains information on how to set up your local AIS.


## Setup virtual environment and local AIS
### Windows
1. Download and install [Vagrant](https://www.vagrantup.com/downloads) and [VirtualBox](https://www.virtualbox.org/). <br />
2. Activate **Vt-x** in [BIOS](https://en.wikipedia.org/wiki/BIOS)<br />
3. Go to _Control panel_ **>** _Program and functions_ **>** _Activate/Deactivate Windows functions_:<br />
   • disable **Hyper-V**<br />
   • enable **Windows Hypervisor Platform**
4. Clone the AIS repo via SSH and cd into it (new to SSH? See how to [generate a new SSH key](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) and how to [add it to your GitHub account](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account))
   ```
   git clone git@github.com:armada-ths/ais.git
   cd ais
   ```
5. Navigate to the directory which contains the `provision.sh` file: `cd scripts/vagrant`.
6. Replace the content of `provision.sh` with the content of [this file](https://drive.google.com/file/d/13EQ9JBYtqI_KeADkCNGw4DGb-rJR8CEq/view?usp=sharing).
7. Go back to the root directory: `cd ../..` and then run `vagrant up`. This will create your virtual machine containing the AIS system. You can view your virtual machine in the Virtualbox GUI. Take a look at the Vagrantfile in the root and `scripts/vagrant/provision.sh` to see what goes on.
You might have to run `vagrant up` as admin (and enable it to create new directories on your computer).
Running `vagrant up` should create two directories under your user: `.vagrant.d` and `.VirtualBox`.
8. Enter your VirtualBox with `vagrant ssh`.
9. Now you are inside the virtual environment. Run `sed -i 's/\r//' *.sh`. This will stop windows from converting line endings to CRLF. Also, run `git config --global core.autocrlf true`. Default setting is that file endings will be converted to Windows CRLF and then it will appear as you have done A LOT of changes to your working directory compared to the master branch.

To make sure that git will always convert your CRLF line endings to LF when committing (and the other way around when in the opposite direction) it is recommended to have this setting if you are on a Windows computer. You can read [here](https://help.github.com/en/articles/dealing-with-line-endings) and [here](https://adaptivepatchwork.com/2012/03/01/mind-the-end-of-your-line/).
9. Start the server with `./dev-runserver.sh`. Browse to [localhost:8080](http://localhost:8080/) to see your local version of the AIS!

### Ubuntu
1. Download and install:<br />
   • Vagrant
   ```
   curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo apt-key add -
   sudo apt-add-repository "deb [arch=amd64] https://apt.releases.hashicorp.com $(lsb_release -cs) main"
   sudo apt-get update && sudo apt-get install vagrant
   ```
   • VirtualBox
   ```
   wget -q https://www.virtualbox.org/download/oracle_vbox_2016.asc -O- | sudo apt-key add -
   wget -q https://www.virtualbox.org/download/oracle_vbox.asc -O- | sudo apt-key add -
   sudo apt-get update && sudo apt-get install virtualbox-6.1
   ```
2. Clone the AIS repo via SSH and cd into it (new to SSH? See how to [generate a new SSH key](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) and how to [add it to your GitHub account](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account))
   ```
   git clone git@github.com:armada-ths/ais.git
   cd ais
   ```
3. Run `vagrant up`. This will create your virtual machine containing the AIS system. You can view your virtual machine in the Virtualbox GUI. Take a look at the Vagrantfile in the root and `scripts/vagrant/provision.sh` to see what goes on.
You might have to run `vagrant up` as admin (and enable it to create new directories on your computer).
Running `vagrant up` should create two directories under your user: `.vagrant.d` and `.VirtualBox`.
4. Enter your VirtualBox with `vagrant ssh`.
5. Now you are inside the virtual environment and you can start the server with `./dev-runserver.sh`. Browse to [localhost:8080](http://localhost:8080/) to see your local version of the AIS!

### Mac
TODO

## Setup development environment with Docker
### Windows
1. Download and install [Docker Desktop](https://hub.docker.com/editions/community/docker-ce-desktop-windows).
2. Open Powershell and clone the repository.
```bash
$ git clone git@github.com:armada-ths/ais.git
$ cd ais
```
3. Make sure you have two files in the repository,  `Dockerfile` and `docker-compose.yml`.
```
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

```
# docker-compose.yml

version: "3.3"

services:
  db:
    image: postgis/postgis
    environment:
      - POSTGRES_DB=ais_dev
      - POSTGRES_USER=ais_dev
      - POSTGRES_PASSWORD=ais_dev

  ais:
    build: .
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
        'HOST': '127.0.0.1',
        # 'HOST': '127.0.0.1',  # Vagrant
        'HOST': 'db',  # Docker
    }
}
...
```

## Useful commands
TODO

## Import the AIS database
TODO

## Developing procedures
TODO


# Django Testing
TODO

# Real AIS database in local AIS
TODO

# Generate ER-diagram of database
TODO

# Server commands
TODO

# SSH to server on Windows 10
TODO

# Create developer AIS database
TODO

