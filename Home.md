## Welcome to the Docker container tutorial wiki!

### In the exercises we would be accessing a Virtual Machine provided to us by the African Research Cloud (ARC) 

ssh 154.114.10.182.xip.io

The userids to use for this tutorial are chpc01, chpc02, chpc03 ...

### Add an entry for the Docker repo
sudo echo "deb https://apt.dockerproject.org/repo ubuntu-xenial main" | sudo tee /etc/apt/sources.list.d/docker.list

### Update package index
sudo apt-get update

### Install Docker and extra packages (to support aufs)
sudo apt install docker-engine linux-image-extra-$(uname -r) linux-image-extra-virtual



