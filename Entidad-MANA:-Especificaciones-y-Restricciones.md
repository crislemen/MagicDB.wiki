## Especificaciones

**MANA(nombre, tipo, descripción, mana_produce)**

- nombre -> nombre del mana(bosque, montaña etc...)
- tipo -> tipo de mana(tierra basica, portal etc..)
- descripción -> descripción de la carta si la hubiese
- mana_produce -> mana que produce la carta

![imagen de entidad mana](https://github.com/crislemen/MagicDB/blob/develop/imagenes/relaciones-entidades/entidad-mana.png)

## Restricciones

- El nombre del mana es único
- Un mana solo puede ser de un tipo
- Un mana puede producir uno mana de un tipo, de varios o de todos incluso