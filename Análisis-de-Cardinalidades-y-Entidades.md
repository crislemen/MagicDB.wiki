# Entidades

- **CARTA**(nombre, tipo, descripción, símbolo_expansión, coste_mana, fuerza, resistencia, precio)

- **FORMATO**(nombre, descripción, tipo)

- **EXPANSIÓN**(nombre, fecha_lanzamiento, símbolo)

- **BARAJA**(nombre, formato, precio, número_cartas, balance_mana, colores_baraja)

- **MANA**(nombre, tipo, descripción, mana_produce)
- **ARTISTA**(nombre, apellido1,apellido2,numero_artes)

# Relaciones
- Relación carta pertenece a formato

![relación carta-expansion](https://github.com/crislemen/MagicDB/blob/develop/imagenes/relaciones-entidades/carta-expansion.png)

- Relación carta tiene formato

![relación carta-formato](https://github.com/crislemen/MagicDB/blob/develop/imagenes/relaciones-entidades/carta-formato.png)

- Relación expansión posee formato

![relación expansión-formato](https://github.com/crislemen/MagicDB/blob/develop/imagenes/relaciones-entidades/expansion-formato.png)

- Relación Carta Participa Artista

![relacion carta-artista](https://github.com/crislemen/MagicDB/blob/develop/imagenes/relaciones-entidades/carta-artista.png)

- Relación ISA de baraja

![relación ISA de baraja](https://github.com/crislemen/MagicDB/blob/develop/imagenes/relaciones-entidades/ISA-baraja.png)