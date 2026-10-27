# Registro

Publiqué la imagen en Docker Hub con una etiqueta de versión y con `latest`:

https://hub.docker.com/r/amyjean/friendlyhello

```
docker build -t amyjean/friendlyhello:0.1.0 -t amyjean/friendlyhello:latest .
docker push amyjean/friendlyhello:0.1.0
docker push amyjean/friendlyhello:latest
```

Para iniciar sesión usé un Personal Access Token de Docker Hub y no mi contraseña. Los dos tags apuntan al mismo digest (`3a1a83cd5aac`, linux/amd64, 48,88 MB comprimida).

![08 dockerhub tags](images/08_dockerhub-tags.png)

## Ejercicio 1: usar mi imagen publicada

Creé `docker-compose.registro.yaml`, igual al compose normal pero con `image: amyjean/friendlyhello:0.1.0` en lugar de `build: .`. Para comprobar que de verdad se descarga, primero borré la imagen local (`docker rmi`). Al levantarlo, Docker mostró `Pulled`, ambos servicios quedaron `healthy` y la página funciona.

![09 registro Pulled y ps](images/09_registro-Pulled-y-ps.png)

![09 pagina visitas 11](images/09_pagina-visitas-11.png)

El contador no empezó en 1 porque `./data` conserva las visitas de las pruebas anteriores.

## Ejercicio 2: usar la imagen de un compañero

Usé la imagen de un compañero, `itsn3m3515/friendlyhello:0.1.0` (https://hub.docker.com/r/itsn3m3515/friendlyhello), publicada con los tags `0.1.0` y `latest`. Copié mi compose del ejercicio 1 como `docker-compose.companero.yaml` y solo cambié la línea `image:` del servicio `web`.

Docker descargó la imagen (`Pulled`) y la página responde en http://localhost:4000. Cuando hice la primera captura de `docker compose ps`, `web` todavía estaba en `health: starting`, así que repetí el comando un par de minutos después y los dos servicios aparecen `healthy`.

![10 companero Pulled y ps](images/10_companero-Pulled-y-ps.png)

![10 companero ps healthy](images/10_companero-ps-healthy.png)

Se nota que es la imagen de mi compañero y no la mía: su página dice «Hola World!», mientras que mi imagen publicada dice «Hello World!». No hubo problemas de compatibilidad: su imagen también escucha en el puerto 8000 y se conecta al servicio `redis`.

![10 companero pagina](images/10_companero-pagina.png)
