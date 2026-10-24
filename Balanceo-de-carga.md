# Balanceo de carga

Archivo: `docker-compose.traefik.yaml`.

El servicio `web` ya no publica puertos. Solo Traefik v3.7 recibe el tráfico en el puerto 4000 y lo reparte entre las réplicas, según las etiquetas (labels) que Traefik lee de los contenedores y según su estado `healthy`. El dashboard queda en el puerto 8080. Lo levanté con 5 réplicas:

```
docker compose -f docker-compose.traefik.yaml up -d --build --scale web=5
```

Entré por `localhost:4000` y no por `127.0.0.1`, porque con `127.0.0.1` Traefik responde 404.

## Evidencia

Al recargar la página aparecen hostnames distintos, y coinciden con los contenedores de `docker ps`:

![06 hostname 1 76a1f846d607](images/06_hostname-1_76a1f846d607.png)

![06 hostname 2 68ec0c6b6005](images/06_hostname-2_68ec0c6b6005.png)

![06 hostname 3 2a7b4ed4048c](images/06_hostname-3_2a7b4ed4048c.png)

![06 docker ps 5 replicas y traefik](images/06_docker-ps-5-replicas-y-traefik.png)

![06 traefik up scale 5 y ps](images/06_traefik-up-scale-5-y-ps.png)

El dashboard de Traefik muestra los 5 servidores arriba (UP):

![07 dashboard traefik 5 servidores UP](images/07_dashboard-traefik-5-servidores-UP.png)
