# Instrucciones para agentes

Empieza por la [guía de contribución](CONTRIBUTING.md). Antes de cambiar otro repositorio, lee sus instrucciones y delimita el encargo autorizado.

- Consulta el tablero antes de abrir trabajo. Si existe una tarea aplicable, continúa desde ella.
- Para consultar o actualizar el tablero del framework, ejecuta `.tasks-ai/bin/tasks-ai aif` desde la raíz del framework. Para trabajar en un juego, usa el tablero y la configuración de ese juego.
- Lleva la evidencia y el estado del trabajo a la fuente indicada en la [arquitectura](docs/architecture.md). Si una comprobación no se ejecutó, indícalo expresamente.
- Eleva a Alfredo los cambios de alcance, las excepciones al estándar y la aceptación del hito.
- Memoria de sesión: `acm start` abre la sesión sobre `.agent-memory/memory.db` (SQLite directo, sin db-ai); `acm aif` es la interfaz autodescriptiva del resto de operaciones.

@.tasks-ai/AGENTS.md
@.tasks-ai/CONTRATO_ETIQUETAS.md
