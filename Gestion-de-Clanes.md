# Estadísticas y administración de clanes

Esta página amplía la sección [Clanes](https://github.com/AlexCanaryYT/ZeroxFullPvP-Wiki/wiki/Clanes). Los comandos de administración requieren `zerox.fullpvp.admin`.

## Estadísticas del clan

Abre `/clan` y pulsa **Estadísticas del clan**, o usa:

```text
/clan stats
/clan stats <nombre-del-clan>
```

Se muestran kills, deaths, KDR, puntos/EXP, tiempo activo, miembros conectados y totales, niveles y KOTHs conquistados. Las kills y el tiempo se calculan con las estadísticas propias del FullPvP de los miembros actuales; las conquistas KOTH son un total histórico del clan. Un KOTH cancelado o capturado por alguien sin clan no suma una conquista.

## Placeholders

Requieren PlaceholderAPI. Para consultar al jugador que ejecuta el placeholder:

| Placeholder | Resultado |
| --- | --- |
| `%zeroxfullpvp_clan_name%` | Nombre del clan; vacío si no tiene clan. |
| `%zeroxfullpvp_clan_kills%` | Kills del clan. |
| `%zeroxfullpvp_clan_deaths%` | Muertes del clan. |
| `%zeroxfullpvp_clan_kdr%` | KDR total del clan. |
| `%zeroxfullpvp_clan_points%` | Puntos/EXP del clan. |
| `%zeroxfullpvp_clan_playtime%` | Tiempo activo del clan. |
| `%zeroxfullpvp_clan_playtime_seconds%` | Tiempo activo en segundos. |
| `%zeroxfullpvp_clan_koths%` | KOTHs conquistados. |
| `%zeroxfullpvp_clan_members%` | Miembros totales. |
| `%zeroxfullpvp_clan_online%` | Miembros conectados. |
| `%zeroxfullpvp_clan_allies%` | Clanes aliados. |
| `%zeroxfullpvp_clan_levels%` | Suma de niveles de sus miembros. |
| `%zeroxfullpvp_clan_level_average%` | Nivel medio de sus miembros. |

Para tops consulta [Placeholders de leaderboards](https://github.com/AlexCanaryYT/ZeroxFullPvP-Wiki/wiki/Placeholders-de-Leaderboards).

## Herramientas de staff

```text
/clan admin help
/clan admin list [página]
/clan admin info <clan>
/clan admin members <clan> [página]
/clan admin stats <clan>
/clan admin stats <clan> set <kills|deaths|points|playtime|koths> <cantidad>
/clan admin stats <clan> add <kills|deaths|points|playtime|koths> <cantidad>
/clan admin reset <clan> <kills|deaths|points|playtime|koths|all> confirm
/clan admin add <clan> <jugador|UUID>
/clan admin kick <clan> <jugador|UUID>
/clan admin role <clan> <jugador|UUID> <member|general|co_leader>
/clan admin owner <clan> <jugador|UUID>
/clan admin name <clan> <nombre>
/clan admin permission <clan> <member|general|co_leader> <invite|kick|manage_alliances> <allow|deny>
/clan admin ally <clan> <otro clan> <add|remove>
/clan admin delete <clan> confirm
```

`playtime` se expresa en segundos. `add` admite cantidades negativas para corregir una cifra, sin dejarla por debajo de cero. KDR se calcula automáticamente a partir de kills y deaths. `reset` y `delete` requieren confirmación explícita.

El liderazgo se transfiere a otro miembro; después de la transferencia, el antiguo líder pasa a Co-Líder. Antes de corregir estadísticas, consulta `/clan admin stats <clan>` para comprobar los valores actuales y revisa el resultado después del cambio.

