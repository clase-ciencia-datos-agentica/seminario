# Clase 5 · Evaluar y defender un agente confiable

> ¿El sistema resiste una evaluación independiente?

**Al terminar vas a poder:** diseñar una evaluación de tareas y fallas; comparar agentes bajo
presupuestos comunes; calibrar revisores automáticos; entregar un resultado defendible y reproducible.

## Agenda

| Minutos | Bloque | Qué hacemos |
|---|---|---|
| 00–15 | Un caso nuevo | Un informe del agente sin controles sobre un caso armado a partir de una frase, y lo que sabemos que el agente no sabe |
| 15–35 | Cómo se evalúa un agente | Decidir antes de correr qué cuenta como buena respuesta; un caso con respuesta conocida; cambiar una sola cosa e informar el costo; quién revisa: una regla, una persona o un modelo como juez |
| 35–95 | El final, paso a paso | Los cinco pasos de la guía del final, en vivo, con un caso parecido a los de ustedes |
| 95–110 | La reflexión | Qué va en cada sección, cómo se evalúa y qué cuesta puntos |
| 110–120 | Cierre | Cinco clases en una tabla, y el plazo del final |

**Ejercicio central:** comparar el agente sin controles y con un control, con el mismo modelo, los mismos datos y
las mismas semillas, en un caso con respuesta conocida, y leer los registros además de contar los veredictos.

## Entrega

El final: [tu propio caso](../../tareas/05-final-tu-propio-caso.md). El modelo arma los datos a partir de una frase
tuya; corrés el agente sin controles, elegís un control de las clases 2 a 4 y lo aplicás; mandás la captura de
`--summary` y una reflexión. Individual o en grupos de hasta 3, hasta el viernes 4/12 a las 23:59, por el portal UM.
No hay defensa: la demo de esta clase es el recorrido.

## Lecturas

- Sayash Kapoor et al. (2025). [AI Agents That Matter](https://arxiv.org/abs/2407.01502). *Transactions on Machine Learning Research*. Evaluación y costos.
- Stephan Rabanser et al. (2026). [Towards a Science of AI Agent Reliability](https://proceedings.mlr.press/v306/rabanser26a.html). *ICML*. Dimensiones de confiabilidad.
- Lianmin Zheng et al. (2023). [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685). *NeurIPS Datasets and Benchmarks*. Límites de los jueces LLM.
- Inioluwa Deborah Raji et al. (2020). [Closing the AI Accountability Gap](https://arxiv.org/abs/2001.00973). *ACM FAT\**. Auditoría de punta a punta.

Para ampliar:

- Anthropic (2026). [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents).
- Chip Huyen (2025). [Agents](https://huyenchip.com/2025/01/07/agents.html).
- Zana Buçinca et al. (2021). [To Trust or to Think: Cognitive Forcing Functions Can Reduce Overreliance on AI in AI-assisted Decision-making](https://doi.org/10.1145/3449287). *Proceedings of the ACM on Human-Computer Interaction 5*.
- Zachary T. Rewolinski et al. (2026). [Sanity Checks for Agentic Data Science](https://arxiv.org/abs/2604.11003). *arXiv*.

## Materiales

Se publican en esta carpeta.
