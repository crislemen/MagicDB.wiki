## Paso a tabla  
Cada entidad en principio sin contar con las claves foraneas ni las cardinalidades está de la siguiente manera:

BARAJA(**_codigo_**,nombre,formato,precio,numero_cartas,balance_mana,colores)  
CARTA(_**nombre**_,tipo,descripcion,coste_mana,fuerza,resistencia,precio)  
MANA(_**nombre**_,tipo,descripcion,mana_produce)  
ARTISTA(_**codigo**_,nombre,apellido1,apellido2,numero_artes)  
FORMATO(**_nombre_**,descripcion,baneo)  
EXPANSION(**_simbolo_**,nombre,fecha_lanzamiento)  

- **BARAJA tiene MANA** .Cardinalidad N:M. Se crea una nueva tabla con las claves primarias de estas.  
BARAJA_MANA(_**codigo_baraja,nombre_mana**_)
- **BARAJA tiene CARTA**.Cardinalidad N:M. Se crea una nueva tabla con las claves primarias de estas.  
BARAJA_CARTA(_**codigo_baraja,nombre_carta**_)  
- **ARTISTA participa CARTA**.Cardinalidad 1:N. Proagación de la clave del lado 1 al lado N.    
CARTA(_**nombre**_,tipo,descripcion,coste_mana,fuerza,resistencia,precio,_codigo_artista_)  
- **CARTA tiene FORMATO** .Cardinalidad N:1 .Propagación de la clave del lado 1 al lado N.  
CARTA(**_nombre_**,tipo,descripcion,coste_mana,fuerza,resistencia,precio,_codigo_artista,nombre_formato_)
- **CARTA pertenece EXPANSIÓN**. Cardinalidad N:1.Propagación de la clave del lado 1 al lado N.  
CARTA(**_nombre_**,tipo,descripcion,coste_mana,fuerza,resistencia,precio,_codigo_artista,nombre_formato,simbolo_expansión_)  


Finalmente el paso a tabla queda de la siguiente manera:  

|Entidad|Atributos|
|:---|:---:|
|BARAJA|(**codigo**,nombre,formato,precio,numero_cartas,balance_mana)|
|CARTA|(**nombre**,tipo,descripcion,coste_mana,fuerza,resistencia,precio,_codigo_artista,nombre_formato,simbolo_expansión_)|
|MANA|(**nombre**,tipo,descripcion,mana_produce)|
|BARAJA_MANA|(_**codigo_baraja,nombre_mana**_)|
|BARAJA_CARTA|(_**codigo_baraja,nombre_carta**_)|
|ARTISTA|(**codigo**,nombre,apellido,numero_artes)|
|FORMATO|(**nombre**,descripcion,baneo)|
|EXPANSION|(**simbolo**,nombre,fecha_lanzamiento)|

## Normalización
### Primera forma normal
BARAJA(codigo,nombre,precio,numero_cartas,balance_mana,formato,colores)  
CARTA(nombre,tipo,descripcion,coste_mana,fuerza,resistencia,precio,codigo_artista,nombre_formato,simbolo_expansión)  
MANA(nombre,tipo,descripcion,mana_produce)  
BARAJA_MANA(codigo_baraja,nombre_mana)  
BARAJA_CARTA(codigo_baraja,nombre_carta)  
ARTISTA(codigo,nombre,apellido1,apellido2,numero_artes)  
FORMATO(nombre,descripcion,baneo)  
EXPANSION(simbolo,nombre,fecha_lanzamiento)  

Para que una entidad esté en primera forma normal todos los atributos de la misma contienen valores atómicos.Es decir, no hay grupos repetitivos.En este caso hay varios casos:

- Una baraja puede tener varios formatos por lo que hay que crearse una nueva tabla en la que está la clave primaria de baraja y el atributo formato como claves primarias de esta nueva tabla.    
BARAJA-FORMATO(**_codigo_baraja_,formato**)  
- Una baraja puede tener varios colores por lo que hay que crearse una nueva tabla en la que está la clave primaria de baraja y el atributo colores como claves primarias de esta nueva tabla.  
BARAJA-COLORES(**_codigo_baraja_,colores**)  
- El mana puede producir mas de un mana por lo que hay que crearse una nueva tabla en la que esté la clave primaria de mana y el atributo mana_produce como claves primarias de esta nueva tabla.  
MANA-PRODUCE(nombre_mana,mana_produce)  

Con esto las tablas quedarían de la siguiente manera en primera forma normal:  

|Entidad|Atributos|
|:---|:---:|
|BARAJA|(_**codigo**_,nombre,precio,numero_cartas,balance_mana) |
|BARAJA-FORMATO|(**_codigo_baraja_,formato**)|
|BARAJA-COLORES|(**_codigo_baraja_,colores**)|
|CARTA|(**nombre**,tipo,descripcion,coste_mana,fuerza,resistencia,precio,_codigo_artista,nombre_formato,simbolo_expansión_) |
|MANA|(**nombre**,tipo,descripcion_)|
|MANA-PRODUCE|(**_nombre_mana_,mana_produce**)|
|BARAJA_MANA|(_**codigo_baraja,nombre_mana**_)|
|BARAJA_CARTA|(_**codigo_baraja,nombre_carta**_) |
|ARTISTA|(**codigo**,nombre,apellido1,apellido2,numero_artes) |
|FORMATO|(**nombre**,descripcion,baneo) |
|EXPANSION|(**simbolo**,nombre,fecha_lanzamiento)  |
  
### Segunda y Tercera forma normal
Como no tenemos tablas con claves primarias conjuntas ni hay atributos que dependan transitivamente de otros atributos ya tenemos la base de datos normalizada  

|Entidad|Atributos|
|:---|:---:|
|BARAJA|(_**codigo**_,nombre,precio,numero_cartas,balance_mana)  |
|BARAJA-FORMATO|(**_codigo_baraja_,formato**) |
|BARAJA-COLORES|(**_codigo_baraja_,colores**)|
|CARTA|(**nombre**,tipo,descripcion,coste_mana,fuerza,resistencia,precio,_codigo_artista,nombre_formato,simbolo_expansión_)|
|MANA|(**nombre**,tipo,descripcion_) |
|MANA-PRODUCE|(**_nombre_mana_,mana_produce**)|
|BARAJA_MANA|(_**codigo_baraja,nombre_mana**_)|
|BARAJA_CARTA|(_**codigo_baraja,nombre_carta**_)|
|ARTISTA|(**codigo**,nombre,apellido1,apellido2,numero_artes)|
|FORMATO|(**nombre**,descripcion,baneo)|
|EXPANSION|(**simbolo**,nombre,fecha_lanzamiento)|
