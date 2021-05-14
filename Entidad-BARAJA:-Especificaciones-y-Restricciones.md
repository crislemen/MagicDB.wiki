## Especificaciones

**BARAJA(nombre, formato, precio, número_cartas, balance_mana, colores)**

- codigo -> código de la baraja
- nombre -> nombre de la baraja
- formato -> formato de la baraja
- precio -> precio base de la baraja
- número_cartas -> número de cartas base que tiene la baraja dependiendo del formato
- balance_mana -> balance de mana de la baraja dependiendo del tipo de baraja(pueden haber barajas hasta con uno de mana, pero dependiendo del formato los mínimo recomendable es de 20 para arriba)
- colores -> colores de la baraja 

![imagen de entidad baraja](https://raw.githubusercontent.com/crislemen/MagicDB/develop/imagenes/relaciones-entidades/ISA-baraja.png)

## Restricciones

- El código de la baraja es único
- Una baraja solo se puede jugar en un formato
- Dependiendo del formato la baraja tendrá un numero X de cartas base mínima
- Una baraja puede ser de uno, varios o de todos los colores 