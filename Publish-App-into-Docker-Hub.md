## To publish our application image into docker hub we need to [create and account](https://hub.docker.com/) in Docker Hub

* **Now Create two repository for our web & api docker image which we build previously** 
![image](https://user-images.githubusercontent.com/92359442/159673085-93f95ce7-e92e-4a18-9d78-0bc303a1b36a.png)
* Create Repository for API Repository name is `ipd-api`
* Create Repository for WEB Repository name is `ipd-web`

![image](https://user-images.githubusercontent.com/92359442/159673985-4f5e965e-215f-4791-bb0a-94e456479bcf.png)

## Now we are ready to published our docker image into docker hub

* **Run the following command in `Command Prompt`**
* Before published check our docker images which we already build 
* To check docker images Open `Command Prompt` and run `docker images`

![image](https://user-images.githubusercontent.com/92359442/159675503-98600542-2466-459d-9fd1-a3312262e836.png)

* Now you can see something like that in your terminal 
## Yeah It's time to published our docker image 

* Run the following Command to push docker images into your docker hub repository 
## Before push our docker image we need to know what we actually doing
* `docker push` -> this command push our images into docker hub
* `excelazmin` -> after that we need to define username of our docker hub which is for me `excelazmin` then `/` 
* `ipd-web` -> this is our image name
* `v0.0.1` -> this is the version or our docker image
* **Now Push Our Images into Docker Hub**
* `docker push excelazmin/ipd-web:v0.0.1` 
* `docker push excelazmin/ipd-api:v0.0.1`


[Next](https://github.com/excelbd/IPD/wiki/Production-Setup#)