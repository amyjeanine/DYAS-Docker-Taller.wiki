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

⏳ COMPLETAR cuando llegue la imagen del compañero: de quién es, el nombre `usuario/friendlyhello:tag`, qué cambié en el compose y qué pasó (incluido cualquier problema de compatibilidad, como puerto o nombre del servicio de Redis).
