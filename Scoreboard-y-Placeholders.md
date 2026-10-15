# Scoreboard, nametags y PlaceholderAPI

Las dos scoreboards (normal y durante KOTH) se configuran en `scoreboard` de `config.yml`. Las líneas con `{if-event-active}` y `{if-event-upcoming}` se omiten por completo cuando su condición no se cumple. `%zerox_events_active%` rota entre varios eventos activos para ahorrar espacio.

Los nametags se editan con `nametags.prefix`, `suffix`, `belowname` y opciones de visualización: altura, rango, billboard, sombra, transparencia y see-through. La línea admite `<health>`, `<level>`, `<kills>`, `<deaths>`, `<clan>`, `<player>` y placeholders de PlaceholderAPI. `%luckperms_prefix%` requiere LuckPerms; si el plugin no está instalado, usa otro texto o deja el valor vacío.

Placeholders del FullPvP usan principalmente `%zeroxfullpvp_...%`; las posiciones personales de leaderboards usan `%zeroxleaderboards_...%`. Consulta el [apartado general de placeholders](https://github.com/AlexCanaryYT/ZeroxFullPvP-Wiki/wiki/Placeholders) para la referencia completa y esta página para la configuración de scoreboard y nametags. Ejemplos de top:

| Dato | Clan/nombre | Valor |
| --- | --- | --- |
| Top 1 de kills de clanes | `%zeroxfullpvp_top_clan_kills_1_name%` | `%zeroxfullpvp_top_clan_kills_1_value%` |
| Top 1 KOTH de clanes | `%zeroxfullpvp_top_clan_koths_1_name%` | `%zeroxfullpvp_top_clan_koths_1_value%` |
| Top 1 tiempo activo | `%zeroxfullpvp_top_playtime_1_name%` | `%zeroxfullpvp_top_playtime_1_formatted%` |

Cambiar el `1` permite consultar hasta el puesto 10. Ejecuta `/papi parse me <placeholder>` para probar. La lista completa está en [Placeholders de leaderboards](https://github.com/AlexCanaryYT/ZeroxFullPvP-Wiki/wiki/Placeholders-de-Leaderboards); los nombres de minas y sus placeholders se detallan en la sección Minas.




