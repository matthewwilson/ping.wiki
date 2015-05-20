# Welcome to the ping wiki!
## Setup Dev Environment
1. Install Node
    
>     \# Note the new setup script name for Node.js v0.10
>     curl -sL https://deb.nodesource.com/setup_0.10 | sudo bash -
> 
>     \# Then install with:
>     sudo apt-get install -y nodejs

2. Install Mongodb

>     sudo apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10
>     echo "deb http://repo.mongodb.org/apt/debian "$(lsb_release -sc)"/mongodb-org/3.0 main" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list
>     sudo apt-get update
>     sudo apt-get install -y mongodb-org



