https://docs.google.com/document/d/1-VwsUPeZZO0k5QXAZkrvDhCrtp_eJirndRDKUqVTcQI/edit 

 Ip for docker is set to 10.0.5.12, default gateway is 10.0.5.2 and DNS is 10.0.5.5

![image](https://user-images.githubusercontent.com/113813026/229392180-7da03bd1-2e5b-4839-a3a7-8a3c87a8a9c8.png)


To set the static IP I went inside the configuration for 00-installer-config.yaml which is inside the netplan directory. The configuration were set as followed

![image](https://user-images.githubusercontent.com/113813026/229392196-74a73a5a-b245-4b55-a978-311b5616bcd1.png)


The search is needed to search the domain for name resolution. We can also see that the IP, gateway and DNS are set here as well. 

Once this is set, run netplan apply to apply the new configured network settings.

To set the hostname i ran the command hostnamectl set-hostname docker01-anthony 

![image](https://user-images.githubusercontent.com/113813026/229392209-fc639b66-40e5-40d8-8e7e-887d6f328415.png)


As for creating a new sudo user it is the following commands

Useradd anthony
Passwd anthony
Usermod -aG sudo anthony


![image](https://user-images.githubusercontent.com/113813026/229392225-7e09da5c-4830-4293-b67e-f0b27f7c3d23.png)


After you sudo user is created you can start installing the docker 

To do so run the following commands:

sudo apt update

sudo apt install apt-transport-https ca-certificates curl software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

(command generates a key to use to install the docker)

sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"

apt-cache policy docker-ce

sudo apt install docker-ce

sudo systemctl status docker

To enable the docker use the command:

Sudo systemctl enable docker

Once docker is installed install docker-compose with the following commands: 


sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

sudo chmod +x /usr/local/bin/docker-compose

docker-compose --version


To compose a word press file configure a docker-compose.yml file 

![image](https://user-images.githubusercontent.com/113813026/229392249-69623caf-ee29-41b3-8ecd-8837d2a21516.png)


The configuration file should look like this. 

After this is configured run the command docker compose up -d

After the download is complete run docker ps to see if the docker pulled wordpress

![image](https://user-images.githubusercontent.com/113813026/229392281-58700a96-63fc-4710-926d-1b9d8dfafb1b.png)


It should look like this. 
