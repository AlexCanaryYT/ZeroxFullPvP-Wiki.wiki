# Encantamientos custom

Los encantamientos custom conviven con los vanilla y se aplican con libros. `/encantar` abre el catálogo; arrastra un libro sobre una pieza compatible en tu inventario. Si el objeto no es válido, la acción se cancela y el libro no se consume.

## Categorías y efectos

| Grupo | Encantamientos |
| --- | --- |
| Espadas y hachas | Robo de Vida, Congelar, Relámpago, Combo y Crítico. |
| Arcos | Explosión, Relámpago, Cazador, Escape, Molotov y Multi. |
| Pechera | Deflector. |
| Herramientas/minas | Excavador, Corte Cuádruple, Fortuna de Mina, Fortuna de Dinero y AutoPickup. |
| Set completo de armadura | Velocidad y Fuerza. |

Los encantamientos con probabilidad se activan según el porcentaje configurado; no funcionan en cada golpe o bloque. La mayoría tiene dos niveles, con una probabilidad/efecto distinto por nivel. **Velocidad** y **Fuerza** son excepciones: se activan solo al llevar las cuatro piezas de armadura con el mismo enchant y nivel. Consulta [Sets de armadura: Velocidad y Fuerza](https://github.com/AlexCanaryYT/ZeroxFullPvP-Wiki/wiki/Sets-de-Armadura).

Los efectos de combate respetan las zonas donde el PvP está permitido y las protecciones de clan/alianza. Los encantamientos de minería solo funcionan bajo las reglas de mina y para bloques válidos de su paleta. Fortuna de Mina duplica por probabilidad el drop; Fortuna de Dinero duplica por probabilidad la ganancia en minas monetarias; AutoPickup intenta colocar el drop real en el inventario y, si no cabe, lo deja caer como de costumbre.

## Retirar o configurar

`/desencantar` abre el menú para elegir un custom enchant del objeto que llevas en la mano. Antes de quitarlo pide confirmación; no devuelve el libro. Algunos encantamientos no se pueden retirar con ese menú y aparecen excluidos en la interfaz.

El staff puede consultar `/customenchant help` para ver comandos de entrega, aplicación, retirada y activación/desactivación de efectos. Los nombres, probabilidades, efectos, compatibilidades y lores se configuran en `enchants.yml`. El lore visible se puede activar o desactivar por encantamiento; eso no debería desactivar el efecto.
