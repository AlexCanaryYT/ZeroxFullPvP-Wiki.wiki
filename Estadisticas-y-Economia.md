# Estadísticas, niveles y tiempo activo

Las kills, muertes, rachas, niveles y progreso pertenecen al sistema propio del plugin. Las kills rechazadas por el filtro anti-farm no se suman como kills válidas ni alimentan las recompensas asociadas. El anti-farm compara parejas de jugadores dentro de una ventana configurable; los valores iniciales están en `anti-farm` de `config.yml`.

La EXP de nivel puede venir de kills, bloques válidos de minas y actividad, dependiendo de `progression` en `config.yml`. Las kills dan EXP progresiva según la racha y limitada por los ajustes actuales. El tiempo activo excluye AFK: se configura con umbral de movimiento, ventana e inactividad bajo `active-playtime`.

El comando de estadísticas para staff permite reiniciar todas o una estadística concreta con confirmación. Las estadísticas personales no son las estadísticas vanilla del servidor.

## Economía

- El saldo es exclusivo de FullPvP y no se sincroniza automáticamente con otra modalidad.
- Matar puede dar dinero y morir puede descontarlo según los importes configurados en `config.yml`; el saldo no baja de cero.
- `zerox.fullpvp.economy.death-loss-exempt` exime de la pérdida al morir.
- Las minas con tipo monetario pagan el valor definido para el bloque de su paleta. Eventos globales de dinero y fortuna económica pueden multiplicar ciertas ganancias.
- `/eco` es administrativo; requiere `zerox.fullpvp.admin`.
- `disable-hunger`, `disable-experience`, `disable-portals`, cooldowns de perlas/manzanas y `auto-smelt` se controlan desde `config.yml`.




