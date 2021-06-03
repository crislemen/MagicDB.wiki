## Especificaciones

BARAJA(**codigo**,nombre ,formato, precio, numero_cartas, balance_mana, colores)

- codigo -> código de la baraja el cual es único
- nombre -> nombre de la baraja
- formato -> formato en el cual se jugara la baraja
- precio -> value de la baraja
- numero_cartas -> numero de cartas que tiene la baraja
- balance_mana -> balance de mana que tiene la baraja
- colores -> colores de la baraja

## Restricciones

- La baraja solo se podrá jugar en un formato el cual se adecue a las cartas que tiene, es decir en el formato **pauper** no se podrán jugar barajas con cartas raras ni poco comunes
- El numero de cartas de la baraja dependerá del formato, si el formato es pauper el numero base es 60, si el commander es 100 etc...
- Una baraja puede estar formada por más de un color