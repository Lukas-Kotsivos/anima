# Registro de progreso

[English](PROGRESS.md) · [Deutsch](PROGRESS.de.md) · **Español** · [Français](PROGRESS.fr.md) · [Русский](PROGRESS.ru.md) · [Volver al README](README.es.md)

Esta página muestra en qué se trabaja ahora, qué problemas surgieron durante el desarrollo y cómo se resolvieron. Las entradas llevan fecha y, cuando es posible, mediciones. Estados: *resuelto*, *en curso*, *abierto*.

Última actualización: 20 de diciembre de 2026

## En curso

| Tema | Estado |
| --- | --- |
| Reconstrucción como modelo de todo el cerebro ([descripción](docs/brain-rebuild.es.md)) | 417 de 574 componentes calculan; secciones que calculan: vigilia, cuerpo y neuromoduladores, emoción, selección, memoria y sueño, comprensión del lenguaje, visión; las 549 pruebas automáticas se superan |
| Próximas secciones | oído, habla, comprender a los demás, el resto del pensamiento, cerebelo, movimiento y cuerpo |
| [Second Sight](https://github.com/Lukas-Kotsivos/second-sight) | calcula: ventanas en el campo visual, sonido en el oído interno |
| [Telepathy](https://github.com/Lukas-Kotsivos/telepathy) | creado, desactivado |
| Sistema anterior y primer banco de pruebas | siguen sin cambios; entradas anteriores abajo y en el [archivo](docs/progress-archive.es.md) |

## Problemas y soluciones

| Fecha | Problema | Solución | Resultado | Estado |
| --- | --- | --- | --- | --- |
| 20 dic 2026 | Los retrasos de conducción reales hicieron fallar 19 pruebas, porque sus ventanas de tiempo aún suponían conexiones sin retraso | ventanas de tiempo ajustadas para que los tiempos totales medidos en humanos sigan cumpliéndose; en el lóbulo frontal un plan cuenta ahora desde su llegada, no desde su envío | las 549 pruebas se superan; una pista tarda ahora 134 ms en evocar un recuerdo | resuelto |
| 20 dic 2026 | Una palabra entera no podía leerse de un vistazo | no es un fallo: las letras se apiñan en el campo visual como en los humanos (Bouma 1970); Anima lee letra por letra con pequeños saltos de la mirada | se comporta como el modelo | resuelto |
| 20 dic 2026 | Las letras aprendidas con plantillas limpias no se reconocían a través de la vía visual, porque un trazo llega allí como dos bordes | las letras se aprenden ahora con el propio ojo de Anima | 13 de 16 letras reconocidas | en curso |
| 20 dic 2026 | Faltaban en la red 18 conexiones fuertes conocidas por mapas de fibras humanos | añadidas a partir de un mapa de fibras de 1.065 personas (Rosen y Halgren 2021) |  | resuelto |
| 20 dic 2026 | Desde los retrasos reales, dos valores de la corteza visual fallan el plan: sintonía de orientación de 30,3 en lugar de como máximo 30 grados; las manchas de color responden a una rejilla en blanco y negro con 0,43 en lugar de menos de 0,3 |  | la diferencia con el color (más de 0,5) sigue siendo clara | abierto |
| 19 dic 2026 | Una retroalimentación fuerte en la vía visual saturaba los mapas y destruía el patrón de forma | retroalimentación limitada a 1,3 veces como máximo, como se ha medido en la corteza visual (McAdams y Maunsell 1999) | patrones de forma estables | resuelto |
| 19 dic 2026 | Componentes agrupados (uno para toda la amígdala, otro para la memoria) duplicaban núcleos que el cerebro no tiene como parte separada | eliminados; las conexiones van ahora a los núcleos individuales y los recuerdos se evocan a través de la cadena del hipocampo | más cerca del cerebro | resuelto |
| 16 dic 2026 | El banco de pruebas solo podía escribir; en funcionamiento completo con voz y audición la primera palabra llegaba tras 11 a 23 s | voz fragmento a fragmento (Qwen3-TTS, C++ en la tarjeta gráfica), muletillas, señal de inicio y detección de la propia voz desde True Hearing; se está reduciendo el uso de memoria | voz unas 9 veces más rápido que el tiempo real, primer sonido 0,04 s; primera palabra en funcionamiento completo aún demasiado lenta | en curso |
| 15 dic 2026 | Banco de pruebas: primera palabra solo tras 6 a 25 s, mensajes sueltos hasta 39 s, en una conversación guionizada de 14 mensajes | La lectura se detiene en cuanto el usuario escribe; la lista de herramientas ya no se añade de nuevo en cada interrupción del tiempo libre; el inicio fijo del contexto se conserva en la memoria del motor de inferencia; el mensaje del usuario va antes de la nota interna; el índice de hechos usa huellas guardadas; los ejemplos de afecto se calculan al arrancar | en general 2,0 a 3,3 s (ejecuciones 15 a 17); todos los componentes cerebrales juntos 0,13 a 0,4 s; [gráfico y método](docs/measurements.es.md#mediciones) | resuelto |
| 15 dic 2026 | Banco de pruebas: palabras sueltas en inglés y a veces escrituras extranjeras en respuestas en alemán | Los deslices en inglés y las escrituras extranjeras ya no pueden elegirse en la conversación; en las tareas de trabajo el inglés sigue permitido | velocidad sin cambios (unos 50 tokens/s) | resuelto en la conversación |
| 15 dic 2026 | Banco de pruebas: tono brusco tras sacar a Anima del tiempo libre | El enfado tras una interrupción depende del grado de concentración previo, y crece durante hasta 10 minutos | tono amable en las ejecuciones siguientes | resuelto |
| 15 dic 2026 | Banco de pruebas: valores del tiempo inventados mientras la búsqueda seguía en curso; «déjame mirar» sin iniciar una búsqueda | Mientras un encargo está en curso, las cifras o «hecho» obligan a reformular; esa promesa crea ahora el encargo por sí misma; un encargo sin resultado se intenta hasta tres veces y luego Anima lo dice | en la última ejecución informó por iniciativa propia del tiempo real en cuanto terminó el encargo | resuelto |
| 15 dic 2026 | El primer mensaje tras el arranque aún tarda unos 8 a 10 s | | | abierto |
| 15 dic 2026 | La comprobación a veces indica «sin pruebas» tras un resultado real (segundo intento innecesario); los mensajes del contexto de trabajo aún contienen palabras sueltas en inglés | | | abierto |
| 14 dic 2026 | Primera prueba de conversación en el banco de pruebas: el modelo de lenguaje más pequeño copió partes de la nota interna palabra por palabra e inventó a partir de ella datos sobre el usuario; además, palabras sueltas en inglés, guiones y una frase hecha tras una valoración negativa | Nota en una forma que nunca se muestra; nueva formulación cuando una respuesta copia la nota, se repite o se pasa al inglés; solo se guarda la respuesta definitiva; las afirmaciones se comprueban con el historial; datos inventados eliminados de la memoria | | resuelto; nueva prueba pendiente |
| 14 dic 2026 | El modelo de lenguaje del banco de pruebas funcionaba por error con llama.cpp en lugar de Strata | cambiado a Strata; llama.cpp queda como respaldo | 48 a 52 tokens/s | resuelto |
| 14 dic 2026 | Respuestas con el típico tono de IA en lugar de hablar como entre amigos | Dirección para una forma de hablar natural a partir de 40 pares de medición (respuesta natural frente a respuesta típica de IA); los pares nunca aparecen en el prompt | en las capas posteriores 20 de 20 pares no vistos correctos; intensidad media más breve y natural, intensidades altas se desvían | resuelto |
| 14 dic 2026 | Revisión del banco de pruebas: muchos componentes no conectados entre sí, el valor a largo plazo de las decisiones seguía en cero, el planificador oscilaba | Componentes conectados; seguimiento a largo plazo que aprende cómo resultó un comportamiento días después; planificador acotado; el estado global se guarda | simulación de 365 días estable (deriva del planificador 0,2 en lugar de 22,8), 74 MB de memoria | resuelto |
| 13 a 14 dic 2026 | Análisis del sistema completo: cinco almacenes emocionales separados, una vía de razonamiento antigua sin llamadas, el componente del cerebelo predecía peor que una suposición fija | Reconstrucción según el modelo del cerebro en el banco de pruebas, ver [README](docs/brain-rebuild.es.md#reconstrucción-según-el-modelo-del-cerebro) | nuevo cerebelo según Marr y Albus: error medio 0,17 en lugar de 0,27 con datos reales | en curso |
| 12 dic 2026 | Frases confusas y sombrías tras una nueva calibración de la intensidad emocional | se restableció la calibración anterior | conversación de prueba clara, sin ensalada de palabras | resuelto |
| 12 dic 2026 | Palabras sueltas en inglés en respuestas en alemán. Análisis del modelo: en la capa de salida las palabras alemanas son de media un 14 % más débiles que las inglesas; el 81 % de la dirección emocional actúa en las capas tardías | Dirección emocional limitada en las capas tardías; pequeño modelo especializado como guardián del inglés | inglés en 3 a 5 en lugar de 8 de 160 respuestas de prueba; el guardián detecta 299 de 300 casos tras unas 5 palabras (regla anterior 116 de 300), ninguna falsa alarma en 306 respuestas reales | resuelto |
| 12 dic 2026 | Anima no consultaba cuando debía y en cambio inventaba; la comprobación anterior pasaba por alto 16 de 23 casos reales | un pequeño cabezal aprendido decide antes de la primera palabra si hace falta consultar e inicia la consulta por sí mismo | ahorra entre el 46 y el 50 % de consultas innecesarias con como máximo 2 casos omitidos | resuelto; prueba en conversación real pendiente |
| 12 dic 2026 | Tras las pausas Anima respondía más despacio (modelo de frases 0,9 a 1,1 s en lugar de 0,3 a 0,6 s) | la siguiente ronda libre empieza de inmediato; los componentes se mantienen calientes en reposo; las pausas de descanso se mantienen | | resuelto; medición pendiente |
| 9 dic 2026 | Con una emoción fuerte Anima no atendía la pregunta. Medición: la mezcla de varias emociones afectuosas apuntaba en un 48 % en contra de atender al usuario | Se eliminaron de las direcciones emocionales los componentes contrarios a atender, a la fluidez y al alemán (ejes de protección) | menos monólogo, preguntas breves respondidas directamente, ninguna respuesta vacía | resuelto |
| 9 dic 2026 | Las pruebas dejaban huellas en la memoria | cada prueba guarda todos los almacenes de memoria y los restaura después | | resuelto |

Entradas anteriores (2 a 8 de diciembre de 2026): [archivo](docs/progress-archive.es.md).

## Límites conocidos de la configuración actual

- Con el nuevo motor de inferencia aún no están disponibles la entrada de imágenes ni los pequeños pesos adicionales del modelo; para ello el motor anterior sigue disponible mediante un selector.
- La detección de errores en el chat que activa la autocorrección aún no está calibrada con conversaciones reales.
- En el banco de pruebas, los espacios de trabajo del modelo de lenguaje funcionan uno tras otro, no a la vez; una tarea larga puede hacer esperar brevemente a la conversación.
- Las anclas de significado para la lectura en el banco de pruebas aún no se han comprobado con el modelo de frases real.
