# Reconstrucción según el modelo del cerebro

[English](brain-rebuild.md) · [Deutsch](brain-rebuild.de.md) · **Español** · [Français](brain-rebuild.fr.md) · [Русский](brain-rebuild.ru.md) · [Volver al README](../README.es.md)

**Punto de partida.** En diciembre de 2026 se analizó por completo el sistema existente: qué componente llama a cuál y qué tuvo efecto real en 18 conversaciones de prueba. Muchas partes habían crecido una tras otra y no encajaban bien. Había cinco almacenes separados para las emociones, una vía de razonamiento antigua ya no se llamaba, y un componente de aprendizaje inspirado en el cerebelo predecía peor que una suposición neutra fija (error medio 0,27 frente a 0,17).

**Idea central.** El conocimiento, el pensamiento y el lenguaje no se pueden separar dentro de un modelo de lenguaje. En lugar de desmontar el modelo, se limita su papel, de forma parecida a las áreas del lenguaje del hemisferio izquierdo: lee el mensaje y formula la respuesta. Qué se va a decir lo deciden componentes fuera del modelo; estos entregan al modelo de lenguaje una nota breve, el paquete de pensamiento. Solo se aprende fuera del modelo de lenguaje: en la memoria, en un fichero de hechos con origen y nivel de confianza, y en los pequeños componentes. Los componentes funcionan en un ritmo continuo en el procesador, también cuando nadie escribe.

**Dos hemisferios y un cuerpo calloso.** El hemisferio izquierdo es el modelo de lenguaje. El derecho no contiene deliberadamente ningún modelo de lenguaje: percibe la forma en lugar de las palabras, como la melodía de la frase, el ritmo y el tono, percibe los emoticonos como una cara y señala lo nuevo. Un cuerpo calloso estrecho con pocas líneas une ambas mitades y transmite sobre todo lo sorprendente; una puerta de confianza solo deja pasar tanto como el lado derecho ha demostrado ser fiable. En un experimento con un pequeño cerebro modelo, ambas mitades juntas resolvieron el 93 % de las tareas, frente al 58 % sin conexión; más líneas no aportaron más. Un hemisferio derecho vacío no aprendió nada de pocas respuestas, por eso empieza con conocimiento preentrenado.

**Componentes.**

| Parte del cerebro | Tarea en Anima | Estado |
| --- | --- | --- |
| Tálamo | regula qué sentidos y señales internas pasan; los mensajes del usuario tienen prioridad | construido |
| Memoria de trabajo | pocas plazas con una puerta que aprende; las promesas y las preguntas abiertas se conservan | construido |
| Lóbulo frontal | objetivos con un orden fijo, planificación sin palabras, honestidad como bloqueo estricto, comprobación antes de enviar | construido |
| Ganglios basales | vías de avance y de freno, aprendizaje mediante una señal de recompensa, habituación | construido |
| Cerebelo | predicción según el modelo de Marr y Albus; con datos reales, error medio 0,17 en lugar del 0,27 anterior | construido |
| Amígdala y emociones | un único almacén emocional con niveles temporales de agudo a carácter; los neuromoduladores actúan como reguladores, no como emociones | construido |
| Hipocampo | vivencias con sello emocional, detector de novedad que aprende | construido |
| Hipotálamo | necesidades como cercanía, curiosidad y descanso como impulso; motivo para escribir por iniciativa propia | construido |
| Sueño | presión de sueño a partir de vivencias sin procesar y un reloj interno; repetición nocturna de la que aprenden los pequeños componentes | construido |
| Memoria autobiográfica | imagen de sí misma a partir de lo vivido; solo cambia de noche y tras varias pruebas | construido |
| Memoria del lenguaje | diccionario alemán e inglés a partir de redes léxicas abiertas; el lenguaje coloquial como parte principal, aprendido de conversaciones y lecturas | construido |
| Leer y hablar (izquierda) | significado mediante anclas en lugar de listas de palabras; el modelo de lenguaje formula a partir del paquete de pensamiento y no decide nada | construido |
| Corteza auditiva | izquierda: palabras mediante reconocimiento de voz; derecha: tono y huella de voz sin modelo de lenguaje; se reconocen voces ajenas | construido; la audición procede del proyecto hermano [True Hearing](https://github.com/Lukas-Kotsivos/true-hearing), conexión pendiente |
| Actuar | todas las herramientas del sistema existente; espacios de trabajo separados para conversación, encargos y tiempo libre, y autocorrección | construido |
| Vista | cámara con medición de profundidad y reconocimiento de expresiones faciales | previsto, cuando haya cámara |
| Sentido corporal | estado del cuerpo como sentido propio | reservado para un futuro cuerpo robótico |

Cada componente puede desactivarse por separado o funcionar en modo sombra, en el que calcula sin tener efecto. Así cada parte puede compararse con el comportamiento anterior.

**Banco de pruebas.** La reconstrucción se desarrolla en un banco de pruebas propio junto al sistema en funcionamiento, que sigue sin cambios. Como modelo de lenguaje se usa una versión más comprimida de Qwen 4 35B-A3B en el motor de inferencia Strata (48 a 52 tokens/s). 230 pruebas automáticas comprueban los componentes; una ejecución simulada de 365 días se mantuvo estable. El banco de pruebas tiene su propia página de chat y se prueba en conversación real desde el 14 de diciembre de 2026. El cambio solo se hará cuando allí funcione mejor que el sistema actual.

**Descartado a propósito.** Las redes de impulsos, que funcionan con pulsos como las neuronas reales, fueron en un experimento unas 300 veces más lentas en el procesador y no más precisas; solo serán una opción con hardware especializado. Una memoria de Hopfield fue igual de buena, pero de 6 a 15 veces más lenta.
