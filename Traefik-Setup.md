## **Run the following Command Step by Step**


* docker network create --driver=overlay traefik-public
* export NODE_ID=$(docker info -f '{{.Swarm.NodeID}}')
* docker node update --label-add traefik-public.traefik-public-certificates=true $NODE_ID
* // add your mail
* export EMAIL=admin@example.com 
* // add your domain
* export DOMAIN=traefik.example.com
* export USERNAME=Admin
* //AVOID all sorts of characters [~!@#$%, etc.] as a pass
* export PASSWORD=Admin3213
* export HASHED_PASSWORD=$(openssl passwd -apr1 $PASSWORD)
* //Deploy the stack
* curl -L dockerswarm.rocks/traefik-host.yml -o traefik-host.yml
* docker stack deploy -c traefik-host.yml traefik
* docker stack ps traefik


[Next](https://github.com/excelbd/IPD/wiki/Portainer-Setup)

