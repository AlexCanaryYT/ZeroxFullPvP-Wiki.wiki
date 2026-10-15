# Kits, creadores y habilidades

## Kits

`/kit` y `/kits` abren el menú de kits. También puedes reclamar uno directamente con `/kit <nombre>`. La ficha del kit indica si está bloqueado por nivel, permiso o cooldown. Un kit no se entrega parcialmente: si no cabe completo, libera espacio y vuelve a intentarlo.

El staff configura kits, contenido, permisos, niveles y tiempos con los comandos de `/kit help`. Puede designar un kit de primera entrada con `/kit default <id|none>`. Los objetos entregados pueden marcarse como irrompibles según la configuración del servidor.

## Votar por creadores

`/creadores` muestra las opciones disponibles. Cada jugador puede votar una sola vez por UUID; el voto es permanente. La opción elegida está asociada a un kit de creador y no debe poder reclamarse saltándose la votación con `/kit`. Para consultar o auditar votos, el staff usa `/votoscreadores`.

## Habilidades

Las habilidades son objetos especiales que se activan en combate. El catálogo incluye:

- **Gancho:** caña que impulsa al usuario hacia el punto donde se lanza.
- **Bola de Intercambio:** al impactar a un enemigo, intercambia posiciones.
- **Onda de Choque:** empuja hacia atrás a enemigos cercanos.
- **Orbe Congelante:** lanza un proyectil que encierra temporalmente al rival.
- **Telaraña Portátil:** lanza un proyectil que coloca una telaraña temporal allí donde quepa.
- **Arco Ender:** dispara una flecha y permite teletransportarse a un punto seguro.

Cada habilidad puede tener cooldown, usos, permiso, nombre y lore propios. El staff consulta `/ability help` para editar o entregar objetos y para activar/desactivar habilidades de emergencia. Las habilidades que crean bloques temporales deben limpiar el área sin cambiar permanentemente el mapa; las zonas con PvP desactivado bloquean su uso o sus efectos dentro de ellas.
