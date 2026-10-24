# Imágenes

## hello-world

Construí la primera imagen de la guía con `docker build --progress=plain -t helloapp:v1 .` desde la carpeta `hello-world/`.

![hello world build y docker images](images/hello-world_build-y-docker-images.png)

## friendlyhello

La aplicación es un Flask pequeño que cuenta visitas en Redis y muestra el hostname del contenedor. Estas son las decisiones del Dockerfile y para qué sirve cada una:

| Decisión | Para qué sirve |
|---|---|
| `FROM python:3.14-slim` | Imagen oficial con versión fija. La construcción no cambia sola con el tiempo, y `slim` pesa menos que la completa. |
| `COPY requirements.txt` y `RUN pip install` antes de copiar el código | Las dependencias casi nunca cambian y el código sí. Así Docker reutiliza la capa de `pip` (ver la página de caché de capas). |
| `COPY . .` después | El código va al final porque es lo que más se edita. |
| `.dockerignore` | Evita que `data/`, los archivos de Compose y `.git` entren a la imagen. |
| `USER app` | El proceso no corre como root. |
| `HEALTHCHECK` sobre `/health` | Es un endpoint que no depende de Redis. Docker sabe si la aplicación responde, y Compose y Traefik lo usan. |
| `CMD gunicorn ... --workers 2` | Servidor de producción en lugar del servidor de desarrollo de Flask. |

### Un error que me tocó resolver

Con el Dockerfile tal como venía, el usuario `app` se creaba con `--no-create-home`. Al arrancar, gunicorn falló con `[Errno 13] Permission denied: '/home/app'`: la versión 26.2.0 intenta crear su socket de control en el directorio personal del usuario y ese directorio no existía.

![error gunicorn permission denied](images/error_gunicorn-permission-denied.png)

Lo arreglé cambiando a `useradd --system --create-home app`. Después del cambio el log muestra `Control socket listening at /home/app/.gunicorn/gunicorn.ctl`.

![fix gunicorn control socket ok](images/fix_gunicorn-control-socket-ok.png)

### Evidencia

`docker build --check .` termina sin advertencias:

![01 build check sin advertencias](images/01_build-check-sin-advertencias.png)

La página en http://localhost:4000, el contenedor `healthy` en `docker ps` y el usuario sin privilegios (`uid=999(app)`):

![02a pagina localhost 4000](images/02a_pagina-localhost-4000.png)

![02b docker ps healthy y uid 999](images/02b_docker-ps-healthy-y-uid-999.png)
