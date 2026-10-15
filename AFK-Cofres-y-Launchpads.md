# AFK, cofres y launchpads

## Zonas AFK y Puntos AFK

Staff delimita una zona con `/afkzone wand simple|advanced`, luego la crea y configura. Dentro se gana Puntos AFK según el sistema; las zonas pueden excluir jugadores y detener recompensas. Dentro de la zona no se pueden tirar/recoger objetos según las protecciones actuales. Se puede configurar un margen exterior que bloquea soltar objetos, pero permite recogerlos. Los puntos se consultan con `/afkpoints`; el saldo se llama **Puntos AFK**.

## Cofres

Staff crea perfiles de loot, configura mínimo/máximo de objetos y asigna cofres mediante `/chest`. Un cofre es compartido: el primer jugador que recoge un objeto lo elimina para todos. El cooldown de reset pertenece al cofre y comienza con su apertura; si todavía queda loot, se puede seguir abriendo. Cuando queda vacío, el plugin cancela la apertura y avisa con un title/sonido. El reset devuelve el loot completo original; editar el loot reinicia el perfil. `/chest near` ayuda a identificar el cofre cercano.

## Launchpads

Staff puede crear launchpads sobre placas de presión, fijar vector y potencia, clonar/moverlos y activar protección de caída. `/launchpad aim <id> on|off` permite que la dirección de impulso use la mirada del jugador en vez del vector fijo del launchpad.




