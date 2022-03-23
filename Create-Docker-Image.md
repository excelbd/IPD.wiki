## Create Docker Image For our Application
**To Create Docker Image Enter the Root Directory of our Application and 
Run This Command**

## Before run this we need to know what we actually doing 
* `docker build` -> this command help us to create an image
* `-t` -> we can define Tag & version of our application here 
* `--file` -> here we give the path of our application's Dockerfile 
## Now Create Docker Image for API
* `docker build -t ipd-api:v0.0.1 --file .\IPD.Api\Dockerfile .`
## Now Create Docker Image for WEB
* `docker build -t ipd-web:v0.0.1 --file .\IPD.Web\Dockerfile .`


[Next](https://github.com/excelbd/IPD/wiki/Publish-App-into-Docker-Hub)