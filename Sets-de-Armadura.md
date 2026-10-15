# Sets de armadura: Velocidad y Fuerza

Los custom enchants **Velocidad** (`speed`) y **Fuerza** (`strength`) se activan como efecto de conjunto. Para obtener uno, las cuatro piezas —casco, pechera, pantalones y botas— deben tener el mismo encantamiento al mismo nivel. Si falta una pieza, no está encantada o tiene otro nivel, ese efecto no se activa.

Cada encantamiento funciona por separado: puedes completar solo Velocidad, solo Fuerza o ambos sets. Los efectos son pociones vanilla y también funcionan en regiones seguras. No se aplican a armas ni sustituyen elytras.

El nivel define el efecto vanilla correspondiente (por ejemplo, Velocidad III). Los valores permitidos se establecen en `enchants.yml`; la configuración inicial permite hasta nivel X para ambos. Las cuatro piezas tienen que coincidir exactamente.

## Aplicación y configuración

Usa `/encantar` para ver los libros. Arrastra el libro a la pieza compatible en tu inventario. También el staff puede usar los comandos administrativos de custom enchant:

```text
/customenchant apply speed 3
/customenchant apply strength 2
/customenchant remove speed
/customenchant givebook <jugador> speed 3
/customenchant givebook <jugador> strength 2
/customenchant enable speed
/customenchant disable speed
/customenchant reload
```

Reemplaza los niveles de ejemplo por los que permita la configuración. Los ajustes se editan en `enchants.yml`; `/customenchant reload` o `/fullpvp reload` vuelve a cargarlos.

## Efectos y retirada

Al quitar una pieza, cambiar un nivel, morir o desactivar el encantamiento, el efecto se retira rápidamente. No hace falta usar leche ni reiniciar el servidor. Si también tienes una poción, el juego conserva las reglas vanilla de duración y potencia: una poción más fuerte no se reemplaza por un efecto inferior del set.

## Comprobación rápida

1. Una sola pieza encantada no concede el efecto.
2. Las cuatro piezas con el mismo enchant y nivel sí lo conceden.
3. Cambiar o quitar una pieza desactiva el efecto.
4. Velocidad y Fuerza se pueden completar de forma independiente.
5. Prueba con pociones, en una región segura y tras reaparecer para comprobar que no queda un efecto permanente.

