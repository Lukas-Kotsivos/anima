# Mediciones y política de modelos

[English](measurements.md) · [Deutsch](measurements.de.md) · **Español** · [Français](measurements.fr.md) · [Русский](measurements.ru.md) · [Volver al README](../README.es.md)

## Mediciones

**Banco de pruebas: tiempo hasta la primera palabra (15 de diciembre de 2026)**

<p align="center"><img src="../bilder/first-word-test-runs.es.png" alt="Tiempo hasta la primera palabra en 17 ejecuciones" width="100%"></p>

*Método.* 17 ejecuciones de la misma conversación guionizada de 14 mensajes en el estilo de escritura del usuario, con un pulgar abajo tras el mensaje 6 y una petición que inicia una búsqueda en internet. Cada ejecución trabajó sobre una copia de la memoria. Se mide el tiempo desde el envío de un mensaje hasta la primera palabra visible en el chat. Se muestran los mensajes 2 a 14 (n = 11 por ejecución, más el mensaje justo después del pulgar abajo); el primer mensaje tras el arranque (unos 8 a 10 s) no se incluye. Entre ejecuciones se hicieron cambios, por lo que las ejecuciones son una secuencia de pasos de desarrollo, no repeticiones. Modelo de lenguaje: la versión más pequeña de Qwen 4 del banco de pruebas sobre Strata, sistema de prueba como abajo.

*Dónde se va el tiempo* (ejecución 15, mensajes 2 a 14):

| Paso | Tiempo |
| --- | --- |
| interrumpir el tiempo libre cuando el usuario escribe | menos de 0,1 a 1 s |
| todos los componentes cerebrales juntos (lectura, emociones, memoria, guardián, planificador) | 0,13 a 0,4 s, de ellos el modelo de frases 0,12 a 0,38 s y la lógica cerebral 12 a 15 ms |
| el modelo de lenguaje lee la parte nueva de la conversación (unos 900 a 1.300 tokens) | 1,9 a 2,3 s |
| el modelo de lenguaje escribe la respuesta | 1 a 3 s (48 a 52 tokens/s) |
| comprobaciones (inglés, nota, afirmaciones anticipadas) | 1 a 4 ms |
| segundo intento, solo si salta una comprobación (3 a 5 de 14 mensajes) | 3 a 5 s más |

Las causas principales de las esperas anteriores fueron, por orden: la lista de herramientas se añadía de nuevo al contexto del tiempo libre en cada interrupción; el motor de inferencia tenía poco espacio para conservar estados anteriores de la conversación; el inicio fijo del contexto se leía de nuevo en cada respuesta; el índice de hechos recalculaba entradas guardadas; los ejemplos de afecto se calculaban solo en el primer uso. Las cinco están corregidas. Quedan pendientes el primer mensaje tras el arranque y el tiempo de lectura restante, que podría acortarse guardando un estado tras cada respuesta.

**Banco de pruebas: habla (16 de diciembre de 2026, primeras mediciones)**

*Método.* Voz: Qwen3-TTS en una implementación en C++ (Vulkan) en la tarjeta gráfica del sistema de prueba. Factor de tiempo real = tiempo de cálculo dividido por la duración del audio generado; primer sonido = tiempo desde el texto de un fragmento hasta sus primeras muestras de audio. Funcionamiento completo: dos conversaciones habladas guionizadas de unos 3 minutos cada una (voces sintéticas), con modelo de lenguaje, audición y voz funcionando a la vez. Primeras mediciones, aún no repetidas.

| Medida | Resultado |
| --- | --- |
| voz, modelo pequeño (0,6B), factor de tiempo real | 0,11 (unas 9 veces más rápido que el tiempo real) |
| voz, modelo mayor (1,7B), factor de tiempo real | 0,15 |
| primer sonido de un fragmento | 0,04 s |
| voz en el procesador en su lugar (4 núcleos), factor de tiempo real | 0,77 |
| primera palabra en funcionamiento completo (2 pruebas) | 11 a 23 s, aún no aceptable |

Causa de la primera palabra lenta, según lo medido: con voz, modelo de lenguaje y audición a la vez, la memoria gráfica y la memoria principal estaban llenas y el sistema recurría al intercambio; el modelo de lenguaje leía entonces el inicio de la conversación a unos 120 en lugar de 400 tokens/s. Se está trabajando en ello.

**Sistema de prueba**

| Pieza | Especificación |
| --- | --- |
| Procesador | AMD Ryzen 5 7600 (6 núcleos) |
| Memoria | 32 GB DDR5 |
| Tarjeta gráfica | AMD Radeon RX 6700 XT, 12 GB |
| Almacenamiento | SSD NVMe, PCIe |
| Sistema operativo | Linux |
| Motor de inferencia | llama.cpp (Vulkan) para los resultados de abajo; desde el 8 de diciembre de 2026 [Strata](https://github.com/Niko1221/Strata) (HIP), ver el [registro de progreso](../PROGRESS.es.md) |
| Modelo de lenguaje | Qwen 4 35B-A3B, cuantizado a 4 bits |

**Resultados**

| Métrica | Qwen 4 35B-A3B | Modelo anterior |
| --- | --- | --- |
| Velocidad de generación, programa de prueba (solo el modelo) | 36 a 44 tokens/s | |
| Velocidad de generación, programa de prueba con Strata y predicción de varios tokens | 69 a 70 tokens/s | |
| Velocidad de generación, sistema Anima completo en conversación | mediana 28,9 tokens/s (28 respuestas, 13,8 a 31,1) | mediana 8,3 tokens/s (16 respuestas, 6,6 a 10,9) |
| Primer token, modelo cargado (programa de prueba) | 0,1 s | |
| Primer token, sistema Anima completo en conversación | mediana 1,1 s (34 respuestas, 0,2 a 2,4 s) | mediana 0,7 s (29 respuestas) |
| Primera respuesta tras el arranque | de 1,5 a 1,7 s | |
| Tiempo de carga del modelo | 3 s | |
| Vuelta del tiempo libre a la conversación | pendiente | 1,8 s, antes de la optimización 21 s |

**Método.** La velocidad de generación es el número de tokens escritos por segundo durante una respuesta, medida en modo de conversación normal sin razonamiento extendido. «Modelo cargado» significa que el modelo ya está en memoria (arranque en caliente); «primera respuesta tras el arranque» es la primera respuesta después de cargarlo (arranque en frío). Las cifras del programa de prueba proceden de un programa independiente que solo carga el modelo de lenguaje; cada configuración se midió en varias ejecuciones y la tabla muestra el rango observado. Las cifras del sistema completo proceden del registro que Anima escribe para cada respuesta en conversaciones reales (Qwen 4: conversaciones del 6 de diciembre de 2026; modelo anterior: prueba final del 3 de diciembre de 2026). En la velocidad solo cuentan respuestas de al menos 20 tokens; en el primer token, solo respuestas sin llamada a herramientas. En el sistema completo funcionan a la vez el control emocional, la memoria y otros componentes; la diferencia con el programa de prueba se sigue investigando.

**Direcciones emocionales (Qwen 4)**

Cada dirección emocional se mide a partir de pares de ejemplos: el mismo mensaje del usuario, respondido una vez con esa emoción y otra de forma neutral o contraria. Los mensajes están escritos con el estilo real del usuario, y ninguno de los ejemplos de comportamiento nombra la emoción. Para validarla, la dirección se calcula con una mitad de los pares y se prueba con la otra.

| Origen de los ejemplos | Direcciones | Pares por dirección | Coincidencia de las mitades | Aciertos en ejemplos no vistos |
| --- | --- | --- | --- | --- |
| frases con palabras emocionales | 3 | 50 | 0,93 a 0,94 | 100 % |
| comportamiento en la conversación, frente a una respuesta neutral | 6 | 12 | 0,19 a 0,90 | 83 a 100 % |
| comportamiento en la conversación, frente a las demás emociones o lo contrario | 10 | 16 | 0,46 a 0,84 | 89 a 100 % |

La coincidencia de las mitades es la similitud coseno de las dos direcciones parciales (1 significa la misma dirección). Un acierto significa que, en un par no usado para el cálculo, la dirección distingue correctamente la respuesta emocional de la de comparación. Para cada emoción se busca además, en 17 niveles, la dirección más fuerte con la que las respuestas siguen siendo claras y coherentes; ese nivel cuenta como 100 %. El detector de si el usuario atiende a Anima reconoció 12 de 12 y 14 de 14 frases de prueba sin falsas alarmas.

**Historial de desarrollo**

```mermaid
xychart-beta
    title "Velocidad de generación en conversación real (tokens por segundo, mediana)"
    x-axis ["03.12. modelo anterior", "04.12. Qwen 4, primera integración", "06.12. Qwen 4, sistema completo"]
    y-axis "tokens/s" 0 --> 35
    bar [8.3, 25.1, 28.9]
```

| Fecha | Paso | Medido |
| --- | --- | --- |
| 30.11.2026 | prototipo: núcleo, valores emocionales, memoria, página de chat, conjunto de prueba de 25 preguntas | unas 17 de 25 respuestas buenas |
| 01.12.2026 | origen de cada recuerdo, estado de ánimo durante varios días, pensamiento propio en las pausas | implementado |
| 02.12.2026 | modelo mayor con mezcla de expertos, partes del modelo desde SSD y memoria RAM | 6,5 a 8,2 tokens/s |
| 03.12.2026 | mejora de velocidad: lectura mientras el usuario escribe, 16 GB del modelo fijos en la memoria RAM | primer token 0,6 a 0,7 s; 8,6 tokens/s; 16 GB cubren el 98 % de los usos de expertos |
| 03.12.2026 | emociones como vectores de dirección directamente en el pensamiento, escala de intensidad | detección de atención 12 de 12 |
| 04.12.2026 | Qwen 4 35B-A3B, vectores de dirección para Qwen 4 añadidos a llama.cpp, espacios de trabajo separados para conversación y tiempo libre | 36 a 44 tokens/s; vuelta del tiempo libre 1,8 s en lugar de 21 s; 19 direcciones emocionales medidas |
| 04.12.2026 | primera integración de Qwen 4 en el sistema completo, diez situaciones cotidianas (por ejemplo entusiasmo ignorado, elogio, silencio largo) | mediana 25,1 tokens/s en conversación; bloqueos de hasta 51 s antes del primer token detectados y corregidos |
| 05.12.2026 | contribución a llama.cpp aceptada | |
| 06.12.2026 | espacio de trabajo propio para la autocorrección, mensajes de voz y lectura en voz alta, memoria con pruebas, impulso y vínculo con el usuario | mediana 28,9 tokens/s y primer token mediana 1,1 s en conversación; herramienta de memoria usada en 4 de 51 respuestas antes de la reforma de la memoria; mensajes de voz 8 de 8, memoria 29 de 29 pruebas automáticas |
| 07.12.2026 | modo de sueño: cola de vivencias sin procesar, ciclos de sueño, sueños con origen | calibrado con datos reales |
| 08.12.2026 | motor de inferencia Strata; primeros componentes inspirados en el cerebro en el sistema existente | 69 a 70 tokens/s (programa de prueba); primer token 0,2 a 0,9 s |
| 09.12.2026 | ejes de protección: una emoción fuerte ya no pasa por alto una pregunta | menos monólogo, ninguna respuesta vacía en la prueba global |
| 12.12.2026 | análisis del modelo; pequeños modelos especializados: guardián del inglés y cabezal aprendido para consultar | guardián del inglés 299 de 300 tras unas 5 palabras, ninguna falsa alarma en 306 respuestas reales |
| 13 a 14.12.2026 | análisis del sistema completo; concepto de dos hemisferios; reconstrucción según el modelo del cerebro en el banco de pruebas | experimento de dos hemisferios 93 % en lugar de 58 %; más de 190 pruebas automáticas (230 el 15 dic) |
| 15.12.2026 | 17 ejecuciones guionizadas en el banco de pruebas; tiempo de respuesta, idioma y honestidad con los encargos | primera palabra en general 2,0 a 3,3 s en lugar de 6 a 25 s; 230 pruebas automáticas |
| 16.12.2026 | el banco de pruebas habla: voz fragmento a fragmento, conectado al proyecto hermano True Hearing | voz unas 9 veces más rápido que el tiempo real, primer sonido 0,04 s; primera palabra en funcionamiento completo aún 11 a 23 s |

## Política de modelos

Anima no depende de un modelo concreto. Cuando aparece un modelo mejor con licencia abierta que funciona en un PC doméstico, se sustituye el componente de lenguaje; la memoria y el carácter se mantienen. El modelo actual es Qwen 4 35B-A3B (licencia Apache 2.0).
