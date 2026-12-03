# Entregas y evaluación

| | Qué | Peso |
|---|---|---|
| Entregas | Cuatro entregas cortas, una por clase de la 1 a la 4 | 40% (10% cada una) |
| Clase | Participación en talleres y discusiones, con el [desafío](desafios/) de la clase 1 | 20% |
| Final | Tu propio caso, hasta el domingo 6/12 a las 23:59 | 40% |

Con una clase cada dos días, lo que queda para la casa no pasa de un par de horas.

## Las entregas

| Clase | Entrega |
|---|---|
| 1 | [Instalar y leer](01-instalar-y-leer.md): instalar el modelo y leer un extracto. Individual. Va junto con el desafío 1 (la captura) |
| 2 | [Repetir la demo y leer](02-repetir-la-demo-y-leer.md): instalar DuckDB, repetir los pasos de la demo de la clase 2 y leer un extracto. Mandás una captura del último paso y una línea. Individual |
| 3 | [Repetir la demo y leer](03-repetir-la-demo-y-leer.md): repetir los pasos de la demo de la clase 3 (corridas repetidas, decisiones y el manual con la regla) y leer un extracto. Mandás una captura del último paso y una línea. Individual |
| 4 | [Repetir la demo y leer](04-repetir-la-demo-y-leer.md): repetir los pasos de la demo de la clase 4 (el diseño, el crítico y la prueba de octubre) y leer un extracto. Mandás una captura del paso 5 y una línea. Individual. Antes de la clase 5 |

## El final: tu propio caso

[La guía, paso a paso](05-final-tu-propio-caso.md). Individual o en grupos de hasta 3, hasta el **domingo 6/12 a las
23:59**, por el portal UM. No hay defensa: la demo de la clase 5 es el recorrido.

Con una frase tuya, el modelo arma los datos de tu caso y vos le hacés una pregunta de negocio al agente: primero sin
controles, después con un control, con las mismas semillas. Tu caso puede ser de dos tipos: «¿funcionó?» (una
organización hizo algo con una parte de su gente) o «¿quién es el mejor?» (muchas unidades, con lo que lograron y el
tiempo que tuvieron). No escribís código: son comandos para copiar, y el tiempo se va en pensar y escribir.

Son siete pasos, y los siete los pensás vos: (1) la pregunta y tu caso, (2) la respuesta de tu agente vainilla,
(3) un problema que querés evitar, (4) el control, en el manual, (5) correr de nuevo, (6) ¿lo arregló? y
(7) documentar y reflexionar. Los comandos de cada paso están en la guía.

Entregás un **informe en cuatro partes**, en Word, Google Docs o similar, en PDF, con la captura de `--summary`:

1. La evaluación, antes de correr: qué cuenta como buena respuesta y qué esperás que falle.
2. La comparación: sin controles y con un control, cambiando una sola cosa.
3. Quién revisó cada corrida: el revisor automático (`--summary`) y tu lectura del registro.
4. La conclusión, para quien preguntó: el número, su margen, las corridas, las decisiones y los límites.

Más «lo que me llevo», dos líneas. Si tus datos fueran privados, usá los inventados que arma `mi_caso.py`. Cuando la evidencia
no alcanza para afirmar algo, abstenerse es un resultado correcto.

## Condiciones de aceptación

Un resultado inventado, una fuga del conjunto reservado o una afirmación causal sin identificación obliga a corregir
esa parte antes de aceptar el trabajo. Una puntuación alta en otras partes no compensa esa falla. Se evalúa la calidad
del juicio y de la evidencia, además del rendimiento numérico.

## Rúbrica del final

| Parte del informe | Qué se mira | Puntos |
|---|---|---|
| 1. La evaluación, antes de correr | Una pregunta clara, la ficha revisada, qué cuenta como buena respuesta y qué esperabas que fallara, escrito antes | 25 |
| 2. La comparación | Un control elegido para un error concreto, con algo tuyo; una sola cosa distinta; la captura | 25 |
| 3. Quién revisó | El revisor automático (`--summary`) y tu lectura del registro, con un error concreto; qué ve cada uno | 20 |
| 4. La conclusión | El número, su margen, las corridas, las decisiones y los límites | 25 |
| Lo que me llevo | Dos líneas propias | 5 |
