# Caché de capas

Docker guarda cada instrucción del Dockerfile como una capa y reutiliza una capa solo si ella y todas las anteriores no cambiaron. Por eso el orden importa.

## Qué hice

Cambié `Hello` por `Hola` en `app.py` y reconstruí. La capa de `pip install` salió como `CACHED`: solo se rehízo lo que viene después de copiar el código.

![03 cache pip install CACHED](images/03_cache-pip-install-CACHED.png)

## Comparación con el orden alternativo

`Dockerfile.orden-malo` hace `COPY . .` antes de `pip install`:

![orden malo dockerfile](images/orden-malo_dockerfile.png)

Medí tres rebuilds de cada variante, con caché, tras editar `app.py` (en segundos):

| Ronda | Orden bueno (dependencias primero) | Orden malo (código primero) | `pip install` en el orden malo |
|---|---|---|---|
| 1 | 3,6 | 19,6 | 15,0 |
| 2 | 19,0 | 16,6 | 10,9 |
| 3 | 3,6 | 16,8 | 11,1 |

En el orden bueno, `pip install` salió `CACHED` en las tres rondas. En el orden malo se volvió a ejecutar en las tres, y esa capa sola tardó entre 10,9 y 15,0 segundos.

La segunda ronda del orden bueno (19,0 s) es un valor atípico y no lo quité de la tabla. Revisé su log: en esa ronda el primer paso, cargar el Dockerfile, tardó 5,4 s (en las otras dos rondas tardó 0,0 s), y la exportación final 1,8 s. El tiempo extra vino de Docker Desktop y no de las capas: `COPY requirements.txt` y `pip install` salieron `CACHED` igual que en las otras rondas. Los pasos del log no suman los 19 s completos, así que no sé exactamente dónde se fue el resto del tiempo. Con tres mediciones no quise promediar ni descartar nada.

Con una sola dependencia pequeña la diferencia es de segundos. En un proyecto con muchas dependencias, como el backend de AsisTec con su `node_modules`, se nota mucho más.

![04a orden bueno 3 rondas](images/04a_orden-bueno-3-rondas.png)

![04b orden malo 3 rondas](images/04b_orden-malo-3-rondas.png)

## Conclusión

Cualquier cambio en `app.py` invalida la capa `COPY . .`. Si esa capa va antes de `pip install`, las dependencias se descargan de nuevo en cada cambio de código. Por eso las dependencias van primero.
