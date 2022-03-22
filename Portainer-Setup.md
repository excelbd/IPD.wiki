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


[Next](https://github.com/excelbd/IPD/wiki/Traefik-Proxy-with-HTTPS--Setup)