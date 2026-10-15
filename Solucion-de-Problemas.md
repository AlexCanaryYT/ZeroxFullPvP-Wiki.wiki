# Dudas y diagnóstico rápido

- **Placeholder literal:** comprueba que PlaceholderAPI está instalado, que la expansión del FullPvP se registró y prueba con `/papi parse me %placeholder%`.
- **Menú no aparece o comando denegado:** revisa el nodo `zerox.fullpvp.command.*`, conflictos/aliases de otros plugins y la consola al arrancar.
- **Kit no reclamable:** revisa nivel requerido, permiso del kit, cooldown e inventario lleno.
- **No puedes minar:** usa el debug del comando de minas para identificar protección de región, Build Mode, bloque fuera de paleta o cancelación de otro plugin.
- **No aparece un efecto:** revisa permiso/unlock, enabled del enchant/ability, región PvP, compatibilidad del item y cooldown.
- **Evento no empieza:** revisa `/event`, `/koth list` o `/dtc list`, programación guardada, hora/zona del servidor y si hay otro evento que impida el inicio.
- **Mensajes o formato:** los mensajes visibles están en `config.yml` o en la configuración específica del módulo; texto MiniMessage acepta colores MiniMessage y `&` solo donde lo indique el parser del archivo correspondiente.

Antes de actualizar el JAR, conserva una copia íntegra de `plugins/ZeroxFullPvP/`. No compartas `data.db`, saldos ni UUIDs públicamente. Para errores, aporta el fragmento de log desde la primera excepción y el comando/acción que lo produjo.




