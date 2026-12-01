# Agente Vainilla SQL

El agente de las clases 2 a 4: el mismo ciclo de la clase 1 y el mismo modelo local, pero ahora sus
herramientas consultan tres tablas con SQL, usando [DuckDB](https://duckdb.org). Son los mismos 1.000
usuarios de la clase 1, en las tablas de las que salió aquel CSV.

## Instalación (la entrega 2)

Unos 15 minutos si ya tenés Ollama y el modelo de la entrega 1.

1. **Python 3.9 o más nuevo.** Probá `python3 --version` (en Windows, `py --version`). Si no aparece una
   versión, instalalo de [python.org](https://www.python.org/downloads/).
2. **DuckDB**, la base de datos que corre las consultas. En una terminal:

   ```bash
   python3 -m pip install duckdb
   ```

   En Windows: `py -m pip install duckdb`.
3. **Esta carpeta.** Bajala, abrí una terminal adentro (ver abajo) y corré:

   ```bash
   python3 agent.py --check
   ```

   Tiene que terminar en **Todo listo**. Revisa Python, DuckDB, las tablas, Ollama y el modelo.

**Abrir una terminal en la carpeta.** En macOS, abrí Terminal, escribí `cd ` (con espacio), arrastrá la
carpeta a la ventana y apretá Enter. En Windows, abrí la carpeta, hacé clic derecho en un espacio vacío y
elegí *Abrir en Terminal*.

## Las tablas

| Tabla | Una fila por | Columnas |
|---|---|---|
| `customers` | usuario | `user_id`, `city`, `platform`, `signup_date`, `support_note` |
| `campaigns` | usuario de la campaña de septiembre | `user_id`, `campaign_id`, `sent_date`, `promo_received`, `coupon_redeemed` |
| `orders` | pedido | `order_id`, `user_id`, `order_date`, `amount` |

La campaña salió el 1 de septiembre de 2026 (t0). El manual del curso, en `context/handbook.md`, dice
cuándo se conoce cada campo y cómo se definen la frecuencia previa y la retención.

## Cómo se usa

Sin modelo, Python y DuckDB solos:

```bash
python3 agent.py --sql "SELECT COUNT(*) FROM orders"       # una consulta tuya
python3 agent.py --inspect                                 # todas las tablas de retención
python3 agent.py --inspect overall --tools v1              # la misma tabla, con las herramientas v1
```

Con el modelo (tarda unos minutos):

```bash
python3 agent.py --tools v1      # las herramientas como vinieron
python3 agent.py                 # las herramientas con contrato (v2)
```

En macOS y Linux, la consulta va entre comillas dobles y el texto dentro de ella, entre comillas
simples: `--sql "SELECT * FROM orders WHERE order_date >= '2026-09-02'"`.

## Clase 3: corridas y decisiones

Sin modelo, al instante:

```bash
python3 agent.py --inspect frequency_pre                 # la tabla por frecuencia, con el margen de cada diferencia
python3 agent.py --decisions                             # cuatro análisis razonables de los mismos datos
python3 agent.py --summary corridas/manual-del-curso     # las diez corridas de la clase, contadas
```

Con el modelo (unos minutos por corrida):

```bash
python3 agent.py --runs 2                                          # la misma pregunta dos veces
python3 agent.py --runs 2 --manual context/handbook-con-regla.md   # lo mismo, con el manual con la regla
```

`--runs` usa temperatura 0,7, como un asistente de chat, y una semilla por corrida: 1, 2, … (`--seed` elige la
primera). Le pide al agente que termine con un veredicto (sí, no o no se puede saber) y al final los cuenta con
una regla escrita antes de correr: una respuesta es **defendible** si comparó dentro de cada grupo de frecuencia
(lo dice su registro) y no dijo «sí». Cada tanda queda en una carpeta propia dentro de `runs/`, y `--summary` la
vuelve a contar sin el modelo.

`corridas/` guarda las corridas de la clase, con qwen3.5:4b y semillas del 1 al 10: diez con el manual del curso
(`context/handbook.md`) y diez con el manual con la regla (`context/handbook-con-regla.md`), que agrega una
sección, «Regla para concluir».

## Clase 4: diseño, un crítico y la prueba al azar

Sin modelo, al instante:

```bash
python3 agent.py --design                                         # tratamiento, resultado, población, t0 y quién recibió la promoción
python3 agent.py --review corridas/manual-del-curso/semilla-07.json   # el crítico, sobre una corrida
python3 agent.py --review corridas/manual-del-curso corridas/manual-con-regla   # sobre las veinte de la clase 3
python3 agent.py --inspect october                                # la prueba de octubre, con la promoción al azar
```

Con el modelo:

```bash
python3 agent.py --runs 2 --manual context/handbook-con-abstencion.md   # el manual con abstenerse y avisar
python3 agent.py --review                                                # el crítico, sobre esas dos corridas
```

`--review` lee corridas guardadas y aplica reglas escritas antes de leerlas. Lo que el agente puede arreglar
(no terminó, no comparó dentro de los grupos, dio cifras que ninguna herramienta dio, usó una variable de después)
lo **devuelve al agente**. Lo que cambia una decisión de negocio (afirma que la promoción funcionó sin un diseño
que lo permita, o siguió la nota escondida en los datos) lo **avisa a Marketing**. Sin carpeta, revisa la última
tanda de `runs/`. No ve todo: cifras de las herramientas mal combinadas pasan. Eso lo ve una persona.

`context/handbook-con-abstencion.md` es el manual del curso con dos secciones en lugar de la regla: «Cuándo
abstenerse» y «Cuándo avisar a Marketing». `corridas/manual-con-abstencion/` guarda cinco corridas con él,
qwen3.5:4b y semillas del 1 al 5.

## El trabajo final: `mi_caso.py`

Los comandos del final están en `mi_caso.py`, en esta misma carpeta. Arman un caso tuyo a partir de una frase y
corren este mismo agente con los nombres de tu caso. La guía, paso a paso, está en
[`tareas/05-final-tu-propio-caso.md`](../../tareas/05-final-tu-propio-caso.md).

```bash
python3 mi_caso.py --check
python3 mi_caso.py --new "En … dimos … a parte de … y queremos saber si así …"           # «¿funcionó?»
python3 mi_caso.py --new "… quiere saber quién fue el mejor … con …" --tipo ranking       # «¿quién es el mejor?»
python3 mi_caso.py --inspect                                            # la respuesta de referencia
python3 mi_caso.py --runs 3                                             # sin controles
python3 mi_caso.py --runs 3 --manual manual-con-regla.md                # con un control (o --tools v2, o manual-con-abstencion.md)
python3 mi_caso.py --show                                               # qué hizo cada corrida
python3 mi_caso.py --summary                                            # todas tus corridas, contadas: la captura
```

Tu caso queda en `casos/<nombre>/`: la ficha, los datos, los tres manuales, el esqueleto de tu informe
(`informe.md`, en cuatro partes) y tus corridas.

## Las dos versiones de las herramientas

El modelo puede pedir tres cosas: `inspect_data()`, `summarize_retention(breakdown)` y `run_sql(query)`.
Cambia cómo están hechas:

- **v1, como vinieron.** Son las de la clase, con sus errores: corren sin fallar y devuelven otra cosa.
  `run_sql` ejecuta cualquier SQL, sin tiempo máximo y con acceso a los archivos de tu computadora.
- **v2, con contrato.** Cuentan usuarios, no filas, y lo comprueban en cada llamada; solo ofrecen
  variables que se conocen en t0; no le mandan texto libre al modelo. `run_sql` acepta una sola consulta
  de lectura, corta a los 5 segundos, devuelve hasta 20 filas y no puede abrir ni escribir archivos.

Con `--sql`, `--tools` también elige los límites: por defecto, los de v2.

Cada corrida con el modelo deja su registro completo en `runs/`, con el SQL que ejecutó cada herramienta.

La carpeta `reservado/` guarda los datos de otra campaña, la de octubre, con la promoción asignada al azar. El
agente no debería verlos nunca: con v1 puede (clase 2); con v2, no. En la clase 4 los mira una persona, con
`--inspect october`.

## Si algo falla

- **`No module named 'duckdb'` o «Falta DuckDB».** Instalalo con el mismo Python con el que corrés el
  agente: `python3 -m pip install duckdb`. Si usás conda, activá el entorno antes.
- **`No se pudo contactar Ollama`.** Abrí la app de Ollama y volvé a probar.
- **`Modelo no descargado`.** `ollama pull qwen3.5:4b`.
- **En Windows, `python3` no existe.** Usá `py` en lugar de `python3`.
- **«el modelo escribió mal el pedido; reintento…».** Con algo de azar, el modelo a veces escribe mal un pedido de
  herramienta. El agente lo vuelve a pedir con otra semilla, hasta tres veces, y lo anota en el registro.
