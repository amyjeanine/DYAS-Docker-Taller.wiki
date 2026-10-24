# Taller de Docker

**Diseño y Arquitectura de Software · Universidad de La Sabana**

| Integrante | Correo institucional |
|---|---|
| Amy Jeanine Nossa Ramírez | aminora@unisabana.edu.co |

**Enlaces**

- Repositorio: https://github.com/amyjeanine/DYAS-Docker-Taller
- Imagen publicada: https://hub.docker.com/r/amyjean/friendlyhello
- Backend de AsisTec con su Dockerfile: https://github.com/amyjeanine/soporte-tecnico-corte2

**Qué hice**

Construí imágenes propias, armé una aplicación de dos servicios con Docker Compose, repartí la carga entre 5 réplicas con Traefik, publiqué mi imagen en Docker Hub y escribí un Dockerfile multi-stage para el backend de AsisTec, el proyecto de la materia.

**Índice**

1. [Imágenes](Imagenes)
2. [Caché de capas](Cache-de-capas)
3. [Compose](Compose)
4. [Balanceo de carga](Balanceo-de-carga)
5. [Registro](Registro)
6. [Proyecto AsisTec](Proyecto-AsisTec)
7. [Reflexión final](Reflexion-final)

**Entorno**

Trabajé en Windows 11 con Docker Desktop (WSL 2) y PowerShell. Esto es lo que devuelve `docker version`, con Client y Server funcionando:

![00 docker version](images/00_docker-version.png)
