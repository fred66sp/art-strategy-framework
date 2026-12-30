# Estándar de los juegos de Art Strategy

Este estándar se exige a los juegos nuevos. Jade VI y Connect IV sirven como referencias; solo se plantea un cambio en ellos cuando se identifica una carencia concreta frente a un criterio acordado. Para una prueba de concepto, el hito especifica qué parte se debe demostrar; la aceptación de la prueba de concepto no equivale a la de una publicación.

## Garantías y evidencias

| Criterio | Qué debe garantizar el juego | Evidencia para aceptar |
|---|---|---|
| Autonomía | El duelo se juega sin cuenta, servidor de juego, portal ni otro título de la colección. | Completar el recorrido de juego en la versión estática del título. |
| Reglas y determinismo | El motor aplica las reglas publicadas y se prueba fuera del navegador. La misma posición y acción, con las mismas entradas de azar si las hay, producen el mismo resultado. | Casos reproducibles de legalidad, transición y finalización, incluidas las excepciones de la modalidad elegida. |
| Rival artificial | Si hay rival artificial, sus jugadas son legales. Una respuesta pendiente de otra partida no altera la actual. | Posiciones verificadas y una prueba de la cancelación o descarte tras sustituir una partida. Registra las condiciones de la medición si se evalúa latencia o dificultad. |
| Persistencia | Si hay guardado, las partidas y preferencias tienen claves propias y formatos versionados. Reanudar conserva el estado. Un dato inválido se trata sin afectar a otros juegos. Si el título registra resultados, repetir el cierre no duplica el historial ni los logros. | Pruebas de recarga, datos inválidos y, cuando corresponda, cierre repetido y lectura de datos de versiones anteriores. |
| Aprendizaje | Si hay Academia, cada demostración y solución respeta las reglas del motor del título. | Ejecución reproducible de sus secuencias y comprobación de las soluciones con el motor. |
| Accesibilidad | Los recorridos principales funcionan con teclado y foco visible. El juego respeta la preferencia de movimiento reducido y se adapta a escritorio y móvil. | Comprobación en navegador de los recorridos, el contraste y los temas que ofrece el juego. Distingue dispositivo físico y emulación. |
| Identidad y arte | El título tiene identidad propia. Las parejas de escenas día/noche conservan la composición. El inventario identifica el origen, el uso y las características de los recursos servidos. | Muestras aprobadas antes de producir el inventario completo, comprobaciones de referencias y revisión visual de Alfredo. |
| Entrega | El título mantiene pruebas y comandos de verificación en su repositorio. | Registra el resultado de pruebas, análisis estático, comprobación de tipos y compilación aplicables. Identifica el alcance de la revisión en navegador y las comprobaciones pendientes. |

## Diseño técnico de referencia

Vue, TypeScript y Vite son la base de referencia de Jade VI y Connect IV. Para un título nuevo, toma esos proyectos como evidencia de patrones existentes, sin copiar supuestos de reglas ni hacer del código de un juego una dependencia de otro.

Mantén el motor y la IA separados de la interfaz y del almacenamiento. Mantén en el título su ciclo de partida, persistencia, contenido didáctico y arte. Si una búsqueda necesita un proceso en segundo plano, decide a partir de su coste medido y comprueba el descarte de respuestas obsoletas.

Los requisitos propios de una modalidad, los umbrales de rendimiento y la extensión de la Academia o del elenco se concretan en cada juego. Registra cualquier excepción acordada según la [política de referencias](architecture.md#referencias-entre-repositorios).
