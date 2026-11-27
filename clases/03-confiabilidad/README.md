# Clase 3 · Confiabilidad entre corridas

> ¿El agente llega a la misma conclusión si lo ejecutamos de nuevo?

**Al terminar vas a poder:** medir cuánto cambia la respuesta del agente al repetir la misma pregunta;
distinguir tres razones por las que cambia un número (la muestra, el agente y las decisiones de análisis);
fijar antes de mirar qué cuenta como buena respuesta; informar el conjunto de corridas, no la que más conviene.

## Antes de la clase

La [entrega 2](../../tareas/02-repetir-la-demo-y-leer.md): los pasos de la demo de la clase 2, con la captura del
último, y una lectura. Para la clase no hace falta instalar nada más: las demos van en la pantalla del docente.

## Agenda

| Minutos | Bloque | Qué hacemos |
|---|---|---|
| 00–15 | La misma pregunta, varias respuestas | Diez corridas del agente con contrato, con la misma pregunta: tres veredictos distintos |
| 15–30 | Por qué cambia la respuesta | El azar del modelo, el margen de cada número y una regla para contar, escrita antes de correr |
| 30–45 | Decisiones declaradas | Cuatro análisis razonables de los mismos datos, y las instrucciones del agente como una decisión más |
| 45–100 | Taller: corridas y decisiones | Contar los veredictos de corridas repetidas y cambiar el manual del agente, en vivo |
| 100–120 | Comprobación de aprendizaje | Una conclusión completa: el número, su margen, las corridas, las decisiones y los límites |

**Ejercicio central:** hacer la misma pregunta diez veces con cada manual del agente, contar los veredictos
con una regla escrita antes de correr y comprobar qué decisiones de análisis cambian la conclusión.

## Entrega

[Repetir la demo y leer](../../tareas/03-repetir-la-demo-y-leer.md): bajar el agente de nuevo, repetir en tu
computadora los pasos de la demo, en el mismo orden, y leer un extracto de una de las lecturas. Mandás una
captura del último paso y una línea sobre la lectura. Individual, una hora, antes de la clase 4, por el portal UM.

## Lecturas

Para la entrega 3, elegí una y leé el extracto indicado (30 a 40 minutos).

- Martin Bertran, Riccardo Fogliato y Zhiwei Steven Wu (2026). [Many AI analysts, one dataset: Navigating the agentic data science multiverse](https://pmc.ncbi.nlm.nih.gov/articles/PMC13393493/). *PNAS 123(29)*. Introducción, el diseño del estudio y la dispersión entre análisis.
- Stephan Rabanser et al. (2026). [Towards a Science of AI Agent Reliability](https://proceedings.mlr.press/v306/rabanser26a.html). *ICML*. Introducción y las dimensiones de la confiabilidad.
- Andrew Gelman et al. (2020). [Bayesian Workflow](https://arxiv.org/abs/2011.01808). *arXiv*. Introducción y la comprobación del modelo.

Para ampliar:

- Raphael Silberzahn et al. (2018). [Many Analysts, One Data Set](https://www.psychologicalscience.org/journals/ampps/2515245917747646/). *Advances in Methods and Practices in Psychological Science 1(3)*.
- Jonah Gabry et al. (2019). [Visualization in Bayesian Workflow](https://academic.oup.com/jrsssa/article/182/2/389/7070184). *Journal of the Royal Statistical Society Series A 182(2)*.
- Cynthia Rudin (2019). [Stop explaining black box machine learning models for high stakes decisions and use interpretable models instead](https://www.nature.com/articles/s42256-019-0048-x). *Nature Machine Intelligence 1*.
- Zachary T. Rewolinski et al. (2026). [Sanity Checks for Agentic Data Science](https://arxiv.org/abs/2604.11003). *arXiv*.

## Materiales

- **Las diapositivas:** [en PDF](diapositivas.pdf), para leerlas acá mismo, o [en HTML](diapositivas.html),
  para bajarlas (botón *Download raw file*) y abrirlas en el navegador.
- **El caso inicial:** [el informe](caso-inicial/informe.md) que llegó a Marketing, una de diez corridas con
  la misma pregunta, y [su registro](caso-inicial/registro.json).
- **El Agente Vainilla SQL**, con las opciones nuevas de la clase 3: [`ejemplos/agente-vainilla-sql`](../../ejemplos/agente-vainilla-sql/).
  Las corridas grabadas de la clase están en su carpeta `corridas/`. Repetir la demo es la
  [entrega 3](../../tareas/03-repetir-la-demo-y-leer.md); las instrucciones están en su [LEEME](../../ejemplos/agente-vainilla-sql/LEEME.md).
