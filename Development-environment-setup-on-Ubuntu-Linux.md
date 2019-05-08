In this article we'll come trough setup of programming environment for osf.io on Ubuntu Linux.

Make sure you use a LTS version of Ubuntu, according to https://docs.docker.com/install/linux/docker-ce/ubuntu/#prerequisites

Before installing any new packets, it is recommended to perform full system update and reboot, to load any changed kernel modules.

## Installing docker
* Update the `apt` package index:

      $ sudo apt-get update

* Install packages to allow `apt` to use a repository over HTTPS:

      sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common

* Add Docker's official GPG key:

      $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

  Verify that you now have the key with the fingerprint `9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88`, by searching for the last 8 characters of the fingerprint.

      $ sudo apt-key fingerprint 0EBFCD88
    
      pub   rsa4096 2017-02-22 [SCEA]
            9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88
      uid           [ unknown] Docker Release (CE deb) <docker@docker.com>
      sub   rsa4096 2017-02-22 [S]
