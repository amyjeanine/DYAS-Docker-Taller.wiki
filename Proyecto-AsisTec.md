# Proyecto: Dockerfile del backend de AsisTec

El enunciado trae como ejemplo una aplicación Spring Boot con Maven. El backend de AsisTec (el proyecto de la materia) es Node.js con Express, Socket.IO y SQLite, así que adapté el Dockerfile a Node. Está en el repositorio del proyecto: https://github.com/amyjeanine/soporte-tecnico-corte2 (commit `362ac50`).

## Qué hace el Dockerfile (`backend/Dockerfile`)

- **Etapa 1 (`deps`)**: parte de `node:22.22-bookworm-slim` e instala solo las dependencias de producción con `npm ci --omit=dev`. Jest, supertest y eslint no llegan a la imagen final.
- **Etapa 2**: parte de la misma imagen base, copia `node_modules` y `src/`, y corre con el usuario `node`, sin privilegios.
- **`HEALTHCHECK`** sobre `GET /api/salud`, el endpoint de salud que ya tenía la API. Al principio apunté a `/api/`, que responde 404; el healthcheck lo aceptaba por ser menor a 500, pero una captura con "Ruta no encontrada" no se veía bien. Lo cambié a un endpoint real que responde 200.
- **`CMD` con `node` directo** y no con `npm start`, para que las señales de Docker lleguen al proceso y el contenedor se apague limpio.

**Una aclaración honesta:** este backend no tiene paso de compilación. El multi-stage no sirve aquí para compilar como en el ejemplo de Maven. Sirve para dejar fuera las dependencias de desarrollo y la caché de npm, que no deben ir en la imagen final.

## Datos y configuración

- La base SQLite vive en un volumen nombrado (`datos-soporte:/data`), así que sobrevive a `docker compose down`.
- La configuración entra por variables de entorno. `JWT_SECRET` es obligatoria: si falta, Compose se detiene en lugar de arrancar con un secreto vacío.
- El repositorio trae `.env.example` y el `.env` real está en el `.gitignore`. Generé el secreto con un generador aleatorio seguro.
- El `.dockerignore` deja fuera `node_modules`, `tests`, `scripts`, `.env` y los archivos de configuración de eslint y jest.

## Evidencia

El backend queda `healthy` con `docker compose up -d --build`:

![11 asistec backend healthy final](images/11_asistec-backend-healthy-final.png)

![11 healthcheck inspect y git status](images/11_healthcheck-inspect-y-git-status.png)

No corre como root (`uid=1000(node)`), el tamaño de la imagen (343 MB de disco, 82,1 MB de contenido) y los logs sin errores:

![11b asistec id uid 1000 tamano logs](images/11b_asistec-id-uid-1000-tamano-logs.png)

La API responde desde el contenedor:

![12 asistec api salud ok](images/12_asistec-api-salud-ok.png)
