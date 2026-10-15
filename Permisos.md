# Acceso y permisos

## Jugadores

Los siguientes nodos de uso general vienen habilitados por defecto para todos (`default: true`):

| Permiso | Acceso |
| --- | --- |
| `zerox.fullpvp.command.spawn` | `/spawn` |
| `zerox.fullpvp.command.nv` | `/nv on|off` |
| `zerox.fullpvp.command.stats` | `/stats` |
| `zerox.fullpvp.command.balance` | `/balance` (`/bal`, `/money`) |
| `zerox.fullpvp.command.pay` | `/pay` |
| `zerox.fullpvp.command.shop` | `/shop` |
| `zerox.fullpvp.command.ah` | Casa de subastas |
| `zerox.fullpvp.command.coinflip` | Coinflip (`/cf`) |
| `zerox.fullpvp.command.bounty` | Bounties |
| `zerox.fullpvp.command.clan` | Clanes y alias `/gc` |
| `zerox.fullpvp.command.kit` | `/kit`, `/kits` y reclamación de kits |
| `zerox.fullpvp.command.creadores` | Menú y voto de creadores |
| `zerox.fullpvp.command.killeffects` | Selector de kill effects |
| `zerox.fullpvp.command.encantar` | Catálogo de encantamientos |
| `zerox.fullpvp.command.desencantar` | Menú para retirar encantamientos |
| `zerox.fullpvp.command.afkpoints` | Consultar puntos AFK |

El estado de combate restringe comandos. La lista permitida se configura en `combat.command-whitelist` de `config.yml`; incluye mensajes privados y algunos comandos sociales/estadísticos. `/spawn` se cancela si empieza el combate durante su cuenta atrás.

## VIP y permisos por rango

No existe un permiso VIP universal. Los rangos se construyen asignando con LuckPerms los nodos que interesen y heredándolos entre grupos.

| Permiso configurable | Uso |
| --- | --- |
| `zerox.fullpvp.ah.limit.<número>` | Límite de anuncios de AH. Por ejemplo `.10` da un límite de 10; si alguien tiene varios, se usa el mayor valor válido. El prefijo y el tope de seguridad se pueden cambiar en `auction-house` de `config.yml`. |
| Permiso definido en cada kit | Desbloquea ese kit. Se establece desde `/kit settings` o `/kit setpermission`; no hay que editar un permiso global de VIP. |
| `zerox.fullpvp.killeffect.<id>` | Desbloquea la animación concreta. Ejemplos: `zerox.fullpvp.killeffect.rocket`, `.mace`, `.black-hole`, `.fishing`. Los IDs disponibles se describen en la sección Kill effects. |
| `zerox.fullpvp.economy.death-loss-exempt` | Evita perder dinero FullPvP al morir. |

Los nodos de killeffect no concedidos explícitamente son falsos por defecto. Vanilla está disponible sin permiso; ser OP también desbloquea las animaciones a efectos de comprobación.

## Staff

`zerox.fullpvp.admin` es el permiso administrativo general y es OP por defecto. Permite gestionar regiones, minas, KOTH, DTC, zonas AFK, eventos, habilidades, encantamientos, cofres, playareas, launchpads, kits, economía y las funciones administrativas de clanes, bounties, creadores y AH.

Consola y jugador no siempre son equivalentes: varios asistentes de selección, wands, GUIs y menús requieren estar dentro del juego. Consulta la ayuda de cada comando antes de operar. `/fullpvp reload` recarga las opciones compatibles; algunos sistemas cuentan con un `reload` propio.

## Guía de permisos para rangos

Ejemplo conceptual para LuckPerms (los nombres `default`, `vip`, `staff` son grupos de tu red, no grupos que cree el plugin):

1. Deja los comandos de jugador habilitados para todos con sus valores por defecto.
2. Al grupo VIP, añade solo permisos concretos: límite AH (`zerox.fullpvp.ah.limit.10`), los kits protegidos deseados y los `killeffect.<id>` que hayas elegido.
3. Al grupo de staff, concede `zerox.fullpvp.admin`; revisa aparte si quieres que mantengan restricciones como la pérdida de dinero al morir.
4. Usa herencia de grupos para que VIP conserve permisos básicos. No otorgues `zerox.fullpvp.admin` a grupos públicos.

Ejemplos de nodos individuales:

```text
zerox.fullpvp.ah.limit.10
zerox.fullpvp.killeffect.rocket
zerox.fullpvp.killeffect.fishing
zerox.fullpvp.economy.death-loss-exempt
zerox.fullpvp.command.spawn.bypass
zerox.fullpvp.admin
```

El bypass de cooldown de spawn solo elimina el cooldown, no concede administración. Los permisos de kits se eligen al crear/editar cada kit; define el mismo nodo en LuckPerms para el rango que deba reclamarlo.




