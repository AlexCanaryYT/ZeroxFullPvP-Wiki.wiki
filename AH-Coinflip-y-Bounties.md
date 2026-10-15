# Casa de subastas, coinflip y bounties

## Casa de subastas

`/ah` abre el mercado. `/ah sell <precio>` vende el objeto de la mano; `/ah own` permite revisar/retirar anuncios; `/ah sales` muestra operaciones y saldo pendiente; `/ah mailbox` recoge objetos comprados/devueltos. El comprador no puede comprarse su propio anuncio. El dinero de una venta offline queda pendiente para reclamar. Staff dispone de búsqueda e historial administrativo.

El número de anuncios base, duración, materiales bloqueados y prefijo de permisos están en `auction-house` de `config.yml`. El item queda bajo custodia del mercado mientras se anuncia; no edites la base de datos ni manipules el objeto durante una operación.

## Coinflip

`/coinflip` abre apuestas, historial y top. `/coinflip crear <cantidad>` reserva el dinero al publicar; otra persona acepta y el ganador se decide 50/50. La animación se reproduce en el menú si sigue abierto; si se cerró, el resultado llega sin reabrirlo. Si no se acepta antes de expirar, el creador recupera el importe. `/coinflip cancelar`, `historial`, `top` y `cobrar` completan el flujo.

## Bounties

`/bounty` muestra objetivos con recompensa; se puede aportar desde la cabeza del jugador. No se permite aportarse a uno mismo, al clan ni a aliados. Solo se cobra cuando otro jugador válido elimina al objetivo. Hay recompensas automáticas por hitos de killstreak y manuales; staff puede pausar cada sistema y retirar bounties incluso de jugadores offline. El detalle está en [Menú de Bounty](https://github.com/AlexCanaryYT/ZeroxFullPvP-Wiki/wiki/Menu-de-Bounty).




