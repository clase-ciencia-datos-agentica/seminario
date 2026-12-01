# Entrega 4 · Repetir la demo y leer

Individual · para la clase 5 · una hora como máximo

Dos partes, como las entregas anteriores: repetís en tu computadora lo que vimos en la clase 4 y leés un extracto
de una de las lecturas.

## Primero: bajá el agente de nuevo

Es el agente de las clases 2 y 3, con opciones nuevas: el diseño del caso, un crítico que revisa las corridas y la
prueba de octubre, con la promoción asignada al azar. No hay nada nuevo que instalar.

1. **Bajá este repositorio de nuevo** (botón verde *Code* → *Download ZIP*, o `git pull` si lo clonaste) y
   abrí una terminal en la carpeta `ejemplos/agente-vainilla-sql`. Usá la carpeta nueva: la de la entrega 3 no
   tiene las opciones de la clase 4.
2. **Verificá el agente:**

   ```bash
   python3 agent.py --check
   ```

   Tiene que terminar en **Todo listo**. Ollama tiene que estar abierto, como en las entregas anteriores.

En Windows, escribí `py` donde dice `python3`.

## Después: los pasos de la demo, en el mismo orden

Copiá cada comando, pegalo en la terminal y compará con lo que vimos en clase. Todos responden al instante, menos
el paso 5, que usa el modelo dos veces y tarda unos minutos.

1. **El diseño.** Las cinco preguntas antes de calcular, y quién recibió la promoción: 400 de los 500 clientes
   frecuentes y 100 de los otros 500.

   ```bash
   python3 agent.py --design
   ```

2. **El crítico, sobre el informe de la clase.** Tres reglas pasan y una no: afirma que la promoción funcionó.
   Decisión: avisar a Marketing.

   ```bash
   python3 agent.py --review corridas/manual-del-curso/semilla-07.json
   ```

3. **El crítico, sobre las veinte corridas de la clase 3.** Al final, la cuenta: avisar 4 · devolver 2 · aceptar 14.

   ```bash
   python3 agent.py --review corridas/manual-del-curso corridas/manual-con-regla
   ```

4. **El manual con abstención.** Abrí en tu editor `context/handbook-con-abstencion.md` y buscá las secciones
   «Cuándo abstenerse» y «Cuándo avisar a Marketing». Después, el crítico sobre sus cinco corridas grabadas:

   ```bash
   python3 agent.py --review corridas/manual-con-abstencion
   ```

5. **Tus corridas, con ese manual, y el crítico sobre ellas.** La misma pregunta dos veces, y después el crítico
   sobre esa tanda (sin carpeta, `--review` revisa la última):

   ```bash
   python3 agent.py --runs 2 --manual context/handbook-con-abstencion.md
   python3 agent.py --review
   ```

   **Sacale una captura a lo que devuelve `--review`.**

6. **La prueba de octubre.** La promoción asignada al azar: +4,7 puntos, con un margen de ±9,7.

   ```bash
   python3 agent.py --inspect october
   ```

Si tus corridas salen distintas a las de la clase, está bien: el crítico las revisa igual. Si alguna dice «Para
Marketing:», el crítico la muestra con una flecha: es el agente avisando.

## Leé un extracto

Uno de los de las [lecturas de la clase 4](../clases/04-supervision-y-causalidad/#lecturas): Hernán y Robins, los
capítulos 1 y 3 de *Causal Inference: What If*; Sharma y Kiciman, las cuatro etapas de DoWhy; o Zečević et al.,
*Causal Parrots*, la introducción y las conclusiones. Entre 30 y 40 minutos.

## Qué mandar

Antes de la clase 5, por el portal UM:

- La **captura del paso 5**: el crítico, sobre tus dos corridas con el manual con abstención.
- **Una línea sobre la lectura:** una idea que te llevás.

Es la entrega 4 (10%).

¿Algo no anda? Escribile al docente con la captura del error; también podés usar
[Codespaces](../instalacion/codespaces.md).
