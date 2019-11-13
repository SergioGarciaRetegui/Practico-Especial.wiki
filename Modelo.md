# Modelo de la aplicacion

![DER Gestion de Puntos Limpios](https://github.com/SergioGarciaRetegui/Practico-Especial/blob/master/document/DER%20PuntosLimpios.jpg)

## Entidades:

**[Usuario](https://github.com/SergioGarciaRetegui/Practico-Especial/blob/master/doc/model/Usuario.html)**: Define objetos que representan los usuarios del sistema los cuales realizaran los acopios de residuos en los Punto Limpios de la ciudad. Ademas de persistir sus datos principales se registra su geoposicion la cual da acceso a varios servicios. 

**[Punto Limpio](https://github.com/SergioGarciaRetegui/Practico-Especial/blob/master/doc/model/PuntoLimpio.html)**: Esta clase define objetos que representa los PuntoLimpio en donde depositar los residuos de los cuales es importante registrar su geoposicion, capacidad de almacenamiento como atributos principales

**[Ong](https://github.com/SergioGarciaRetegui/Practico-Especial/blob/master/doc/model/Ong.html)**: Define objetos que representan las Ong beneficiadas por los residuos reciclados.

**[Camión](https://github.com/SergioGarciaRetegui/Practico-Especial/blob/master/doc/model/Camion.html)**: Define objetos del tipo Camión persistiendo sus datos principales marca, patente, capacidad y geoposicion

**[Donación](https://github.com/SergioGarciaRetegui/Practico-Especial/blob/master/doc/model/Donacion.html)**: Define objetos que representan a donaciones realizadas a una Ong detallando el tipo y cantidad de residuo reciclable donado.

**[Residuo](https://github.com/SergioGarciaRetegui/Practico-Especial/blob/master/doc/model/Residuo.html)**: Define objetos que representan los residuos reciclados, es importante su nombre y su valor de referencia por Kg.

**[Recolección](https://github.com/SergioGarciaRetegui/Practico-Especial/blob/master/doc/model/Recoleccion.html)**: Esta clase define objetos que representan los puntos de recolección contiene referencias al camión que realizara la recolección, al punto limpio en donde se llevara a cabo y al rango de hora a la cual se hará efectiva la recoleccion en dicho punto.

**[Acopio](https://github.com/SergioGarciaRetegui/Practico-Especial/blob/master/doc/model/Acopio.html)**: Esta clase instancia los depositos de residuos realizados por un usuario.