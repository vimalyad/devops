# Docker networks and bind mounts

## Isolate the frontend from the database

Create a frontend network and a database network. The backend joins both. Run these commands on a disposable Docker host.

```bash
docker network create lab-front
docker network create lab-data
docker run -d --name lab-web --network lab-front nginx:alpine
docker run -d --name lab-api --network lab-front alpine sleep 600
docker network connect lab-data lab-api
docker run -d --name lab-db --network lab-data redis:alpine
docker exec lab-api nslookup lab-web
docker exec lab-api nslookup lab-db
docker network inspect lab-data
```

The frontend and database share no network. Check the API container’s two addresses with `docker inspect lab-api`. A host network shares the host network namespace on Linux. An overlay network connects services across hosts in a swarm.

Remove only the resources created for this example.

```bash
docker rm -f lab-web lab-api lab-db
docker network rm lab-front lab-data
```

## Serve local content

Run this command from the current directory, open http://localhost:8080, then edit bindmount/index.html and refresh. The read-only mount lets Nginx serve changes without rebuilding the image. Press Ctrl+C to stop.

```bash
docker run --rm -p 127.0.0.1:8080:80 -v "$PWD/bindmount:/usr/share/nginx/html:ro" nginx:alpine
```
