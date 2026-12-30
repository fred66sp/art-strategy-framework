# PRD: El arte de la estrategia

## 1. Metadatos de producto

| Campo | Valor |
|---|---|
| Tipo | Colección de juegos de tablero |
| Versión | 0.1 |
| Estado | Borrador; separa los acuerdos de las propuestas |
| Propietario | Alfredo González Portero |
| Fecha | 30 de diciembre de 2026 |
| Fuentes | [Mapa de evidencia](#17-mapa-de-evidencia-y-límites) |

## 2. Resumen y propósito

Jade VI y Connect IV son experiencias completas con reglas e identidades distintas. La colección amplía esa idea de forma selectiva: convertir juegos de tablero en experiencias estratégicas y artísticas a las que apetezca volver. El orden de trabajo se decide por títulos terminados y aceptados, sin comprometer un calendario de producción masiva.

## 3. Concepto de juego

Una colección para quienes buscan jugar y aprender estrategia a su ritmo. Cada título combina un tablero legible, un rival y una ambientación propia. El jugador obtiene una experiencia completa al entrar en un título, sin depender de un portal ni de otros juegos.

## 4. Problema y evidencia

La oportunidad declarada por Alfredo es extender la experiencia de los dos primeros títulos sin perder su carácter ni tener que reconstruir todo el método de trabajo. Los repositorios de referencia muestran dos motores y dos ambientaciones distintas. Eso aporta una base de comparación técnica; no demuestra demanda, retención ni la preferencia de un público concreto.

## 5. Público objetivo

**Hipótesis:** la colección puede interesar a quienes quieren un duelo de tablero contra la máquina y a quienes quieren aprender a jugar mejor. No se han validado segmentos ni perfiles demográficos. Alfredo es el propietario y primer evaluador del resultado; su aceptación no sustituye una prueba con otros jugadores.

## 6. Resultados esperados

- El jugador puede completar y entender una partida dentro del título elegido.
- Los recursos didácticos, cuando se incluyan, ayudan a practicar decisiones reales del juego.
- El tablero y la ambientación de cada título resultan reconocibles y legibles en los temas que ofrece.

## 7. Señales de éxito

| Señal | Método y fuente | Línea base | Resultado buscado y condición de revisión |
|---|---|---|---|
| Autonomía del recorrido | Jugar el duelo en la versión revisada y consultar la evidencia del título. | No hay una medición común de colección. | Antes de aceptar una entrega, poder iniciar y completar el duelo sin otro título ni portal. Si el recorrido no se completa, revisar la entrega. |
| Utilidad del primer ejercicio | Observar el uso de la primera lección y comprobar su solución con el motor; evidencia de la PoC. | `UNKNOWN`: primera observación en Firenze. | Antes de decidir el alcance del estreno, Alfredo debe poder valorar si la lección ayuda a practicar el concepto. Si se desconoce dónde se atasca el jugador, revisar el ejercicio antes de ampliarlo. |

No se fijan objetivos de audiencia o retención sin línea base ni método de medición acordado.

## 8. Alcance y catálogo

**Dentro:** títulos de tablero de autor, locales e independientes. **Fuera del alcance actual:** cuentas, sincronización entre dispositivos, progreso global y multijugador en red. Un escaparate futuro podrá enlazar a los juegos cuando aporte valor; jugar no dependerá de él.

| Título | Juego y ambientación | Decisión de colección |
|---|---|---|
| [Jade VI](https://github.com/fred66sp/jade-vi) | Ajedrez 6×6 · China imperial | Referencia existente |
| [Connect IV](https://github.com/fred66sp/connect-4-app) | Cuatro en raya · Inglaterra victoriana | Referencia existente |
| Firenze | Reversi · Renacimiento italiano | Primer piloto aprobado; el estreno se decide a partir de la PoC |
| Imperium | Damas · Roma imperial | Candidato; requiere elegir una modalidad |
| Al-Andalus | Backgammon · Al-Ándalus | Candidato; introduce azar y decisiones |
| Zen | Go 9×9 · Japón feudal | Candidato; requiere acordar repetición y puntuación |
| Valhalla | Hnefatafl · mundo nórdico | Exploración; requiere delimitar las reglas de referencia |
| Ankh | Senet · antiguo Egipto | Exploración; requiere documentar la reconstrucción elegida |

Los nombres y el orden de los candidatos posteriores a Firenze son provisionales. Las ambientaciones son interpretaciones creativas, no atribuciones históricas del origen de las reglas.

## 9. Capacidades de la experiencia

- Como jugador, quiero preparar, disputar y entender un duelo para tomar decisiones con arreglo a las reglas.
- Como aprendiz, quiero ver ejemplos y practicar para reconocer situaciones similares en mis partidas.
- Como jugador que vuelve al título, quiero conservar mi avance cuando se incluya guardado o progresión para continuar sin empezar de nuevo.

El alcance de cada título decide qué ayudas, historial, personajes o condecoraciones aportan valor. La dirección artística parte de muestras de portada, duelo y materiales. Cada juego conserva su lenguaje visual.

## 10. Criterios de producto

- Al elegir un título, el jugador puede jugarlo por sí solo.
- Cuando termina una partida, el resultado coincide con sus reglas.
- Si el juego ofrece una demostración, el lector puede seguirla y comprobar sus jugadas en el tablero.

Los criterios de la PoC de Firenze viven en el hito del [tablero del framework](../CONTRIBUTING.md#consultar-el-tablero). Los métodos comunes de comprobación se definen en el [estándar](game-standard.md).

## 11. Restricciones de calidad

El arte debe servir a la legibilidad. El título conserva su identidad sin degradar la comprensión del tablero o los controles. El [estándar](game-standard.md) define las comprobaciones de accesibilidad y de entrega.

## 12. Supuestos y dependencias

La reutilización del método entre motores distintos es una hipótesis que se comprueba con Firenze. La necesidad de automatizar el trabajo transversal queda por demostrar. Empezar otro título no depende de volver a alinear Connect IV con Jade VI.

## 13. Riesgos de la colección

| Riesgo | Respuesta |
|---|---|
| Pérdida de identidad o arte que estorba al juego | Alfredo revisa muestras de cada título antes de producir el resto. |
| Alcance que crece antes de encontrar una experiencia valiosa | Decide el volumen de contenido tras probar la primera entrega jugable. |
| Modalidades o reconstrucciones ambiguas | Acuerda y documenta las reglas de referencia antes de implementar cada motor. |

## 14. Decisiones de producto pendientes

| Decisión | Responsable | Cuándo se decide |
|---|---|---|
| Nombre definitivo y marca paraguas | Alfredo | Antes de presentar públicamente la colección como tal. |
| Contenido del estreno de Firenze | Alfredo | Tras jugar y revisar la PoC. |
| Prioridad del título posterior y oportunidad de un escaparate | Alfredo | Al revisar el resultado y el coste del siguiente paso. |

## 15. Plan de validación

Alfredo revisa el alcance, juega la entrega y acepta su calidad visual. El equipo del juego comprueba reglas, rendimiento y recorridos con la evidencia de su repositorio. Si se hacen pruebas con otros jugadores, separa sus observaciones de la evaluación del propietario.

## 16. Acuerdos y vigencia

Alfredo confirmó el 30 de diciembre de 2026 que Firenze es el siguiente juego y aprobó el alcance de su PoC. La prioridad previa de volver a alinear Connect IV queda superada como condición de avance. Consulta el [registro de cambios](../CHANGELOG.md) para la evolución del framework y revisa este PRD al cambiar una prioridad, un alcance o la evidencia de producto.

## 17. Mapa de evidencia y límites

| Fuente | Qué aporta | Límite |
|---|---|---|
| Propuesta inicial v0.3 de Alfredo, 29 de diciembre de 2026, apartados 1–3 y 6–7 | Visión, catálogo candidato y dirección artística. | Sus prioridades anteriores no prevalecen sobre los acuerdos posteriores. |
| Acuerdos de definición con Alfredo, 30 de diciembre de 2026; alcance operativo en el hito de Firenze | Prioridad aprobada, alcance de la PoC y tratamiento de los juegos de referencia. | No aprueban el alcance del estreno ni los candidatos siguientes. |
| Proyectos de referencia del [catálogo](#8-alcance-y-catálogo); diseño de Connect IV, §5.11 (29 de diciembre de 2026) | Dos experiencias existentes y registro del trabajo de alineación de Connect IV. | El contraste documental no equivale a una nueva aceptación visual ni a un estudio de usuarios. |
