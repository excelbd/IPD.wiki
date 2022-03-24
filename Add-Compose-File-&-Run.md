* **Add Docker Compose file on your project root directory and file name must be like like this `docker-compose.yml`**
* **Past the Docker Compose Code from [here](https://github.com/excelbd/IPD/wiki/dev-compose.yml)**
* **Now open Command Prompt from your project root directory**
* **Run the command for first time `docker-compose up`**
* **After running all container you can brows your project with this link**
* `http://localhost:8033/` **-> For Web**
* `http://localhost:8032/swagger/index.html` **-> For API** 
* **When make some changes in your project then run the project with this command `docker-compose up --build -d`**
## Here some basic command for docker which we can use in our project
* `docker-compose down` **-> Down all container**
* `docker-compose start` **-> Start all container**
* `docker-compose stop` **-> Stop all container**
* `docker-compose restart` **-> Restart all container**
* `docker images` **-> See all docker images**
* `docker ps` **-> See all running docker container**
* `docker ps -a` **-> See all container in our pc**
* `docker rm (container id)` **-> Remove docker container**
* `docker rmi (image id)` **-> Remove docker image**