## [Servicios REST](https://github.com/SergioGarciaRetegui/Practico-Especial/blob/master/doc/controller/ServiciosRESTController.html)

La aplicación permite acceder a los siguientes servicios REST

**Acopios Por Usuario**: Dado el id de un Usuario devuelve todas las deposiciones de residuos realizadas.  


**Path**: /servicios/usuario/{id}/acopios

***

**Acopios por usuario y rango de fechas**: Devuelve las deposiciones realizadas por un Usuario dentro de un rango de fechas pasado por parametro

**Path**: /servicios/usuario/{id}/fechaI/{fecIn}/fechaF/{fecF}

***

**Lugares de acopio para un Usuario**: Este servicio devuelve en base a la geoposicion de un Usuario los lugares de acopio (Punto Limpio) mas cercanos con los datos de recoleccion de estos puntos.

**Path**: /servicios/usuario/{id}/lugares

***

**Ahorro por Usuario**: Dado un Usuario devuelve la cantidad de Kg de residuos por el depositados en puntos limpios.

**Path**:/servicios/usuario/{id}/ahorro

***

**Ahorro por Usuario en rango de fechas**: Dado un Usuario devuelve la cantidad de Kg de residuos por el depositados en puntos limpios dentro de un rango de fechas dado.

**Path**: /servicios/usuario/{id}/fechaI/{fecIn}/fechaF/{fecF}/ahorro

***

**Aportes por Usuario**: dado un usuario devuelve un conjunto de tuplas que describen el tipo de residuos que deposito y la cantidad para cada uno.

**Path**: /servicios/usuario/{id}/aportes

***
**Residuos por Punto Limpio y rango de fecha **: Retorna un listado de los residuos procesados por un punto limpio dentro de un rango de fechas.

**Path**: /servicios/puntolimpio/{id}/fechaI/{fecIn}/fechaF/{fecF}/depositos

***

**Recurso reciclable**: Dado un nombre retorna si el mismo se corresponde con el de un residuo reciclabe.

**Path**: /servicios/residuo/{resid}/esReciclabe

***

**Punto Limpio lleno**:Dado un Punto Limpio retorna si el mismo llego al limite de su capacidad.

**Path**: /servicios/puntolimpio/{id}/lleno

***

**Ayuda recibida por una Ong**: dado el id de una Ong retorna el monto recibido en concepto de donaciones de residuos.

**Path**: /servicios/ong/{id}/ayuda

***## 

**Ayuda recibida por una Ong en un rango de fechas**: dado el id de una Ong retorna el monto recibido en concepto de donaciones de residuos dentro de un rango de fechas pasado por parametro.

**Path**: /servicios/ong/{id}/fechaI/{fecIn}/fechaF/{fecF}/ayuda

***

**Residuos procesados**: Returna una listas de tuplas punto limpio residuo y cantidad procesados por todos los punto limpio.

**Path**: /servicios/procesado

***

**Residuos procesados por fecha**: Returna una listas de tuplas punto limpio residuo y cantidad procesados por todos los punto limpio dentro de un rango de fechas.

**Path**: /servicios/procesado/fechaI/{fecIn}/fechaF/{fecF}/

***

**Ranking Punto Limpio**: retorna el listado de Puntos limpios ordenado en forma descendente segun la cantidad de residuos procesados.

**Path**: /servicios/ranking
