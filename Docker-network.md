## Workshop 01
```
docker network create dude
docker container run -d --net dude --net-alias search nginx:alpine
docker container run -d --net dude --net-alias search nginx:alpine
docker container run -d --net dude --net-alias search nginx:alpine
docker container ls
docker container inspect <id/name   >

docker container run --rm --net dude alpine nslookup search
docker container run --rm --net dude centos curl -v search:80
docker container ls
```

## Workshop 02
```
# Create network
docker network create internal

# Create web
docker run -d --net internal --net-alias web --name web1 somkiat/hello
docker run -d --net internal --net-alias web --name web2 somkiat/hello
docker run -d --net internal --net-alias web --name web3 somkiat/hello  

docker container run --rm --net internal alpine nslookup web

# Create reverse proxy (expose port 8080:8080)
docker run -d --net internal -p 8080:8080 --name reverse-proxy-01  somkiat/reverse-proxy

# Testing 
curl localhost:8080
curl localhost:8080
curl localhost:8080
```

## Working with docker compose

```
version: "3"
services:
  web:
    image: somkiat/hello

  reverse-proxy:
    image: somkiat/reverse-proxy
    ports:
      - 8080:8080
  
```

Run
```
$docker-compose up -d --scale web=3
$docker-compose ps

// Testing 
$curl localhost:8080
$curl localhost:8080
$curl localhost:8080

$docker-compose down
```