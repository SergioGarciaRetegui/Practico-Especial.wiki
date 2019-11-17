# Diagrama de secuencia Servicio REST: Lugares de acopio por Usuario

![Diagrama de secuencia](https://github.com/SergioGarciaRetegui/Practico-Especial/blob/master/document/Diagrama%20Lugares%20de%20acopio%20para%20un%20usuario.jpg)

El esquema muestra la secuencia de comandos que se ejecutan al realizar la consulta sobre los lugares de acopio para un usuario.
En primer lugar la consulta es atendida por el controlador de servicios REST, este funciona direcciona la consulta al método indicado según el path recibido, en este caso el método que atiende la llamada es LugaresAcopioPorUsuario(...) dentro de este método se realiza la lógica de la consulta, en primer lugar se invoca al manejador DAO del  modelo de Usuarios, solicitándole que le devuelva el listado de recolecciones mas acorde a la geolocalización del usuario, para esto le envía como parámetro el id que lo identifica.
La consulta es atendida por el DAO de usuario, quien le solicita al manejador de la base de datos que le devuelva los datos del usuario identificado por el id obtenido por parámetro.
En segundo lugar invoca al manejador de la base de datos de los camiones para solicitarle el listado de camiones ya que estos contienen las recolecciones.
Una vez obtenidas los camiones, itera por cada uno para obtener la recolección que pase mas cerca de la geoposición del usuario.
Cada recolección mas cercana de cada camión es guardada en una lista de Recolecciones, la cual es devuelta al controlador de Servicios REST.
El controlador recibe la lista y la envía en el response de la consulta. 