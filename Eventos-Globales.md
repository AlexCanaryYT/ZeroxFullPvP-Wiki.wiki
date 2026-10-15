# Eventos globales de recompensa

Los eventos existentes son Kill Reward, bloques al minar, Puntos AFK y dinero. Son globales y se pueden administrar con:

```text
/event                         # estado
/event set <kill|blocks|afk|money> <duración>
/event add <tipo> <duración>   # añade tiempo restante
/event stop <tipo>
/event schedule random set 2h 10m
/event schedule random enable
/event schedule random disable
```

La programación aleatoria elige un tipo cada intervalo. De fábrica se inicializa cada 2 horas y dura 10 minutos. Si el mismo tipo vuelve a salir, suma duración en vez de duplicar su efecto; tipos distintos pueden coexistir. El próximo evento y la rotación de eventos activos pueden mostrarse en scoreboard con los placeholders internos del plugin.




