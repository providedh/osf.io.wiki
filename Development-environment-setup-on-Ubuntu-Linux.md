In this article we'll come trough setup of programming environment for osf.io on Ubuntu Linux (18.04 LTS x64).

Make sure you use a LTS version of Ubuntu, according to https://docs.docker.com/install/linux/docker-ce/ubuntu/#prerequisites

Before installing any new packets, it is recommended to perform full system update:

    $ sudo apt-get update
    $ sudo apt-get upgrade

and reboot, to load any changed kernel modules.

## Installing Docker CE
Based on: https://docs.docker.com/install/linux/docker-ce/ubuntu/

* Update the `apt` package index:

      $ sudo apt-get update

* Install packages to allow `apt` to use a repository over HTTPS:

      $ sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common

* Add Docker's official GPG key:

      $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

  Verify that you now have the key with the fingerprint `9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88`, by searching for the last 8 characters of the fingerprint.

      $ sudo apt-key fingerprint 0EBFCD88
    
      pub   rsa4096 2017-02-22 [SCEA]
            9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88
      uid           [ unknown] Docker Release (CE deb) <docker@docker.com>
      sub   rsa4096 2017-02-22 [S]

* Set up Docker's `stable` repository:

      $ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

* Update the `apt` package index with new repository:

      $ sudo apt-get update

* Install Docker CE and containerd:

      $ sudo apt-get install docker-ce docker-ce-cli containerd.io

* Verify that Docker CE is installed correctly by running the `hello-world` image:

      $ sudo docker run hello-world

### Optional

* If you want use `docker` without `sudo`, add your user to `docker` group:

      $ sudo usermod -aG docker $USER

* If you want to `docker` start on boot:

      $ sudo systemctl enable docker

  Alternatively you can turn this off this behavior by:

      $ sudo systemctl disable docker

  and start `docker` manually:

      $ systemctl start docker

## Installing docker-compose
Based on: https://docs.docker.com/compose/install/

* Download the current stable release of Docker Compose:

      $ sudo curl -L "https://github.com/docker/compose/releases/download/1.24.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

* Apply executable permissions to the binary:

      $ sudo chmod +x /usr/local/bin/docker-compose

* Verify that Docker Compose is installed correctly:

      $ docker-compose --version

## Loopback configuration

* Edit _/etc/network/interfaces_ according to this:

      auto lo lo:0
      iface lo inet loopback
      
      iface lo:0 inet static
        address 192.168.168.167
        netmask 255.255.255.255
        network 192.168.168.167

  and reboot.

## Setting up osf.io project files

* Go to chosen directory and clone repository to it:

      $ mkdir your_dir_name
      $ cd your_dir_name
      $ git clone https://github.com/providedh/osf.io

* Go to osf.io directory:

      $ cd osf.io

* Create initial settings for osf and osf api:

      $ cp ./website/settings/local-dist.py ./website/settings/local.py
      $ cp ./api/base/settings/local-dist.py ./api/base/settings/local.py
      $ cp docker-compose.linux.yml docker-compose.override.yml

## Prepare application runtime

* Make sure that your `.docker-compose.env` file have commented this lines:

      #WEB_REMOTE_DEBUG=192.168.168.167:11000
      #API_REMOTE_DEBUG=192.168.168.167:12000
      #WORKER_REMOTE_DEBUG=192.168.168.167:13000

* Make sure that your `docker-compose.linux.yml`, `docker-compose.override.yml` and `docker-compose-dist-override.yml` files have commented section:

      #  wb:
      #    volumes:
      #      - ../waterbutler:/code
      #
      #  wb_worker:
      #    volumes:
      #      - ../waterbutler:/code
      #
      #  wb_requirements:
      #    volumes:
      #      - ../waterbutler:/code


* Pull docker images of services osf depends on:

      $ docker pull providedh/waterbutler:develop
      $ docker pull providedh/modular-file-renderer:develop

* Run containers configured to install various requirements to osf and other containers:

      $ docker-compose up requirements mfr_requirements wb_requirements

* Start core components services (detached):

      $ docker-compose up -d elasticsearch postgres mongo rabbitmq

* Remove your existing node_modules and start the assets watcher (detached):

      $ rm -Rf ./node_modules
      $ docker-compose up -d assets
      $ docker-compose up -d admin_assets

  _NOTE: The first time the assets container is run it will take Webpack/NPM up to 15 minutes to compile resources. When you see the BowerJS build occurring it is likely a safe time to move forward with starting the remaining containers._

* Start the services (detached):

      $ docker-compose up -d mfr wb fakecas sharejs

* Run django migrations:

      docker-compose run --rm web python manage.py migrate

* Start osf.io web and api server:

      docker-compose up -d worker web api admin

  Now the OSF page is available at http://localhost:5000.

## Registering an account

* Go to the OSF page at http://localhost:5000.

* Run logs preview for osf:

      $ docker-compose logs -f --tail 1000 web

* Sign up for an account using the corresponding button on the home page.

* Find in logs the following:

      web_1               |     Please verify your email address by visiting this link:<br>
      web_1               |     <br>
      web_1               |     http://localhost:5000/confirm/5dmqg/4cbbyl5uXnccSb2So5c3NIIG98FHSA/<br>

* Copy-paste this URL on your browser. Your account is registered and ready to be used.

## Preparing debug environment in PyCharm
With this configuration you will use environment inside Docker instead Python virtual environments.

* Install PyCharm Professional via snap:

      sudo snap install pycharm-professional --classic

* Run PyCharm and open osf.io directory as a project.

  _NOTE: You'll need to wait some time for PyCharm to index files and update its project files._

* Prepare virtual environment:

  * Go to `File` → `Settings` → `Project: osf.io` → `Project interpreter`
    * From `Project Interpreter` dropdown menu `select Show All...`
      * On the right side click `+`
        * On the left side select `Docker Compose`
        * In `Server` section click `New...`
          * In `Name` field enter _Docker_
          * Select `Unix socket`
          * Click `OK`
        * In `Service` section select `web`
        * Click `OK`
      * Select newly added interpreter
      * Click `OK`
    * Click on folder icon in `Path mappings` section
      * On the right side click `+`
        * In `local Path` enter path to osf.io project folder
        * In `Remote Path` enter `/code`
        * Click `OK`
      * Click `OK`

  _NOTE: PyCharm might take a few minutes to update skeletons_

* Add debug configuration:
  * In upper-right part of the PyCharm click `Add Configuration...`
    * Click `+` in top-left corner → `Python Remote Debug`
    * In `Port` field enter `11000`
    * Click on folder icon in `Path mappings` section
      * On the right side click `+`
        * In `local Path` enter path to osf.io project folder
        * In `Remote Path` enter `/code`
        * Click `OK`
      * Click `OK`

### Optional
* Add configuration with logs preview directly in PyCharm:

  * In upper-right part of the PyCharm click `Edit Configurations...`
    * Click `+` in top-left corner → `Docker` → `Docker-compose`
    * In `Compose Fise(s)` section click folder icon
      * Click `+` in top-right corner
        * Select `docker-compose.yml` and `docker-compose.override.yml` (in this order)
        * Click `OK`
      * Click `OK`
    * In `Services` section click folder icon and select `web`, `api`, `worker`
    * Click `OK`

## Tips
* If you want see logs of specific container, use:

      docker-compose logs -f --tail 1000 <container_name>

* If you want recreate all Docker images, use:

      docker-compose up -d --force-recreate elasticsearch postgres mongo rabbitmq assets admin_assets mfr wb fakecas sharejs worker web api admin

* If you want to use debug configuration in PyCharm, you need in `docker-compose.env` file uncomment line:

      WEB_REMOTE_DEBUG=192.168.168.167:11000 

  and recreate `web` container:

      docker-compose up -d --force-recreate web

* If you want to use local code of Waterbutler instead Docker image, make sure that your `docker-compose.linux.yml`, `docker-compose.override.yml` and `docker-compose-dist-override.yml` files have uncommented section:

      #  wb:
      #    volumes:
      #      - ../waterbutler:/code
      #
      #  wb_worker:
      #    volumes:
      #      - ../waterbutler:/code
      #
      #  wb_requirements:
      #    volumes:
      #      - ../waterbutler:/code

  and recreate `web` container:

      docker-compose up -d --force-recreate web