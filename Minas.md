# Minas

Una mina es una región independiente con paleta de bloques y porcentaje por material. Se delimita con `/mine wand simple|advanced`, se crea con `/mine create <id>` y la paleta se edita en su menú. Los porcentajes deben repartir el 100% entre los materiales.

El reset regenera la región en lotes para limitar el trabajo por tick; se puede solicitar con `/mine reset <id>`. El intervalo por mina se configura con los comandos de mina; la distribución y el estado se guardan en `mines.yml`. Al picar se conservan los drops vanilla salvo minas configuradas como monetarias. Solo bloques del contenido de la mina son válidos para minería/recompensa. Fortuna minera, dinero, AutoPickup y otros custom enchants aplican sus propias reglas de compatibilidad.

Placeholders externos (requieren PlaceholderAPI):

```text
%zeroxfullpvp_mine_<id>_reset_time%
%zeroxfullpvp_mine_<id>_mined_percent%
%zeroxfullpvp_koth_<id>_next_start_time%
%zeroxfullpvp_dtc_<id>_next_start_time%
```

El identificador va exactamente como se creó. Un dato sin programación o una mina desconocida puede mostrar `N/A`.




