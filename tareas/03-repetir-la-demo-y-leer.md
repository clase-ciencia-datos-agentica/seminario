# Entrega 3 · Repetir la demo y leer

Individual · para la clase 4 · una hora como máximo

Dos partes, como las entregas 1 y 2: repetís en tu computadora lo que vimos en la clase 3 y leés un extracto
de una de las lecturas.

## Primero: bajá el agente de nuevo

Es el agente de la clase 2, con opciones nuevas: hacer la misma pregunta varias veces y contar los
veredictos, probar decisiones de análisis y cambiar el manual que recibe el modelo. No hay nada nuevo que
instalar.

1. **Bajá este repositorio de nuevo** (botón verde *Code* → *Download ZIP*, o `git pull` si lo clonaste) y
   abrí una terminal en la carpeta `ejemplos/agente-vainilla-sql`.
2. **Verificá el agente:**

   ```bash
   python3 agent.py --check
   ```

   Tiene que terminar en **Todo listo**. Ollama tiene que estar abierto, como en las entregas anteriores.

En Windows, escribí `py` donde dice `python3`.

## Después: los pasos de la demo, en el mismo orden

Copiá cada comando, pegalo en la terminal y compará con lo que vimos en clase. Los pasos 1, 2, 3 y 5
responden al instante; los pasos 4 y 6 usan el modelo, dos veces cada uno, y tardan unos minutos.

1. **La referencia.** La tabla por frecuencia, ahora con el margen de cada diferencia: 0 puntos, con un
   margen de ±8,8.

   ```bash
   python3 agent.py --inspect frequency_pre
   ```

2. **Cuatro análisis.** La misma tabla con cuatro decisiones razonables. Si «frecuente» es desde 3
   pedidos, aparece una diferencia de 31 puntos.

   ```bash
   python3 agent.py --decisions
   ```

3. **Diez corridas grabadas.** Las de la clase, con tu mismo modelo, contadas con la regla: sí 4 · no 4 · no se puede saber 2.

   ```bash
   python3 agent.py --summary corridas/manual-del-curso
   ```

4. **Tus corridas.** La misma pregunta dos veces, en tu computadora, cada una con su semilla.

   ```bash
   python3 agent.py --runs 2
   ```

5. **El manual con la regla.** Abrí en tu editor `context/handbook-con-regla.md` y buscá la sección «Regla
   para concluir». Después, sus diez corridas grabadas:

   ```bash
   python3 agent.py --summary corridas/manual-con-regla
   ```

6. **Tus corridas, con la regla.** La misma pregunta dos veces, con el otro manual:

   ```bash
   python3 agent.py --runs 2 --manual context/handbook-con-regla.md
   ```

   Al final sale una tabla con tus dos corridas y sus veredictos: **sacale una captura**.

   Si una corrida dice «no se puede saber» pero no comparó por frecuencia, no cuenta como defendible: es el
   veredicto correcto sin haber mirado la evidencia. En la clase pasó con la semilla 2.

Si tus veredictos salen distintos a los de la clase, está bien: es justamente el tema. Lo vemos en la clase 4.

## Leé un extracto

Uno de los de las [lecturas de la clase 3](../clases/03-confiabilidad/#lecturas): Bertran, Fogliato y Wu
sobre analistas de IA con los mismos datos [F04], Rabanser et al. sobre la confiabilidad de los agentes [F10]
o Gelman et al. sobre cómo comprobar un modelo [S02]. Entre 30 y 40 minutos.

## Qué mandar

Antes de la clase 4, por el portal UM:

- La **captura del paso 6**: tus dos corridas con el manual con la regla, contadas.
- **Una línea sobre la lectura:** una idea que te llevás.

Es la entrega 3 (10%).

¿Algo no anda? Escribile al docente con la captura del error; también podés usar
[Codespaces](../instalacion/codespaces.md).
