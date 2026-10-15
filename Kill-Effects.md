# Efectos de asesinato

Los efectos son animaciones cosméticas que aparecen al eliminar a otro jugador. Se eligen desde `/killeffects`; el menú indica cuáles tienes disponibles y cuáles requieren desbloqueo. **Vanilla** está disponible para todos. Ser OP también permite probar los efectos bloqueados.

| Nombre del menú | ID | Permiso para desbloquear |
| --- | --- | --- |
| Vanilla | `vanilla` | No requiere permiso |
| Rocket | `rocket` | `zerox.fullpvp.killeffect.rocket` |
| Ataque del Mazo | `mace` | `zerox.fullpvp.killeffect.mace` |
| Abducción | `abduction` | `zerox.fullpvp.killeffect.abduction` |
| Martillo de hielo | `ice-shatter` | `zerox.fullpvp.killeffect.ice-shatter` |
| Juicio del trueno | `thunder` | `zerox.fullpvp.killeffect.thunder` |
| Agujero negro | `black-hole` | `zerox.fullpvp.killeffect.black-hole` |
| Home Run | `home-run` | `zerox.fullpvp.killeffect.home-run` |
| Ascensión | `ascension` | `zerox.fullpvp.killeffect.ascension` |
| Desintegración | `disintegration` | `zerox.fullpvp.killeffect.disintegration` |
| Portal | `portal` | `zerox.fullpvp.killeffect.portal` |
| Corte Dimensional | `dimensional-slash` | `zerox.fullpvp.killeffect.dimensional-slash` |
| A Pescar | `fishing` | `zerox.fullpvp.killeffect.fishing` |
| TNT de Bolsillo | `pocket-tnt` | `zerox.fullpvp.killeffect.pocket-tnt` |
| Yunque Express | `anvil-express` | `zerox.fullpvp.killeffect.anvil-express` |

Un staff puede desbloquear un efecto de forma permanente:

```text
/killeffects give <jugador|UUID> <id>
```

Usa el ID de la tabla. Después, el jugador puede seleccionarlo en `/killeffects`. El desbloqueo y la selección se guardan al desconectarse.

## Qué hace cada efecto

- **Vanilla:** animación clásica de muerte.
- **Rocket:** el cuerpo asciende y termina con un estallido visual de fuegos artificiales.
- **Ataque del Mazo:** una figura con la skin del asesino golpea al rival con una maza y lo impulsa hacia arriba.
- **Abducción:** un haz y anillos de energía elevan al cuerpo antes de hacerlo desaparecer.
- **Martillo de hielo:** una carcasa helada rodea al cuerpo y se rompe visualmente.
- **Juicio del trueno:** un rayo visual acompaña la animación; no incendia ni añade daño.
- **Agujero negro:** un vórtice atrae el cuerpo y lo hace desaparecer.
- **Home Run:** una figura con la skin del asesino golpea al rival y lo lanza por el aire.
- **Ascensión:** el cuerpo se eleva entre partículas claras y doradas.
- **Desintegración:** el cuerpo se desvanece en ceniza y humo.
- **Portal:** un aro visual se cierra mientras el cuerpo desciende y desaparece.
- **Corte Dimensional:** cortes luminosos breves terminan en un destello.
- **A Pescar:** una línea visual atrae el cuerpo hacia el asesino antes de desaparecer.
- **TNT de Bolsillo:** una TNT puramente visual acaba en humo.
- **Yunque Express:** un yunque visual cae, impacta y desaparece.

Las animaciones no deben cambiar el terreno ni causar daño adicional, fuego o drops. Si una escena falla o se interrumpe por desconexión, cambio de mundo o cierre del plugin, sus elementos visuales deben limpiarse.

