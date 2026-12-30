# Contribuir a Art Strategy Framework

Antes de abrir trabajo, consulta el [PRD](docs/PRD.md) y elige su repositorio según la [arquitectura de coordinación](docs/architecture.md).

## Consultar el tablero

Desde la raíz del framework, consulta el tablero y abre el detalle del hito por su referencia. Por ejemplo, `asf-1` identifica la PoC jugable de Firenze:

```sh
printf '%s\n' '{"aif":"0.2","operation":"tasks_board"}' | .tasks-ai/bin/tasks-ai aif
printf '%s\n' '{"aif":"0.2","operation":"tasks_show","input":{"ref":"asf-1"}}' | .tasks-ai/bin/tasks-ai aif
```

Consulta el [contrato del tablero](.tasks-ai/AGENTS.md) para crear, actualizar o cerrar trabajo. El ejecutable y la base de datos son locales. En otra copia del repositorio, ejecuta `tasks-ai init` desde la raíz con un ejecutable de `tasks-ai` de la versión indicada en [`.tasks-ai/VERSION`](.tasks-ai/VERSION). La instalación crea un tablero vacío. Para continuar el trabajo existente, detén el tablero de origen antes de copiar su base y el de destino antes de restaurarla.

Registra las decisiones de arquitectura en el tablero. Actualiza su [índice generado](docs/decisions/README.md) con `.tasks-ai/bin/tasks-ai adr export --dir docs/decisions`. Comprueba la exportación con `.tasks-ai/bin/tasks-ai adr export --check --dir docs/decisions`.

## Proponer trabajo o revisar una entrega

1. **Nuevo juego:** presenta el juego, la modalidad de reglas, la experiencia artística y el primer hito verificable. Registra el alcance en el tablero correspondiente cuando Alfredo apruebe la prioridad.
2. **Cambio del estándar:** describe el problema observado, el criterio afectado y cómo se comprobará. Acuerda su aplicación a los hitos ya definidos antes de modificar el [estándar](docs/game-standard.md). Anota en el [registro de cambios](CHANGELOG.md) los cambios que afecten a los juegos.
3. **Aceptación de un hito:** consulta el alcance acordado en el tablero. Contrasta los criterios con las evidencias del juego. Alfredo acepta el resultado, incluida la revisión visual cuando corresponda. Registra las referencias de aceptación según la [arquitectura](docs/architecture.md).

## Revisar documentación y preparar cambios

- Identifica quién mantiene cada afirmación. Modifica su fuente; en los demás documentos, enlázala.
- Comprueba que los enlaces resuelven y que cada referencia de aceptación apunta a una revisión fija. Evita las rutas que dependan de una máquina concreta.
- Usa Conventional Commits en inglés, sin atribuciones a herramientas de IA. Antes de crear un commit, presenta los archivos preparados, la verificación y el mensaje para confirmación. Las operaciones remotas requieren autorización expresa.
