# Placeholders

Referencia de los placeholders del FullPvP. Los placeholders externos de esta página necesitan PlaceholderAPI y se expanden por jugador. El identificador principal es `zeroxfullpvp`; las posiciones personales de leaderboard usan `zeroxleaderboards`.

Para probar un placeholder en el juego:

```text
/papi parse me %zeroxfullpvp_kills%
```

Si el texto sale literalmente, comprueba que PlaceholderAPI esté instalado y que la expansión del FullPvP se haya registrado al iniciar. Los plugins que muestran el texto también deben resolver PlaceholderAPI para cada jugador.

## Estadísticas y perfil

| Placeholder | Devuelve |
| --- | --- |
| `%zeroxfullpvp_kills%` | Asesinatos registrados por las estadísticas del FullPvP. |
| `%zeroxfullpvp_deaths%` | Muertes registradas por el FullPvP. |
| `%zeroxfullpvp_level%` | Nivel del jugador. |
| `%zeroxfullpvp_playtime_hours%` | Horas de juego activo; excluye el tiempo AFK. |
| `%zeroxfullpvp_playtime_seconds%` | Segundos de juego activo. |
| `%zeroxfullpvp_balance%` | Saldo numérico de la economía propia del FullPvP. |
| `%zeroxfullpvp_balance_formatted%` | Saldo con el formato monetario del servidor. |
| `%zeroxfullpvp_afk_points%` | Puntos AFK en formato numérico. |
| `%zeroxfullpvp_afk_points_formatted%` | Puntos AFK con formato legible. |
| `%zeroxfullpvp_afk_zone%` | ID de la zona AFK actual o `N/A` si no está dentro de una. |
| `%zeroxfullpvp_afk_next_reward%` | Tiempo hasta el siguiente punto AFK o `N/A` si no está en una zona activa. |
| `%zeroxfullpvp_clan%` | Nombre del clan en amarillo o `&8[&c✕&8]` si no tiene clan. |
| `%zeroxfullpvp_clan_name%` | Nombre del clan o vacío si no tiene. |
| `%zeroxfullpvp_clan_tag%` | Alias compatible: devuelve el nombre del clan; los clanes ya no usan tag separado. |

## Estadísticas del clan

Estos placeholders devuelven valores del clan del jugador. Si no pertenece a uno, las cifras salen como `0` y los textos quedan vacíos o con el valor indicado por el placeholder.

| Placeholder | Devuelve |
| --- | --- |
| `%zeroxfullpvp_clan_members%` | Miembros totales. |
| `%zeroxfullpvp_clan_allies%` | Clanes aliados. |
| `%zeroxfullpvp_clan_kills%` | Asesinatos totales del clan. |
| `%zeroxfullpvp_clan_deaths%` | Muertes totales del clan. |
| `%zeroxfullpvp_clan_kdr%` | KDR total del clan. |
| `%zeroxfullpvp_clan_points%` | Puntos del clan. |
| `%zeroxfullpvp_clan_playtime%` | Tiempo de juego acumulado, legible. |
| `%zeroxfullpvp_clan_playtime_seconds%` | Tiempo acumulado en segundos. |
| `%zeroxfullpvp_clan_online%` | Miembros conectados. |
| `%zeroxfullpvp_clan_levels%` | Suma de niveles de sus miembros. |
| `%zeroxfullpvp_clan_level_average%` | Nivel medio de sus miembros. |
| `%zeroxfullpvp_clan_koths%` | KOTHs conquistados por el clan. |

## Minas y horarios de eventos

Sustituye `<id>` por el ID exacto de la mina, KOTH o DTC:

| Placeholder | Devuelve |
| --- | --- |
| `%zeroxfullpvp_mine_<id>_reset_time%` | Tiempo restante hasta el próximo reset de esa mina. |
| `%zeroxfullpvp_mine_<id>_mined_percent%` | Porcentaje minado de la mina. |
| `%zeroxfullpvp_koth_<id>_next_start_time%` | Tiempo hasta el siguiente inicio programado del KOTH. |
| `%zeroxfullpvp_dtc_<id>_next_start_time%` | Tiempo hasta el siguiente inicio programado del DTC. |

Los tiempos se muestran de forma compacta (`35s`, `8m 12s` o `2h 5m`). Si el ID no existe o no tiene una próxima ejecución programada, devuelve `N/A`.

## Tops

Formato para mostrar nombre, valor sin formato o valor legible en una posición concreta:

```text
%zeroxfullpvp_top_<tipo>_<posición>_name%
%zeroxfullpvp_top_<tipo>_<posición>_value%
%zeroxfullpvp_top_<tipo>_<posición>_formatted%
```

Las posiciones van del 1 al 10. Tipos: `kills`, `deaths`, `money`, `level`, `killstreak`, `playtime`, `clan_kills` y `clan_koths`. Por ejemplo:

```text
%zeroxfullpvp_top_kills_1_name%
%zeroxfullpvp_top_money_2_formatted%
%zeroxfullpvp_top_clan_koths_3_value%
```

Para mostrar la posición del jugador que está viendo el texto:

```text
%zeroxleaderboards_<tipo>_position%
```

Tipos disponibles: `kills`, `deaths`, `money`, `level`, `playtime`, `clan_kills` y `clan_koths`. La expansión no ofrece posición personal de killstreak. El placeholder especial `%zeroxleaderboards_kills_top3%` solo devuelve el formato configurado para quienes están entre los tres primeros de kills; para los demás devuelve vacío. Su formato se ajusta en `leaderboard-placeholders.kills` de `config.yml`.

La guía detallada, con tablas de ejemplos, está en [Placeholders de leaderboards](https://github.com/AlexCanaryYT/ZeroxFullPvP-Wiki/wiki/Placeholders-de-Leaderboards).

## Scoreboard del propio plugin

La scoreboard interna también admite tokens MiniMessage como `<player>`, `<player_name>`, `<online>`, `<kills>`, `<deaths>`, `<kdr>`, `<streak>`, `<highest_streak>`, `<level>`, `<progress>`, `<channel>`, `<clan>`, `<server>`, `<date>`, `<koth>`/`<koth_name>`, `<koth_capper>`, `<koth_progress>`, `<events_active>`, `<event_upcoming_name>` y `<event_upcoming_time>`.

También puede resolver PlaceholderAPI si está instalada. Las líneas condicionales `{if-event-active}` y `{if-event-upcoming}` se documentan en [Scoreboard y nametags](https://github.com/AlexCanaryYT/ZeroxFullPvP-Wiki/wiki/Scoreboard-y-Placeholders). No confundas los tokens `<...>` de la scoreboard interna con placeholders `%...%` que puedes poner en cualquier plugin compatible con PlaceholderAPI.
