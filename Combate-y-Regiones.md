# Combate, muerte y protección

El tiempo de combate se define en `combat.duration`. Durante el combate se bloquean comandos salvo los incluidos en `combat.command-whitelist`. El action bar muestra la cuenta atrás. Matar a alguien no borra por sí mismo el tiempo restante.

Desconectarse con una etiqueta de combate provoca una muerte normal y aplica el flujo de muerte y atribución al oponente cuando existe. La pérdida del inventario depende del mundo o de las zonas configuradas para drops. Las regiones con PvP protegido bloquean daño; el flag `invincible` evita daño y pérdida de hambre. Elytras pueden retirarse y quedar bloqueadas mientras dure el combate según `gameplay.elytra-hit-swap`.

El loot de una muerte con killer puede reservarse para el asesino durante unos segundos. Durante la reserva otros jugadores y tolvas no lo recogen; luego vuelve a estar disponible. Sus opciones de duración y drops compactos están en `combat.death-loot`. Más detalles en [Reserva y protección del loot](https://github.com/AlexCanaryYT/ZeroxFullPvP-Wiki/wiki/Loot-de-Muerte).

## Regiones y mapa jugable

Las regiones normales son zonas con nombre y flags; las minas y los KOTH tienen sus propios comandos y configuración. Las regiones se seleccionan con una wand exclusiva:

```text
/region wand simple
/region wand advanced
```

El modo simple usa dos puntos. El avanzado dibuja el contorno horizontal por puntos; los límites verticales se pueden fijar aparte y, si no se fijan, abarcan la altura completa del mundo. `/region show <nombre>` alterna una visualización solo para quien la ejecuta; `/region info [nombre]` muestra detalles y puede detectar la región actual; `/region tp <nombre>` teletransporta a ella.

Las flags controlan acciones como build, use, PvP, daño, explosiones, portales y protección. `use` regula interacciones como abrir/usar bloques y objetos interactivos; `build` gobierna colocación/rotura según las reglas del plugin. La protección de regiones puede coexistir con minas: si no puedes minar, usa el diagnóstico de minería/debug para ver qué listener o flag deniega la acción.

El límite jugable se configura con `/playarea`: es una esfera, no una pared. Al salir se avisa y aumenta el daño según profundidad/tiempo; se puede previsualizar el volumen. El máximo vertical y el resto de opciones aparecen en `/playarea` y `config.yml`. Solo creativo lo evita; ser OP no es un bypass.

### Varias áreas y corredores

Puedes tener varias playareas en un mismo mundo. Cada una conserva su centro, radio y altura máxima. Si están separadas, el espacio entre ellas no queda permitido automáticamente: crea un corredor para conectar sus volúmenes sin levantar una pared invisible entre ambos.

```text
/playarea list
/playarea create <id> <radio>
/playarea setcenter <id>
/playarea setradius <id> <bloques>
/playarea setmaxheight <id> <Y>
/playarea show <id>
```

Para dibujar un corredor, elige dos áreas del mismo mundo y empieza un borrador. Usa la wand entregada para marcar una ruta de puntos siguiendo el camino; puede ser diagonal y tridimensional, no hace falta trazar una fila recta. Los extremos deben quedar dentro de sus respectivas playareas. Termina para guardar la ruta:

```text
/playarea corridor create <id> <área1> <área2> <radio>
/playarea corridor finish
```

Mientras editas, `/playarea corridor undo` quita el último punto y `/playarea corridor cancel` descarta el borrador. El radio controla el grosor del corredor; puedes ajustarlo después sin volver a marcar la ruta. Usa `show`, `info`, `list` o `delete` para visualizarlo, consultarlo, enumerarlos o eliminarlo:

```text
/playarea corridor radius <id> <radio>
/playarea corridor show <id>
/playarea corridor info <id>
/playarea corridor list
/playarea corridor delete <id>
```

La vista es visual y personal: no modifica bloques del mapa. El corredor amplía el espacio permitido alrededor de la ruta; no cambia los límites propios de las playareas.




