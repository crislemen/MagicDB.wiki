## Especificaciones

CARTA(**nombre**, tipo, fuerza, coste_mana, precio, resistencia, símbolo_expansión, descripción)

- nombre -> nombre de la carta el cual es único
- tipo -> tipo de la carta(criatura, humano, etc...)
- fuerza -> fuerza de carta
- coste_mana -> coste de mana de la carta
- precio -> precio de la carta
- resistencia -> resistencia de la carta(vida)
- símbolo_expansión -> símbolo de la expansión
- descripción -> descripción que tiene la carta

![entidad-artista](https://github.com/crislemen/MagicDB/blob/main/imagenes/relaciones-entidades/entidad-carta.png)

## Restricciones

- El nombre de la carta es único en todo el universo de magic, no existen dos carta con el mismo nombre
- Una carta puede ser de todos los tipos y tener mas de un tipo
- Una carta puede tener 0 de fuerza o infinito
- El coste de mana de una carta puede ser 0
- Una carta no puede tener 0 de resistencia
- Los símbolos de expansión son únicos por expansión