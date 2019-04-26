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
* Clone osf repository to chosen directory:  
```
$ mkdir your_dir_name
$ cd your_dir_name
$ git clone https://github.com/providedh/osf.io
```  
* Note: to recreate the container, e.g. after making changes to code it executes or changing some configurations, you need to run:  
`docker-compose up --force-recreate --no-deps <container_name>`  
in osf.io directory.  
  
1. to create initial settings for osf and osf api, do:
```
$ cp ./website/settings/local-dist.py ./website/settings/local.py
$ cp ./api/base/settings/local-dist.py ./api/base/settings/local.py
$ cp ./docker-compose-dist.override.yml ./docker-compose.override.yml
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



