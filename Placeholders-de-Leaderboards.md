# Placeholders de tops y posiciones

Estos placeholders requieren PlaceholderAPI y usan estadísticas internas del FullPvP. Las posiciones de top van del 1 al 10. Si un puesto no existe, el valor de top devuelve `N/A`.

## Líneas para mostrar un top

Formato:

```text
%zeroxfullpvp_top_<tipo>_<posición>_name%
%zeroxfullpvp_top_<tipo>_<posición>_value%
%zeroxfullpvp_top_<tipo>_<posición>_formatted%
```

Tipos disponibles: `kills`, `deaths`, `money`, `level`, `killstreak`, `playtime`, `clan_kills` y `clan_koths`.

Ejemplos para el top 1:

| Dato | Nombre | Valor |
| --- | --- | --- |
| Kills | `%zeroxfullpvp_top_kills_1_name%` | `%zeroxfullpvp_top_kills_1_value%` |
| Muertes | `%zeroxfullpvp_top_deaths_1_name%` | `%zeroxfullpvp_top_deaths_1_value%` |
| Dinero | `%zeroxfullpvp_top_money_1_name%` | `%zeroxfullpvp_top_money_1_formatted%` |
| Nivel | `%zeroxfullpvp_top_level_1_name%` | `%zeroxfullpvp_top_level_1_value%` |
| Tiempo activo | `%zeroxfullpvp_top_playtime_1_name%` | `%zeroxfullpvp_top_playtime_1_formatted%` |
| Kills de clanes | `%zeroxfullpvp_top_clan_kills_1_name%` | `%zeroxfullpvp_top_clan_kills_1_value%` |
| KOTHs de clanes | `%zeroxfullpvp_top_clan_koths_1_name%` | `%zeroxfullpvp_top_clan_koths_1_value%` |

El valor de tiempo formateado se muestra como horas y minutos; el valor sin formato son segundos. Usa `_formatted` para cifras de dinero con separadores legibles.

## Tu propia posición

En un plugin o formato que resuelva PlaceholderAPI para cada jugador:

| Posición propia | Placeholder |
| --- | --- |
| Kills | `%zeroxleaderboards_kills_position%` |
| Muertes | `%zeroxleaderboards_deaths_position%` |
| Dinero | `%zeroxleaderboards_money_position%` |
| Nivel | `%zeroxleaderboards_level_position%` |
| Racha | `%zeroxleaderboards_killstreak_position%` |
| Tiempo activo | `%zeroxleaderboards_playtime_position%` |
| Kills del clan | `%zeroxleaderboards_clan_kills_position%` |
| KOTHs del clan | `%zeroxleaderboards_clan_koths_position%` |

Para un top de kills no basta con usar el placeholder global: `%zeroxleaderboards_kills_top3%` es un placeholder condicional. Solo devuelve el texto configurado si el jugador que lo consulta está en el top 3; el formato de cada puesto se ajusta en `leaderboard-placeholders.kills` de `config.yml` y admite `<position>`.

## Comprobarlos

Prueba un placeholder concreto con:

```text
/papi parse me %zeroxfullpvp_top_playtime_1_name%
```

Si aparece literalmente, confirma que PlaceholderAPI está instalado y que la expansión `zeroxfullpvp` se registró al arrancar el servidor. El tiempo activo excluye AFK; no es el contador vanilla de horas jugadas.

