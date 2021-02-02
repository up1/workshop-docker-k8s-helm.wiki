# Workshop :: [Docker Swarm](https://docs.docker.com/engine/swarm/)

## Create Cluster
```
$docker swarm init
$docker swarm init --advertise-addr=<ip of node>
$docker node ls
```

## Deploy stack with docker-compose file (v3+)
```
$docker stack deploy --compose-file docker-compose-deploy.yml demostack
$docker stack services demostack

ID             NAME                MODE         REPLICAS   IMAGE                  PORTS
rzine25jx77f   demostack_backend   replicated   1/1        somkiat/backend:0.1
kx25xfsmjm3v   demostack_fronend   replicated   1/1        somkiat/frontend:0.1   *:9999->80/tcp
oss1wo2pzndr   demostack_mongo     replicated   1/1        somkiat/mongo:0.1

$docker service ls
```

Access to url = `http://localhost:9999`

## Scaling frontend and backend
```
$docker service scale demostack_fronend=5
$docker service scale demostack_backend=5

$docker stack services demostack

ID             NAME                MODE         REPLICAS   IMAGE                  PORTS
rzine25jx77f   demostack_backend   replicated   5/5        somkiat/backend:0.1
kx25xfsmjm3v   demostack_fronend   replicated   5/5        somkiat/frontend:0.1   *:9999->80/tcp
oss1wo2pzndr   demostack_mongo     replicated   1/1        somkiat/mongo:0.1

// Containers in all nodes
$docker node ps
```
# Leave node from Swarm
```
$docker stack rm demostack
$docker swarm leave --force
```
