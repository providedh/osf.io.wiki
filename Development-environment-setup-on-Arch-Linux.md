# Development environment setup on Arch Linux
  In this article we'll come trough setup of programming environment for osf.io on Arch Linux.  
  
## Installing docker  
* Before installing any new packets, it is recommended to perform full system update  
`# pacman -Syu`  
and reboot, to load any changed kernel modules.  
* Then, we'll install docker and docker-compose on our system:  
`# pacman -S docker docker-compose`  
* To enable access to docker commands without using sudo, we'll add ourselves to _docker_ group:
```
$ sudo usermod -aG docker $USER
```
  then logout and login to get our permissions reevaluated.
  
## Loopback configuration  
  Now we need to setup additional IP addresses for loopback interface.  
  You can do it in non-persistent manner:  
  `# ip ad add 192.168.168.167/32 dev lo`  
  or in persistent manner, by:  
  * creating _/etc/systemd/network/loopback-alias.network_ with following lines:  
  ```
[Match]
Name=lo
  
[Network]
  
[Address]
Label=lo:1
Address=192.168.168.167/32
  
[Route]
```
  * and enabling systemd-networkd service:  
  `# systemctl enable systemd-networkd.service`  
  
  If you wish, configure docker to start on boot by executing:  
  `# systemctl enable docker`  
  alternatively you can start it manually when needed using:  
  `# systemctl start docker`  
  
## Setting up osf.io project files  
  * Clone osf repository to chosen directory and go into it:  
  ```
$ mkdir your_dir_name
$ cd your_dir_name
$ git clone https://github.com/providedh/osf.io
$ cd osf.io
```  
  * Note: to recreate the container, e.g. after making changes to code it executes or changing some configurations, you need to run:  
  `docker-compose up --force-recreate --no-deps <container_name>`  
  in osf.io directory.  
  
  1. to create initial settings for osf and osf api, do:
  ```
$ cp ./website/settings/local-dist.py ./website/settings/local.py
$ cp ./api/base/settings/local-dist.py ./api/base/settings/local.py
$ cp docker-compose.linux.yml docker-compose.override.yml
```  

  2. to enable osf code debugging uncomment below lines in _docker-compose.env_  
  ```
WEB_REMOTE_DEBUG=192.168.168.167:11000
API_REMOTE_DEBUG=192.168.168.167:12000
WORKER_REMOTE_DEBUG=192.168.168.167:13000
```  
  similar files do exist for services associated with osf, in form of _docker-compose.\<service-name\>.env_  

## Prepare application runtime
  1. Pull docker images of services osf depends on:
  ```
$ docker pull providedh/waterbutler:develop
$ docker pull providedh/modular-file-renderer:develop
```
  2. Run containers configured to install various requirements to osf and other containers.  
    `$ docker-compose up requirements mfr_requirements wb_requirements`

  3. Start core components services (detached):  
    `$ docker-compose up -d elasticsearch postgres mongo rabbitmq`

  4. Remove your existing node_modules and start the assets watcher (detached):  
    `$ rm -Rf ./node_modules`  
    `$ docker-compose up -d assets`  
    `$ docker-compose up -d admin_assets`  

  after executing this, you should wait for up to 15 minutes, for NPM to compile all resources. Just grab a cup of coffee in the meantime.  

  5. Start the services (detached):  
    `$ docker-compose up -d mfr wb fakecas sharejs`

  6. Run django migrations:  
    `$ docker-compose run --rm web python manage.py migrate`

  7. Start osf.io web and api server:  
    `$ docker-compose up -d worker web api admin`

  8. Go to osf at http://localhost:5000   

  9. Register account
    to confirm your email address, you'll have to search in logs for contents of email that would've been sent to you if this was production env. It's form will be `http://localhost:5000/confirm/<hex>/<hex>`. Click it, and you'll be able to use your account knowing only an email address.  
  
  
## Frequently used commands:  
  * view logs from container:  
  `docker-compose logs -f --tail 1000 <container names>`  
  * recreate container:  
  `docker-compose up --force-recreate --no-deps <container_name>`  
  * run migrations:  
  `docker-compose run --rm web python manage.py migrate`  
  
  
# Preparing debug environment in PyCharm
  1. At first install PyCharm by installing Jetbrains Toolbox:
    `# pacman -S jetbrains-toolbox`
    and installing PyCharm Professional within it.
  
  2. Start Pycharm and open osf.io directory as a project.  
    you'll need to wait some time for PyCharm to index files and update its project files.  
  
  3. Prepare virtualenv  
    * go to settings -≥ project settings -> project interpreter   
    * in interpreter selection open "Show All"  
    * on the right side click plus icon  
    * on the left side select _docker compose_  
    * in Server section click New...  
    * in Name field enter _Docker_, select _Unix socket_ and click _OK_  
    * in service section select __web__  
    * approve with _OK_  
    * select newly added env  
    * add path mapping from [local] osf.io directory to [remote] _/code_ directory  
    * apply changes – PyCharm might take a few minutes to update skeletons  
  
  4. Add debug configuration  
    * in upper-right part of the manu click "Add Configuration"  
    * (OPTIONAL) to conveniently manage docker containers and easily access logs create "docker-compose" configuration, by selecting plus icon in upper-left corner of the window, and adding a configuration based on docker-compose example. Compose fields fill with `./docker-compose.yml; ./docker-compose.override.yml;` in given order, and in services field check web, api, and worker. That's all to this configuration.  
    ![](https://i.ibb.co/YfTXJJ0/Zrzut-ekranu-z-2019-04-26-11-40-42.png)  
    * to allow debug of osf.io code, create "Python Remote Debug" configuration, changing port to 11000 and setting path mapping like above in venv creation:  
  ![](https://i.ibb.co/sw3DR3h/Zrzut-ekranu-z-2019-04-26-11-54-05.png)

  For this debug configuration to work you have to uncomment line  
  `WEB_REMOTE_DEBUG=192.168.168.167:11000` in _docker-compose.env_  
  next few lines contains analogous entries for other services. Setup of those is the same as described, only the port number has to be adjusted according to port in debug entry. After editing .env files, you have to recreate affected containers by  
`docker-compose up -d --force-recreate --no-deps <containers-names>`
  
  To debug container, run debug configuration before running docker configuration or starting docker containers from terminal.  

  
  


