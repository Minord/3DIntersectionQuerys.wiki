# Intersecciones en un lugar y tiempo determinado entre diferentes trayectoria.

### Descripción del problema:

Dado un conjunto de trayectorias que se componen por puntos de geolocalizacion y tiempo (lon, lat, time), se necesita para una trayectoria poder buscar con cierto rango admisible en un lugar y tiempo(fecha y hora) con cualquiera de las otras trayectorias que se determine como conjunto para evaluar. 

### Datos de entrada: 
Para el desarrollo de la posible solución se experimenta con un dataset que consiste en puntos de rastreo de taxis en la ciudad de beijing a lo largo de casi dos dias. En nuestra DB solo tenemos el 60% del dataset que vendria a ser 7 millones de puntos con unos 7 mil taxis.

~~~~sql
SELECT * FROM taxis_recors
~~~~

### Herramientas:
**PostgreSQL:** Base de datos.

**PostGIS:** Extension para la base de datos que probee de datos y funciones especificas para Informacion Geografica.

**QGIS:** Para visualizar los resultados de las consultas.

<img src="https://render.githubusercontent.com/render/math?math=e^{i +\pi} =x+1">