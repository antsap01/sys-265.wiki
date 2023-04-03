https://docs.google.com/document/d/1psuF7hZPduZvKX215wrQ4jtGTskwHK458gpeQhw2DAo/edit
Ghost configuration:

To install ghost we must first run the command sudo apt-get remove docker docker-engine docker.io containerd runc to get rid of any previous docker/docker-compose versions on the system. 

Next we run these series of commands 

sudo apt-get update
sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
 
These commands will install the necessary packages that are required for docker

Next we have to add the docker gpg key inorder to verify the packages we just installed. This will prove the integrity of the packages. Do this by running this command.

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

The Next command we have to run is the one bellow: 

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

This command sets up the repository so we can download the docker engine and the docker compose. 

Once this is done run this command to install the docker engine/compose 

sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose

To check if this downloaded properly run the following command 

docker  - -version 
 
docker-compose  - -version 
The outputs of - - version commands should look like this 

![image](https://user-images.githubusercontent.com/113813026/229392421-51d89a94-98bd-46db-8464-b3279e793045.png)


Once the docker engine and docker compose are downloaded onto you system, we can start the installation of GHOST

To start run the following command: 

docker run -d --name my-ghost-blog -e url=http://localhost:2368 -p 2368:2368 ghost

![image](https://user-images.githubusercontent.com/113813026/229392434-360628ce-cb73-4d23-aaa0-8bab554536f6.png)


The output should look this this. Docker should be able to pull the ghost image from the library. 

Once this is done make a directory for your ghost congiurtions and a docker-compose.yml file 

Do this by running the commands 

mkdir my-ghost-blog

(go into your new directory by using the cd command)

Create docker-compose.yml file: 

touch docker-compose.yml





Once this file is created go inside the file and create the following configuration file



Once this is created save the following file and run docker-compose up -d to start run the docker-compose.yml file 

To check this run docker ps to check inf your GHOST is running



Now you can go into the web interface by typing in [http://localhost:2368](http://docker01-anthony:2368/)/ghost 



You should be sent to a setup page



Once logged in you should see something like this

We can add a new post by going to post and clicking the + button. This will bring you to a page were you can create a publish you post.

Once a post is created it should be show here





Video link :

https://drive.google.com/file/d/13hkiazv01-Jj2mjGLpytVpaSkYx8rRxk/view