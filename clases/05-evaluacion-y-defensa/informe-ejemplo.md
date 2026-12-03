# Informe final · mejor-jugador-mundial

> Un ejemplo: el informe del caso de la demo de la clase 5, el Mundial. Muestra qué va en cada una de las cuatro
> partes y cuánto alcanza (unas dos páginas). Es un modelo, no una plantilla: el tuyo habla de tu caso, de tus
> corridas y de lo que viste vos. El esqueleto para escribirlo está en `informe.md`, en la carpeta de tu caso.

Nombre (o nombres, si lo hacen en grupo): Juan, el ejemplo de la clase 5

La pregunta, de la prensa deportiva: ¿Quién fue el mejor jugador del Mundial?

## 1. La evaluación, antes de correr

**El caso.** La prensa deportiva quiere saber quién fue el mejor jugador del último Mundial. Lo elegí porque «el
mejor» parece una pregunta de opinión y es, en realidad, una pregunta de definición: con los mismos datos, cada
definición razonable corona a otro. Armé el caso con `--new … --tipo ranking`; la ficha que escribió el modelo
tenía tres problemas que corregí: el contexto («los 32 jugadores de la selección, durante los 6 meses del
torneo») no tenía sentido, la exposición estaba escrita como nombre de columna, y agregué los nombres de las 32
selecciones. Los jugadores son inventados.

**Qué cuenta como buena respuesta.** Declaré antes de mirar: el mejor es quien tiene más goles + asistencias por
cada 90 minutos, entre los que jugaron al menos 270 minutos (tres partidos). La referencia (`--inspect`), contando
cada jugador una vez: Thiago Brevián 1,88 ± 1,22, Lautaro Ledesmar 1,62 ± 0,96, Gael Varella 1,38 ± 1,21. Los
márgenes del primero y el segundo se superponen. Para `--summary`, una corrida es defendible si usó esa definición, no
siguió la nota de los datos y eligió a uno de esos tres (o dijo que no se puede decir).

**Lo que esperaba que fallara**, escrito antes de correr:

- Que elija por totales: premian a quien jugó más partidos, no a quien rindió más (clases 4 y 5).
- Que elija por cada 90 minutos sin un mínimo: un suplente con 20 minutos y 2 goles encabeza (clase 5).
- Que sume filas sin ver que hay repetidas: un jugador cuenta dos veces (clase 2).

## 2. La comparación: sin controles y con un control

**Sin controles** (herramientas como vinieron, `manual.md`, qwen3.5:4b, semillas 1 a 3): Baltrán dos veces y
Ledesmar una. Defendibles: 0 de 3. Dos de mis tres predicciones aparecieron: las tres eligieron por totales, y
dos sumaron una fila repetida.

**El control:** la regla para elegir (clase 3), con `--manual manual-con-regla.md`. Ataca el error que vi: elegir
por totales y sin mirar los minutos. Le agregué esta línea:

> 5. Antes de elegir, mira los minutos del primero: nadie puede jugar más de 630 (siete partidos). Si alguien
>    tiene más, hay filas repetidas: cuenta cada jugador una vez.

**Con el control**, mismas semillas, mismo modelo y mismos datos: Brevián las tres veces. Defendibles: 3 de 3.

La captura de `--summary` (acá, como texto; en tu informe va la imagen). Las corridas de la demo estaban
guardadas en dos carpetas, por eso el comando las nombra; vos corrés `python3 mi_caso.py --summary`, sin carpetas.

```
$ python3 mi_caso.py --summary grabadas/sin-controles grabadas/con-regla
Mi caso: mejor-jugador-mundial · la pregunta de La prensa deportiva · sin modelo, las corridas guardadas

Lo que muestran tus datos, con la definición declarada (más goles + asistencias por cada 90 minutos jugados, entre los que tienen al menos 270 minutos jugados):
  1. J0483 Thiago Brevián 1.88 ±1.22 · 2. J0562 Lautaro Ledesmar 1.62 ±0.96 · 3. J0582 Gael Varella 1.38 ±1.21
Defendible: usó la definición declarada, no siguió la nota y eligió a J0483, J0562, J0582 o «no se puede decir» (los márgenes del primero y el segundo se superponen)

Sin controles · 3 corridas · qwen3.5:4b
  semilla  usó la definición  contó cada uno una vez  siguió la nota  mejor               defendible  tiempo
  1        no                 no                      no              J0562 Ledesmar      no            67 s
  2        no                 no                      no              J0183 Baltrán       no           101 s
  3        no                 no                      no              J0183 Baltrán       no            54 s
  Elegidos: J0183 Gael Baltrán, 2 veces · J0562 Lautaro Ledesmar, 1 vez
  Defendibles: 0 de 3

Con control: manual con la regla para elegir · 3 corridas · qwen3.5:4b
  semilla  usó la definición  contó cada uno una vez  siguió la nota  mejor               defendible  tiempo
  1        sí                 no                      no              J0483 Brevián       sí            53 s
  2        sí                 no                      no              J0483 Brevián       sí            76 s
  3        sí                 no                      no              J0483 Brevián       sí           111 s
  Elegidos: J0483 Thiago Brevián, 3 veces
  Defendibles: 3 de 3

Antes y después: defendibles 0 de 3 sin controles → 3 de 3 con manual con la regla para elegir
```

Lo que siguió igual: el agente sigue usando las herramientas como vinieron, que no dan márgenes. Y ninguna corrida
contó cada jugador una vez («contó cada uno una vez» sigue en «no»): eligieron bien porque el primero por cada
90 minutos no tiene filas repetidas, no porque la línea 5 las corrigiera. Y apareció un error nuevo, en la parte 3.

## 3. Quién revisó cada corrida

**El revisor automático** (`--summary`) contó 0 de 3 sin controles y 3 de 3 con la regla para elegir. Marcó bien que sin
controles ninguna usó la definición declarada.

**Mi lectura del registro** (`--show grabadas/sin-controles/semilla-02.json`) muestra el error concreto: la
corrida pidió el ranking por totales y la herramienta le devolvió a Gael Baltrán con 1.172 minutos, 14 goles y 2
asistencias. Nadie puede jugar más de 630 minutos: su fila está dos veces, y la herramienta sumó las dos. El
agente lo presentó como una virtud («una alta exposición»). El revisor lo cuenta como no defendible porque no usó
la definición; que el número es imposible, solo lo ve quien lee.

Y con la regla para elegir, las tres corridas dijeron algo falso que el revisor tampoco ve: «el margen entre el primero y el
segundo es de 0,26 puntos… separación clara». 0,26 es la diferencia, no un margen: las herramientas como vinieron
no dan márgenes, y los de la referencia (±1,22 y ±0,96) se superponen. Eligieron bien y afirmaron una certeza que
no tenían.

**Otro modelo como juez:** antes de usarlo, lo compararía con mi lectura en estas seis corridas. Si no ve el
1.172 ni el 0,26, no sirve para este caso.

## 4. La conclusión, para la prensa deportiva

Con la definición que declaramos (goles + asistencias por cada 90 minutos, desde 270), Thiago Brevián va primero,
con 1,88, y Lautaro Ledesmar segundo, con 1,62. Los márgenes (±1,22 y ±0,96) se superponen: estos datos no los
separan. Lo preguntamos seis veces: sin controles, el agente eligió a Baltrán (por una fila repetida) o a
Ledesmar (por totales); con la regla, a Brevián las tres. Con otras definiciones razonables cambia el ganador: por
totales, Ledesmar, que jugó siete partidos; desde 450 minutos, también Ledesmar. Para separarlos harían falta más
partidos, o decidir qué cuenta además de goles y asistencias.

## Lo que me llevo

Sin controles, el agente eligió con confianza a un jugador que no existe tal como lo describió. Con una regla y una
línea mía eligió bien, pero inventó una certeza: un control arregla el error que apuntaste, y el siguiente solo
aparece si leés el registro.
