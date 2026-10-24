# Compose

El archivo `docker-compose.yaml` define dos servicios:

- **`web`**: se construye con el Dockerfile de la carpeta.
- **`redis`**: imagen publicada `redis:8.8`, con los datos guardados en `./data` mediante un volumen.

`web` espera a que Redis esté `healthy` gracias al `healthcheck` de Redis y a `depends_on` con `condition: service_healthy`. Sin esa condición solo esperaría a que el contenedor de Redis arrancara, no a que respondiera, y la aplicación podría fallar al conectarse.

## Evidencia

Recargué la página varias veces y el contador de visitas sube:

![05 compose up ps down](images/05_compose-up-ps-down.png)

![05 contador visita 1](images/05_contador-visita-1.png)

![05 contador visita 5](images/05_contador-visita-5.png)

## Persistencia

El contador había llegado a 5. Hice `docker compose down` y `up` otra vez, y la siguiente visita marcó 6, con otro hostname: el contenedor era nuevo, pero el conteo siguió, porque Redis guarda sus datos en `./data` y no en el contenedor. Esa carpeta está en el `.gitignore`, así que no se sube al repositorio.

![05b compose down y up](images/05b_compose-down-y-up.png)

![05b contador visita 6 tras reinicio](images/05b_contador-visita-6-tras-reinicio.png)
