## **Run the following Command Step by Step**

* //Your Domain
* export DOMAIN=portainer.example.com
* export NODE_ID=$(docker info -f '{{.Swarm.NodeID}}')
* docker node update --label-add portainer.portainer-data=true $NODE_ID
* //Create the Docker Compose file
* curl -L dockerswarm.rocks/portainer.yml -o portainer.yml
* //Deploy the stack
* // to update/install the portainer to the community edition, edit the yaml and change portainer image tag to portainer/portainer-ce and deploy the stack.
* docker stack deploy -c portainer.yml portainer
* docker stack ps portainer

### Now Brows Your Portainer Web UI using your domain which is we already declared in top _{portainer.example.com}_
### Here we go, 
* Login to your Portainer with your username & password 
* Now You can see the Portainer screens like that 

![image](https://user-images.githubusercontent.com/92359442/159457549-0a5b67d5-81ee-4661-8294-e689f89d57ca.png)


[Next](https://github.com/excelbd/IPD/wiki/Configure-Project-API)