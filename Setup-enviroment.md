### Using ubuntu 18.04 lxc

# install mongo database server
follow the instruction in https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/

`echo "deb [ arch=amd64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/4.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.0.list`

`sudo apt-get update`

`sudo apt-get install -y mongodb-org`


# install Nodejs and npm

`wget -qO- https://deb.nodesource.com/setup_10.x | sudo -E bash -`

`sudo apt-get install -y nodejs`

# install git
apt install git

# Clone the project 
`cd ~`

`git clone https://github.com/BrokenPen/Pewss`
cd ~/Pewss
mkdir Server/MongoDB 
mkdir mongodLogs
touch mongodLogs/logs

# 
apt install redis-server
npm i webpack
npm i dpro
cd ~/Pewss
./scripts/build.sh


