# KOTH y DTC

### KOTH

KOTH es una captura tradicional: captura una sola persona; si sale o deja de cumplir la condición, la captura se reinicia. La duración solo corre mientras está capturando. El premio se edita en una GUI.

```text
/koth wand simple|advanced
/koth create <id> <duración>
/koth reward <id>
/koth start <id>
/koth stop <id>
/koth schedule <id> <monday|...|sunday> <HH:mm>
/koth schedule <id> off
/koth setduration <id> <duración>
/koth setdisplayname <id> <nombre visible>
/koth show <id>
/koth list
```

Una ejecución semanal usa el día y hora locales del servidor. Si hay otro KOTH activo, el inicio programado se retrasa una hora para evitar solaparlo con un inicio improvisado. La captura anuncia jugador y clan ganador.

### DTC (Destroy the Core)

El staff inicia un DTC manualmente o mediante horario semanal. Cada evento parte de cero; los participantes suman roturas y gana quien haya contribuido más. Si hay empate, gana quien rompió el núcleo más recientemente. La recompensa se puede configurar para TOP 1, 2 y 3. El bloque central solo representa el núcleo; no se convierte en un bloque minable normal ni deja drops vanilla.

```text
/dtc create <id> <roturas>
/dtc setcore <id>
/dtc setbreaks <id> <cantidad>
/dtc setblock <id> <material>
/dtc reward <id> [1|2|3]
/dtc schedule <id> <monday|...|sunday> <HH:mm>
/dtc schedule <id> off
/dtc start <id>
/dtc stop [id]
/dtc list
/dtc delete <id>
```

Usa `/koth` o `/dtc` sin parámetros para ver la ayuda disponible y TAB para los IDs.




