# Arquitectura de coordinación

El framework coordina la colección por hitos. Cada título tiene un repositorio propio y conserva el control de su implementación y publicación. El piloto sirve para probar este reparto antes de invertir en automatización.

El [ADR-001](decisions/001-coordinar-la-coleccion-por-hitos-independientes.md) registra el motivo y las alternativas de esta decisión.

## Fuentes canónicas

| Información | Fuente |
|---|---|
| Visión, catálogo y prioridades de la colección | [PRD](PRD.md) |
| Garantías exigidas a los juegos y cómo comprobarlas | [Estándar](game-standard.md) |
| Estado, alcance acordado y aceptación de un hito de colección | Tablero del framework |
| Trabajo y estado de las tareas de un juego | Tablero del juego |
| Reglas, diseño, arte, pruebas, entregas y evidencia de un juego | Repositorio del juego |
| Flujo para proponer, revisar y registrar trabajo | [Guía de contribución](../CONTRIBUTING.md) |

El hito del framework describe el resultado que se acepta. El tablero del juego desglosa el trabajo necesario. Ninguno mantiene una copia del estado del otro.

## Referencias entre repositorios

Los enlaces de navegación llevan a la fuente vigente. Usa su dirección estable; evita los enlaces relativos que presupongan que dos repositorios están en carpetas vecinas.

En cada aceptación, fija la revisión del estándar aplicado y la revisión que contiene la evidencia del juego. Registra ambas referencias en el hito del framework. Si una evidencia solo existe localmente, consérvala en la fuente acordada antes de cerrar el hito. Una revisión posterior del estándar no cambia un acuerdo previo: requiere una decisión explícita para aplicarse a ese hito.

## Reutilización y automatización

Comparte criterios y patrones antes que código. Para proponer una extracción, identifica al menos dos necesidades reales, un contrato estable y una forma de mantener los juegos independientes. La similitud visual o de nombres no basta.

La coordinación inicial usa los tableros existentes y las verificaciones de cada proyecto. Propón automatización si el piloto revela una tarea repetitiva o una fuente de errores verificable. Empieza por una comprobación local de solo lectura si resuelve el problema.
