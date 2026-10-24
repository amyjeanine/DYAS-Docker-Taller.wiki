# Reflexión final

**¿Qué diferencia hay entre una imagen y un contenedor? ¿Y entre un volumen y la capa de escritura del contenedor?**

La imagen es la plantilla de solo lectura: trae el sistema base, las librerías y el código. El contenedor es una instancia de esa imagen que está corriendo, con una capa de escritura propia encima. Esa capa desaparece cuando el contenedor se elimina. Un volumen vive fuera del contenedor y sus datos se conservan. Lo comprobé en el taller: con Redis guardando en `./data`, el contador llegó a 5, y después de `compose down` y `up` la siguiente visita marcó 6, aunque el contenedor era otro. En AsisTec la base SQLite va en un volumen nombrado por la misma razón, porque si estuviera en la capa de escritura se perdería con cada `docker compose down`.

**¿Por qué el orden de las instrucciones del Dockerfile afecta el tiempo de construcción?**

Docker reutiliza una capa solo si ella y todas las anteriores no cambiaron. Si las dependencias se instalan antes de copiar el código, un cambio en `app.py` solo invalida las capas posteriores y `pip install` sale como `CACHED`. En mis mediciones, con ese orden el rebuild tardó 3,6 s (dos de las tres veces), y con `COPY . .` antes de `pip install` tardó entre 16,6 y 19,6 s, porque `pip` se ejecutó de nuevo cada vez (entre 10,9 y 15,0 s solo en esa capa). Una de mis tres mediciones del orden bueno dio 19,0 s, que no encaja con las otras. No la oculté: en su log el paso de cargar el Dockerfile tardó 5,4 s, así que el retraso vino de Docker Desktop y no de las capas, que siguieron en `CACHED`.

**¿Por qué 5 réplicas en una sola máquina no dan alta disponibilidad?**

Porque las cinco comparten el mismo equipo, el mismo Docker y la misma red. Si esa máquina falla, fallan las cinco a la vez. Las réplicas ayudan a repartir carga y a seguir sirviendo si se cae un proceso, pero no si se cae el servidor. Además Redis es un solo contenedor, y si se cae se cuenta como un punto único de falla aunque Traefik esté repartiendo bien entre las réplicas. Para alta disponibilidad harían falta varios nodos y un orquestador como Kubernetes.

**¿Qué riesgos de seguridad tiene una imagen que corre como `root` o que incluye herramientas de compilación?**

Si alguien compromete la aplicación, como root tiene todos los permisos dentro del contenedor y le es más fácil escalar hacia la máquina anfitriona. Las herramientas de compilación (Maven, el JDK completo, gestores de paquetes, código fuente) aumentan la superficie de ataque, hacen la imagen más pesada y traen más paquetes que pueden tener vulnerabilidades. Por eso en friendlyhello usé el usuario `app` y en AsisTec el usuario `node`, y verifiqué con `id` que ninguno corre como root. En AsisTec, además, la etapa 1 deja fuera jest, supertest y eslint de la imagen final.

**Algo que aprendí haciendo el taller**

El error de gunicorn con `/home/app` me enseñó que "correr sin privilegios" no es solo poner `USER`: el usuario tiene que tener lo que el programa necesita, como su directorio personal. Y con el healthcheck de AsisTec aprendí que conviene apuntar a un endpoint real de salud y no a una ruta que "pasa" por casualidad.
