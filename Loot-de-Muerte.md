# Protección del loot al morir

Cuando una muerte ocurre en una zona donde se pierde el inventario y hay un asesino válido, el loot queda reservado para quien hizo la kill durante el tiempo configurado. La etiqueta flotante identifica al propietario (`✓ Tu loot`) y muestra cuánto queda; para los demás indica que está protegido.

Durante la reserva, otros jugadores, mobs y tolvas no pueden recoger ni fusionar esos objetos. Cuando termina el plazo, el loot vuelve a estar disponible para todos. Si la muerte conserva el inventario o no tiene asesino válido, no se crea una reserva.

## Ajustes

En `config.yml`, el staff puede cambiar la duración y el aspecto de los drops:

```yaml
combat:
  death-loot:
    protection-seconds: 5
    compact-drops:
      enabled: true
      horizontal-multiplier: 0.22
      vertical-velocity: 0.10
```

- `protection-seconds`: segundos de reserva; `0` desactiva la protección.
- `compact-drops.enabled`: reduce cuánto se dispersan los drops de muerte.
- `horizontal-multiplier`: controla el impulso horizontal restante, entre `0` y `1`.
- `vertical-velocity`: ajusta el impulso vertical, entre `0` y `0.4`.

Los ajustes nuevos se aplican con `/fullpvp reload`. La reserva empieza con las nuevas muertes; no cambia los objetos que ya estén en el suelo.

## Casos que conviene probar

1. El asesino puede recoger el loot mientras dura la protección; un tercero no.
2. Cuando el contador termina, un tercero ya puede recogerlo.
3. Tolvas no deben robar los objetos durante la reserva.
4. Una muerte con inventario conservado y un objeto soltado manualmente no deben quedar protegidos.
5. Desconectar o descargar el chunk no debe dejar una protección permanente.

