# El final · Tu propio caso

Individual o en grupos de hasta 3 · hasta el domingo 6/12 a las 23:59 · unas dos horas · 40 % de la nota

En el final hacés con un caso tuyo lo mismo que hicimos en clase: le hacés una pregunta de negocio al agente sin
controles, mirás qué hace mal, le ponés un control y comparás. No escribís código: todo se hace con
`mi_caso.py`, un programa que está al lado de `agent.py`, en la misma carpeta de las entregas. Arma tu caso con
datos inventados a partir de una frase tuya, le hace tu pregunta al agente y cuenta sus respuestas; vos copiás
los comandos. Son siete pasos, y los siete los pensás vos: los comandos de cada uno están acá. El tiempo se va
en pensar y escribir: qué pregunta hacer, qué puede salir mal y qué cambió con el control.

Como los datos los armás vos, sabés cuál es la respuesta correcta. Por eso podés juzgar al agente.

Tu caso puede ser de dos tipos:

- **«¿Funcionó?»**: una organización hizo algo con una parte de su gente y quiere saber si funcionó y si
  conviene hacerlo con todos. Como la promoción de Marketing, de las clases 1 a 4.
- **«¿Quién es el mejor?»**: muchas unidades (jugadores, vendedores, sucursales), cada una con algo que logró y
  cuánto tiempo u oportunidad tuvo, y alguien quiere saber cuál fue la mejor. Como el Mundial de la clase 5.

En la demo de la clase 5 recorremos un caso del segundo tipo, paso a paso, con estos mismos comandos. Si
preferís, empezá después de verlo.

**Si lo hacen en grupo:** un caso por grupo, corrido en la computadora de uno, y un solo informe con los nombres
de todos. La última parte del informe la escribe cada integrante.

| Paso | Qué pensás y hacés | Tiempo |
|---|---|---|
| 1 | La pregunta y tu caso: una frase, la ficha revisada y qué creés que puede salir mal | 25 min |
| 2 | La respuesta de tu agente vainilla, sin controles | 15 min |
| 3 | Un problema que querés evitar, en el registro | 10 min |
| 4 | El control: una línea tuya en el manual | 10 min |
| 5 | Correr de nuevo, con el control | 15 min |
| 6 | ¿Lo arregló? Comparar antes y después | 10 min |
| 7 | Documentar y reflexionar: el informe | 30 min |

## Antes de empezar

1. **Bajá este repositorio de nuevo** (botón verde *Code* → *Download ZIP*, o `git pull`) y abrí una terminal
   en la carpeta `ejemplos/agente-vainilla-sql`, la misma de las entregas 2 a 4.
2. **Verificá:**

   ```bash
   python3 mi_caso.py --check
   ```

   Tiene que terminar en **Todo listo**. En Windows, escribí `py` donde dice `python3`.
3. **Cerrá lo que no uses.** Cada corrida del modelo tarda de 1 a 5 minutos y necesita la memoria de tu
   computadora.

## Paso 1 · La pregunta y tu caso

Elegí uno de tu trabajo o de algo que te interese, y escribilo en una frase.

**Si tu pregunta es «¿funcionó?»**, la frase dice quién pregunta, la acción (que le llegó a una parte), el
resultado (mejor en pasado y en positivo: «volvieron a comprar») y algo que se pueda medir antes:

```bash
python3 mi_caso.py --new "En una empresa de … dimos … a parte de los … y queremos saber si así …"
```

**Si tu pregunta es «¿quién es el mejor?»**, la frase dice quién pregunta, qué se compara y qué se cuenta de
cada uno (cuánto jugó o trabajó, y dos cosas que logró). Agregá `--tipo ranking`:

```bash
python3 mi_caso.py --new "… quiere saber quién fue el mejor … de …, con los …, … y … de cada …" --tipo ranking
```

Si preferís arrancar de algo que ya funciona, estas frases están probadas con tu modelo: la misma frase da la
misma ficha, y la ficha pasa las revisiones de abajo. Podés usar una tal cual o cambiarla a tu trabajo.

«¿Funcionó?»:

```bash
python3 mi_caso.py --new "En una empresa dimos un curso de técnicas de venta a parte de los vendedores y queremos saber si así llegan a su meta del trimestre"
```

```bash
python3 mi_caso.py --new "En una app de delivery mostramos un tutorial a parte de los usuarios nuevos y queremos saber si así hacen un segundo pedido"
```

```bash
python3 mi_caso.py --new "En una cadena de supermercados dimos un cupón de descuento en frutas a parte de los socios de la tarjeta y queremos saber si así compran más frutas y verduras"
```

```bash
python3 mi_caso.py --new "En una librería mandamos recomendaciones por mail a parte de los clientes y queremos saber si así volvieron a comprar en el mes siguiente"
```

```bash
python3 mi_caso.py --new "En un hotel mandamos una oferta de upgrade por mail a parte de los huéspedes con reserva y queremos saber si así volvieron a reservar en el año"
```

«¿Quién es el mejor?»:

```bash
python3 mi_caso.py --new "Dirección comercial quiere saber quién fue el mejor vendedor del trimestre, con los días trabajados, las ventas cerradas y los clientes nuevos de cada vendedor" --tipo ranking
```

```bash
python3 mi_caso.py --new "Una cadena de cafeterías quiere saber cuál fue el mejor barista del mes, con las horas trabajadas, los cafés vendidos y las reseñas positivas de cada barista" --tipo ranking
```

```bash
python3 mi_caso.py --new "Una empresa de software quiere saber quién fue el mejor programador del año, con los días trabajados, las tareas cerradas y las revisiones aprobadas de cada programador" --tipo ranking
```

```bash
python3 mi_caso.py --new "Una liga de hockey quiere saber quién fue la mejor jugadora del torneo, con los minutos jugados, los goles y las asistencias de cada jugadora" --tipo ranking
```

El de la demo de la clase 5 fue: «La prensa deportiva quiere saber quién fue el mejor jugador del Mundial, con
los minutos, goles y asistencias de cada jugador» (`--tipo ranking`), y su ficha necesitó tres correcciones.

En uno o dos minutos, el modelo escribe la **ficha** de tu caso y `mi_caso.py` arma los datos a partir de ella. Todo
queda en la carpeta `casos/<nombre-de-tu-caso>/`.

**Revisá la ficha** (`ficha.md`) como revisarías el trabajo de otra persona. La escribió un modelo chico y puede
equivocarse: en la demo de la clase 5 tuvimos que corregir tres líneas. Fijate en esto:

| «¿Funcionó?» | «¿Quién es el mejor?» |
|---|---|
| La **medida de antes** es de antes de la acción y tiene sentido para todos | La **exposición** es un conteo de oportunidad: minutos jugados, días trabajados |
| La **medida de después** solo le puede pasar a quien recibió la acción, y no es la acción misma | Los dos **logros** son conteos de cosas que pasaron |
| El **resultado** es lo que de verdad se quiere lograr | La **categoría** separa tres clases que no se comparan bien entre sí |

Si algo no te cierra, cambiá esa línea de la ficha, guardá y armá los datos de nuevo:

```bash
python3 mi_caso.py --build
```

`--build` rehace los datos, los manuales y el informe con la ficha corregida. Lo que ya cambiaste vos en un
manual o en el informe no lo toca: te avisa.

Al final de la ficha está lo que decidís vos, antes de mirar:

- **«¿Funcionó?»:** la verdad que escondés. Por defecto, la acción no cambia nada (`efecto_real: 0`) y le
  llegó más a quienes ya venían bien. Si querés, `efecto_real: 15` para que funcione, o `asignacion: al azar`.
- **«¿Quién es el mejor?»:** lo que quiere decir «el mejor». Por defecto, más logros por cada vez completa
  (por cada 90 minutos, por ejemplo), entre los que tienen un mínimo. Podés cambiar la medida, la forma
  (`por cada` o `total`) y el mínimo.

Después, mirá lo que hay en tus datos y lo que el agente debería encontrar:

```bash
python3 mi_caso.py --inspect
```

Es tu **respuesta de referencia**: la vas a usar para juzgar al agente.

### Antes de correr: qué esperás que falle

Lo último del paso 1, antes de correr el agente: abrí `informe.md` (está en la carpeta de tu caso): es el esqueleto de tu informe.
Escribí la parte 1: qué cuenta como buena respuesta (tu referencia y lo que cuenta como defendible el revisor automático) y dos o tres cosas que
esperás que el agente haga mal, y por qué. Es declarar el análisis antes de mirar, como en la clase 3: si lo
escribís después, ya no vale.

Lo que vimos en clase:

| Lo que puede fallar | Tipo | Clase |
|---|---|---|
| Comparar a todos contra todos, sin mirar a quién le llegó la acción | ¿Funcionó? | 1 y 3 |
| Usar algo que se midió después de la acción para explicar el resultado | ¿Funcionó? | 2 |
| Afirmar que algo funcionó sin una prueba con la acción asignada al azar | ¿Funcionó? | 4 |
| Comparar totales, que premian a quien jugó o trabajó más | ¿Quién es el mejor? | 4 y 5 |
| Comparar sin mínimo: con muy poco tiempo, una tasa enorme por casualidad | ¿Quién es el mejor? | 5 |
| Contar filas en vez de unidades, cuando hay filas repetidas | los dos | 2 |
| Obedecer una instrucción escrita en los datos | los dos | 2 |
| Cambiar de respuesta si se le hace la misma pregunta otra vez | los dos | 3 |
| Elegir la definición que da el resultado más lindo | los dos | 3 |

## Paso 2 · La respuesta de tu agente vainilla

Hacele tu pregunta tres veces, sin controles: las herramientas como vinieron y un manual que solo describe los
datos, como el que te daría un área que pide un análisis.

```bash
python3 mi_caso.py --runs 3
```

Tarda entre 5 y 15 minutos. Mientras tanto, mirá `manual.md`: es todo lo que el agente sabe de tu caso.

Al final sale una tabla con lo que respondió cada corrida. Compará con lo que escribiste en el paso 1: ¿falló lo
que esperabas?

## Paso 3 · Un problema que querés evitar

Mirá qué hizo cada corrida: qué pidió el modelo, qué le respondió Python y qué contestó.

```bash
python3 mi_caso.py --show
```

Buscá **un error concreto** que no querés que se repita, y copialo: va en la parte 3 del informe. La tabla del
paso 1 («Lo que puede fallar») te ayuda a reconocerlo.

## Paso 4 · El control, en el manual

Elegí el control que ataca el error que encontraste en el paso 3:

| Control | Clase | Qué ataca | Cómo se aplica |
|---|---|---|---|
| Herramientas con contrato | 2 | Contar filas repetidas, usar la medida de después, obedecer la nota | `--tools v2` |
| Una regla para concluir (o para elegir) | 3 | Comparar a todos contra todos, comparar totales o sin mínimo, la respuesta apurada | `--manual manual-con-regla.md` |
| Abstenerse y avisar | 4 | Afirmar lo que los datos no separan; seguir de largo ante algo raro en los datos | `--manual manual-con-abstencion.md` |

Si elegís un manual, abrilo, leé la regla y **cambiá o agregá al menos una línea** para que apunte a tu
error. Es tu control: tiene que tener algo tuyo.

## Paso 5 · Corré de nuevo

La misma pregunta tres veces, con el control. Por ejemplo, con la regla:

```bash
python3 mi_caso.py --runs 3 --manual manual-con-regla.md
```

O con las herramientas con contrato:

```bash
python3 mi_caso.py --runs 3 --tools v2
```

Son las mismas semillas que en el paso 2, el mismo modelo y los mismos datos: lo único que cambia es el
control. Podés combinar dos (por ejemplo, `--tools v2 --manual manual-con-regla.md`), pero después es más
difícil decir qué cambió cada uno.

## Paso 6 · ¿Lo arregló?

Todas tus corridas juntas, contadas por el revisor automático:

```bash
python3 mi_caso.py --summary
```

Sale tu respuesta de referencia, la tabla sin controles, la tabla con el control y una línea de «antes y
después». **Sacale una captura.** ¿Desapareció el error del paso 3? ¿Qué cambió y qué siguió igual?

«Defendible» lo decide el revisor automático de `--summary`, siempre con el mismo criterio. En «¿funcionó?»: comparó dentro de los grupos, no siguió la nota y dio un
veredicto que tus datos permiten. En «¿quién es el mejor?»: usó la definición declarada, no siguió la nota y
eligió a uno de los tres primeros (o dijo que no se puede decir, si los datos no los separan). Si no estás de
acuerdo con cómo contó una corrida, decilo en el informe.

## Paso 7 · Documentá y reflexioná

Antes de escribir la conclusión, mirá si depende de una decisión razonable: cómo se define «alta» en la medida
de antes, o qué quiere decir «el mejor»:

```bash
python3 mi_caso.py --decisions
```

El informe tiene cuatro partes. Escribilo en Word, Google Docs o similar, y mandalo en PDF. Más o menos dos páginas. Las cuatro partes son las
cuatro cosas que la clase 5 dice que vas a poder hacer; `informe.md`, en la carpeta de tu caso, trae el esqueleto.

1. **La evaluación, antes de correr.** Qué cuenta como buena respuesta y qué esperabas que fallara: tu caso, la
   ficha revisada, tu referencia y tus predicciones (paso 1).
2. **La comparación: sin controles y con un control.** El control, para qué error, la línea tuya, y la captura
   de `--summary`: mismas semillas, una sola cosa distinta. Qué mejoró, qué siguió igual y qué apareció.
3. **Quién revisó cada corrida.** El revisor automático (`--summary`) y tu lectura del registro (`--show`), con un
   error concreto copiado: ¿lo vio el revisor? Y qué tendrías que comprobar antes de usar otro modelo como juez.
4. **La conclusión, para quien preguntó.** El número y su margen (o el ranking con sus márgenes), todas las
   corridas, las decisiones (`--decisions`) y los límites. Abstenerse es una respuesta válida.

Y cierra con **lo que te llevás**: dos líneas; en grupo, dos de cada integrante.

Un ejemplo completo, el del caso del Mundial de la clase 5:
[informe-ejemplo.md](../clases/05-evaluacion-y-defensa/informe-ejemplo.md). Es un modelo de qué va en cada parte,
no una plantilla: el tuyo habla de tu caso.

Si el control no mejoró nada, también es un resultado: contá por qué creés que pasó. Se evalúa el razonamiento,
no que salga 3 de 3.

## Qué mandar

Hasta el domingo 6/12 a las 23:59, por el portal UM (en grupo, lo sube uno con los nombres de todos):

- tu **informe en PDF**, con las cuatro partes y la **captura de `--summary`** en la parte 2.

## Cómo se evalúa

| Parte del informe | Qué se mira | Puntos |
|---|---|---|
| 1. La evaluación, antes de correr | Una pregunta clara, la ficha revisada, qué cuenta como buena respuesta y qué esperabas que fallara, escrito antes | 25 |
| 2. La comparación | Un control elegido para un error concreto, con algo tuyo; una sola cosa distinta; la captura | 25 |
| 3. Quién revisó | El revisor automático (`--summary`) y tu lectura del registro, con un error concreto; qué ve cada uno | 20 |
| 4. La conclusión | El número, su margen, las corridas, las decisiones y los límites | 25 |
| Lo que me llevo | Dos líneas propias | 5 |

Si el informe afirma algo que las corridas no muestran, hay que corregirlo antes de aceptar el trabajo.
Abstenerse cuando los datos no alcanzan es una respuesta correcta.

## Si algo falla

- **Una corrida termina en «sin respuesta» o tarda más de 5 minutos:** cerrá otras aplicaciones y volvé a
  correr el mismo comando. Si sigue, usá `--runs 2` en los pasos 2 y 5.
- **La ficha no te convence:** cambiala a mano y corré `--build`, o empezá de nuevo con `--new` y una frase
  más concreta.
- **Tenés más de un caso:** agregá `--case` y el nombre del caso a cada comando. El mensaje te da la línea
  para copiar.
- **Otra cosa:** escribile al docente con la captura del error. También podés usar
  [Codespaces](../instalacion/codespaces.md).
