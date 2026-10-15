# Archivos de configuración

Los archivos se generan/actualizan en `plugins/ZeroxFullPvP/`. Cambia primero los valores con el servidor apagado o mediante comandos cuando exista un comando equivalente; haz una copia antes de editar datos importantes.

| Archivo | Contenido |
| --- | --- |
| `config.yml` | Gameplay general, combate, anti-farm, economía inicial, cooldowns, mina por defecto, spawn, scoreboard, nametags, mensajes y toggles. |
| `mines.yml` | Definiciones y paletas de minas. |
| `kits.yml` | Kits, contenido, cooldown, nivel y permisos requeridos. |
| `kit-menu.yml` | Diseño/configuración del menú de kits. |
| `abilities.yml` | Habilidades: activación, item, nombre, lore, cooldown, usos y efectos. |
| `enchants.yml` | Enchants custom, probabilidades/valores, categorías, lore y mensajes. |
| `shop.yml` | Artículos, precios, iconos y acciones de compra. Una acción puede ejecutar comandos de consola; valida cuidadosamente sus argumentos. |
| `creators.yml` | Creadores mostrados, cabeza y kit asociado. |
| `events.yml` | Estado y horarios de eventos globales. |
| `data.db` | Estadísticas, clanes, economía y otras configuraciones persistentes basadas en SQLite. No borrar ni editar manualmente. |

`/fullpvp reload` aplica las opciones recargables de `config.yml` y scoreboard. Los sistemas de enchants/abilities pueden tener comandos de reload dedicados. Mines, kits, regiones, cofres y eventos tienen datos persistentes propios; usa sus comandos para editar en vez de sustituir sus ficheros a ciegas. Si un ajuste requiere reinicio, la consola/plugin lo indicará.




