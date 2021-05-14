## Especificaciones 

**CARTA(nombre, tipo, descripción, símbolo_expansión, coste_mana, fuerza, resistencia, precio)**

- nombre -> nombre de la carta el cual es único
- tipo -> tipo de carta(criatura, elfo..)
- descripción -> descripción de lo que hace la carta
- símbolo_expansión -> símbolo de expansión de la carta
- coste_mana -> coste de mana de la carta para jugarla
- fuerza -> fuerza de la carta(daño)
- resistencia -> resistencia de la carta(vida)
- precio -> precio de la carta(dinero real)

![imagen de entidad carta](https://github.com/crislemen/MagicDB/blob/develop/imagenes/relaciones-entidades/entidad-carta.png)

## Restricciones
- El nombre de la carta es único en todo el universo de MTG, por tanto no se puede repetir
- Una carta puede tener más de un tipo y puede ser de todos los tipos, un ejemplo de esto sería el metamorfo
- El símbolo de expansión es único para cada expansión
- El una carta puede costar mana de todos los colores o no costar mana(coste 0)
- Una carta puede tener fuerza 0 o infinita en caso de que aparezca *
- Una carta no puede tener 0 de resistencia y puede tener resitencia infinita si aparece *