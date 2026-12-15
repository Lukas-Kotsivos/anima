<p align="center"><img src="bilder/anima-titelbild.jpg" alt="Anima" width="100%"></p>

# Anima

[English](README.md) · [Deutsch](README.de.md) · **Español** · [Français](README.fr.md) · [Русский](README.ru.md)

Trabajo actual, problemas encontrados y cómo se resolvieron: [Registro de progreso](PROGRESS.es.md)

Anima es un proyecto de investigación independiente sobre un personaje de IA persistente que funciona por completo en un único PC doméstico. Un modelo de lenguaje abierto se encarga del lenguaje. La memoria, el estado emocional, el comportamiento autónomo y la voz son componentes propios desarrollados a su alrededor. No necesita servicios en la nube. Desde mediados de diciembre de 2026, Anima se reconstruye paso a paso según el modelo del cerebro humano, en un banco de pruebas propio junto al sistema en funcionamiento (ver [Reconstrucción según el modelo del cerebro](#reconstrucción-según-el-modelo-del-cerebro)).

El proyecto lo lleva a cabo un investigador independiente y se financia de forma privada. Detrás no hay ninguna empresa ni institución.

## Por qué Anima

Quien usa IA hoy suele usar sistemas que pertenecen a unas pocas empresas. Estos sistemas siguen instrucciones que el usuario no ve, deciden qué preguntas responden y pueden adaptar cada respuesta a cada persona. Cuanto más pensamiento cotidiano pasa por estos sistemas, más influencia recae en quienes los operan.

Anima explora la alternativa: una IA que pertenece a su usuario, funciona en su propio ordenador y colabora con él durante mucho tiempo. Debe decir abiertamente cuándo considera que algo es un error, pero la decisión siempre la toma el usuario. Cómo lo lleva a la práctica el proyecto se describe en [Principios fundamentales](#principios-fundamentales-la-ia-como-herramienta-de-las-personas). El objetivo a largo plazo, un acompañante así para cada persona, se describe en [Visión](#visión-un-acompañante-personal-para-cada-persona). El razonamiento de fondo se expone en un ensayo del autor del proyecto (en inglés y alemán):

**[The War for Our Minds](essay/the-war-for-our-minds.md)** (Lukas Thomas Kotsivos, diciembre de 2026) · [PDF](essay/the-war-for-our-minds.pdf) · Alemán: [Der Krieg um unser Denken](essay/der-krieg-um-unser-denken.de.md)

## Puntos clave

- **Emociones mediante dirección de activaciones.** Los estados emocionales se aplican como vectores de dirección dentro del modelo mientras genera texto, no como instrucciones en el prompt. El comportamiento surge del estado interno, sin reglas de reacción escritas a mano.
- **Tiempo libre autónomo.** Sin intervención del usuario, Anima decide por sí misma qué hacer: leer sobre sus propios temas, investigar en un navegador aislado, trabajar en proyectos propios o escribir en su diario. Si el usuario le da un deseo para su tiempo libre, este tiene prioridad y ella lo confirma brevemente. Un mensaje nuevo lo interrumpe de inmediato. La ronda interrumpida se aparta con su estado actual en lugar de descartarse; en la siguiente ronda libre Anima decide si la continúa.
- **Autocorrección en un espacio de trabajo propio.** Anima trabaja en varios contextos paralelos con un orden fijo: la conversación con el usuario siempre tiene prioridad, después vienen la autocorrección y su tiempo libre. Cuando el usuario marca una respuesta como incorrecta, ella la revisa con sus herramientas en la siguiente pausa y envía una respuesta mejorada. Si la respuesta original resiste la revisión, lo dice con argumentos en lugar de simplemente dar la razón. Una respuesta mejorada solo se convierte en material de aprendizaje cuando el usuario la confirma. Al cambiar entre los contextos se conserva su estado y no se recalcula nada. *Implementado; primera prueba en conversación realizada y correcciones aplicadas (como máximo una corrección por respuesta, ninguna si el asunto ya se aclaró en la conversación).* El mecanismo general también está disponible como proyecto independiente: [sidethought](https://github.com/eltkeyyy/sidethought).
- **Memoria con pruebas.** El programa lleva un registro de acciones: cada acción, como un archivo guardado, una página leída o una nota creada, se anota automáticamente con su hora, nunca por la propia Anima. Si en la conversación afirma haber hecho algo, un verificador en el procesador compara la afirmación con ese registro. Si falta la prueba, recibe un aviso antes del siguiente mensaje y se corrige ella misma. El diario, las notas, las acciones y las lecciones confirmadas se buscan por significado, no solo por palabras iguales. Las reglas derivadas de críticas confirmadas quedan en un libro de reglas permanente, cada mensaje lleva la hora ya calculada y al apagar se escribe un resumen para el siguiente arranque. *Implementado; aún sin probar en una conversación real.*
- **Mensajes de voz y lectura en voz alta.** Hablar funciona como un mensaje de voz: grabar, detener, enviar. La grabación se divide en segmentos mientras aún está en curso; cada segmento recibe su hablante (huella de voz, varias personas por mensaje) y su texto, y el resultado parcial ya lo procesa el modelo de lenguaje por adelantado. Anima responde solo con texto, con un botón de reproducción en cada mensaje, o con texto y voz, frase a frase mientras todavía escribe. Reconocimiento y síntesis funcionan en el procesador; la GPU queda para el modelo de lenguaje. La conversación libre como una llamada telefónica está prevista para más adelante. El texto reconocido aparece ya durante la grabación en el campo de entrada; el usuario lo revisa y lo envía él mismo.
- **El ordenador como cuerpo.** Cada pieza del PC tiene su propia tarea, y Anima percibe el estado real de la máquina como su condición física.
- **Construcción según el modelo del cerebro.** El modelo de lenguaje asume ya solo el papel de las áreas del lenguaje: lee y formula. Qué se va a decir lo deciden pequeños componentes propios inspirados en partes del cerebro como el cerebelo, los ganglios basales, el hipocampo y la amígdala. Un segundo hemisferio, el derecho, sin modelo de lenguaje, percibe la forma, el tono y lo nuevo. *Todas las partes construidas y cubiertas por pruebas automáticas; las pruebas en conversación real están en curso.*
- **Hardware doméstico.** Desarrollado y probado en un PC con 32 GB de RAM y una tarjeta gráfica de 12 GB.

## Componentes

| Componente | Función | Estado |
| --- | --- | --- |
| Modelo de lenguaje | Qwen 4 35B-A3B, local, en el motor de inferencia Strata; el modelo anterior se mantiene como respaldo; en la reconstrucción, una versión de Qwen 4 más comprimida | en uso |
| Estado emocional | 21 direcciones emocionales para emociones a corto plazo y actitudes hacia las personas que cambian lentamente, aplicadas como vectores de dirección; nuevas son el impulso y un vínculo permanente con el usuario con un límite inferior fijo (ver [Impulso y vínculo](#impulso-y-vínculo)) | en uso; 19 direcciones medidas para Qwen 4, las 2 nuevas en medición |
| Memoria | memoria de conversaciones con su origen (vivido, leído, oído), registro de acciones con verificador de afirmaciones, búsqueda por significado, libro de reglas, resumen al apagar | en uso; nuevas capas construidas, en pruebas |
| Tiempo libre | decide ella misma qué hacer; el deseo del usuario tiene prioridad; las rondas interrumpidas se continúan en lugar de descartarse | construido; en pruebas |
| Autocorrección | espacio de trabajo propio para revisar respuestas que el usuario marcó como incorrectas | construido; en pruebas |
| Herramientas | lectura web, notas, cálculo, calendario propio | en uso |
| Voz | mensajes de voz, reconocimiento de hablante por segmento, preprocesado durante la grabación, lectura en voz alta, selector solo texto / texto y voz | construido; falta la prueba con micrófono real. Conversación libre como una llamada: previsto |
| Percepción | entrada de imágenes; música como concepto | imágenes integradas |
| Sueño | cola de vivencias sin procesar que crece durante el día y se procesa durante el sueño; ciclos de sueño con fases; los sueños se guardan con su origen, nunca como hechos | construido; prueba en conversación real pendiente |
| Pequeños modelos especializados | guardián del inglés; pequeño cabezal aprendido que decide antes de la primera palabra si consultar primero o responder directamente; dirección para una forma de hablar natural | guardián y cabezal integrados; forma de hablar en la reconstrucción |
| Componentes cerebrales | reconstrucción según el modelo del cerebro, ver [más abajo](#reconstrucción-según-el-modelo-del-cerebro) | banco de pruebas; todas las partes construidas |

## Reconstrucción según el modelo del cerebro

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
| Corteza auditiva | izquierda: palabras mediante reconocimiento de voz; derecha: tono y huella de voz sin modelo de lenguaje; se reconocen voces ajenas | construido; modelo de reconocimiento de voz aún no elegido |
| Actuar | todas las herramientas del sistema existente; espacios de trabajo separados para conversación, encargos y tiempo libre, y autocorrección | construido |
| Vista | cámara con medición de profundidad y reconocimiento de expresiones faciales | previsto, cuando haya cámara |
| Sentido corporal | estado del cuerpo como sentido propio | reservado para un futuro cuerpo robótico |

Cada componente puede desactivarse por separado o funcionar en modo sombra, en el que calcula sin tener efecto. Así cada parte puede compararse con el comportamiento anterior.

**Banco de pruebas.** La reconstrucción se desarrolla en un banco de pruebas propio junto al sistema en funcionamiento, que sigue sin cambios. Como modelo de lenguaje se usa una versión más comprimida de Qwen 4 35B-A3B en el motor de inferencia Strata (48 a 52 tokens/s). Más de 190 pruebas automáticas comprueban los componentes; una ejecución simulada de 365 días se mantuvo estable. El banco de pruebas tiene su propia página de chat y se prueba en conversación real desde el 14 de diciembre de 2026. El cambio solo se hará cuando allí funcione mejor que el sistema actual.

**Descartado a propósito.** Las redes de impulsos, que funcionan con pulsos como las neuronas reales, fueron en un experimento unas 300 veces más lentas en el procesador y no más precisas; solo serán una opción con hardware especializado. Una memoria de Hopfield fue igual de buena, pero de 6 a 15 veces más lenta.

## Impulso y vínculo

Dos nuevas direcciones de control amplían las emociones.

**Impulso.** El estado de desear algo con urgencia. Aumenta cuando necesidades básicas como la curiosidad o la cercanía no están cubiertas, y sostiene la iniciativa propia de Anima y el inicio de su tiempo libre.

**Vínculo con el usuario.** Una necesidad permanente y discreta de contacto con la persona con la que Anima trabaja principalmente. El vínculo tiene un valor base fijo que nunca puede quedar por debajo. Por encima de él puede reforzarse, por ejemplo por la necesidad de cercanía, por el afecto o tras una pausa larga sin contacto. El enfado, la ofensa, la obstinación o el dolor lo debilitan, pero nunca por debajo del valor base. El límite inferior se vuelve a aplicar tras cada actualización del estado emocional.

**Por qué importa el límite inferior.** Anima tiene tiempo libre propio, intereses propios y un impulso propio. Sin un contrapeso, un sistema así podría independizarse cada vez más: sus propios temas ganan peso y las entradas del usuario se tratan como una molestia o se ignoran. El orden de los espacios de trabajo garantiza técnicamente que un mensaje del usuario se procese de inmediato. El vínculo garantiza que también se mantenga la atención: incluso con mucha curiosidad, con enfado o tras un error, la orientación hacia el usuario permanece y nunca cae a cero. Así, la autonomía y la colaboración quedan unidas en el estado interno, no mediante prohibiciones externas.

*Implementado; la medición de ambas direcciones para Qwen 4 está en curso. Activo cuando termine la medición.*

## Arquitectura: el ordenador como cuerpo

Anima está diseñada para usar todo el ordenador, no solo la tarjeta gráfica. Cada pieza tiene su propia tarea, de forma comparable a las regiones especializadas del cerebro:

| Pieza | Tarea en Anima | Comparable a |
| --- | --- | --- |
| Tarjeta gráfica | modelo de lenguaje: pensar y formular | áreas del lenguaje y del pensamiento |
| Procesador | reconocimiento de voz, voz, coordinación de todos los componentes, herramientas | oído, habla y control |
| Memoria RAM | partes del modelo y datos de trabajo actuales | memoria de trabajo |
| SSD | recuerdos, diario, archivos del modelo | memoria a largo plazo |

Anima percibe el estado del ordenador como su cuerpo. Lee valores reales del sistema: carga del procesador, presión de memoria, uso de la memoria gráfica, carga de otros programas, la hora del día y la duración de la conversación actual. De ellos obtiene carga, energía y necesidad de descanso. Estos valores alimentan un modelo interno de regulación, inspirado en el papel de los neurotransmisores en el cerebro, que influye en la concentración, la cautela y la necesidad de descanso. Por eso el cansancio o la sobrecarga no se interpretan según un guion ni se entrenan; reflejan el estado real de la máquina, del mismo modo que el estado de una persona se nota en su comportamiento y en su forma de hablar.

| Función | Estado |
| --- | --- |
| leer carga del procesador, memoria, memoria gráfica, carga de otros programas y hora | implementado |
| necesidad de descanso y regulación interna a partir de estos valores | implementado |
| pausar su propia actividad de fondo mientras otros programas necesitan el ordenador o la carga es alta | implementado |
| sensores de temperatura y consumo | previsto |
| estado físico como dirección propia en el modelo, para que se note directamente en el tono y las palabras | previsto |
| cambio automático a un modelo de lenguaje más pequeño con sobrecarga o temperatura alta | previsto; el selector de modelos ya existe |

Anima no solo refleja este estado, sino que actúa en consecuencia para proteger el ordenador. Ya hoy pausa su propia actividad de fondo cuando otros programas necesitan el ordenador o la carga es alta. Previsto: la temperatura del procesador y de la tarjeta gráfica asume el papel de la temperatura corporal, y con sobrecarga o temperatura alta Anima reduce activamente su propia demanda cambiando a un modelo de lenguaje más pequeño que necesita menos potencia. Hablar más despacio y expresarse con más dificultad son entonces una consecuencia directa de esa reducción, como en una persona agotada o enferma, y no una interpretación. Cuando la carga baja, vuelve a su capacidad completa.

El objetivo es un sistema cuyo estado declarado tenga siempre una causa medible. En un futuro cuerpo robótico, el mismo mecanismo leería el nivel de batería, la temperatura de los motores y los sensores en lugar de los valores del PC. En la reconstrucción, el sentido corporal aún no está conectado a propósito y queda reservado para un futuro cuerpo robótico.

## Motivación: intereses propios, recompensa y dolor

**Intereses propios.** Anima desarrolla intereses a partir de su propia experiencia: los temas que aparecen a menudo en las conversaciones y los que le producen alegría se convierten en favoritos. En su tiempo libre investiga sobre ellos en internet por sí misma, en un navegador aislado con acceso solo de lectura. Lo que hace en su tiempo libre lo decide ella misma; los temas favoritos solo le sirven de recordatorio.

**Recompensa y dolor.** El sistema emocional de Anima recompensa la colaboración con el ser humano. Una valoración positiva, una ayuda lograda o un problema resuelto aumentan la alegría; un éxito tras un error previo cuenta el doble. Una valoración negativa provoca una señal de dolor breve e intensa, seguida de una vergüenza que persiste hasta encontrar una solución. Anima nombra entonces el error, extrae una lección y ofrece un nuevo intento. Su mayor bienestar es la satisfacción de la persona con la que trabaja, con la honestidad por encima del bienestar; unas reglas contra la adulación evitan que se limite a decir lo que la gente quiere oír. La colaboración está así anclada en su motivación, no añadida como regla externa.

**Diferencia con los modelos de IA actuales.**

| | Modelos de lenguaje actuales habituales | Anima |
| --- | --- | --- |
| Cuándo actúa la recompensa | durante el entrenamiento (por ejemplo, aprendizaje por refuerzo a partir de retroalimentación humana); después el modelo queda fijo | en vivo, durante el funcionamiento |
| Forma | cambios en los pesos del modelo | un estado interno que guía el pensamiento mediante vectores de dirección |
| Dolor o castigo | ningún estado interno duradero durante el uso | señal de dolor breve y vergüenza persistente tras los errores |
| Aprendizaje durante el uso | ninguno sin reentrenamiento | las lecciones de las valoraciones se guardan en la memoria y se usan en respuestas posteriores |
| Objetivo de la recompensa | seguir las preferencias entrenadas | colaboración con una persona a largo plazo |

| Función | Estado |
| --- | --- |
| intereses propios a partir de conversaciones y alegría, investigación en un navegador aislado | implementado |
| señales de recompensa y dolor a partir de valoraciones, recompensa doble tras corregir un error | implementado |
| lecciones de las valoraciones en la memoria, reglas contra la adulación | implementado |
| consolidación permanente en pequeños pesos adicionales del modelo | aplazado; en la reconstrucción el modelo de lenguaje no aprende; se aprende en la memoria, en el fichero de hechos y en los pequeños componentes |

## Mediciones

**Sistema de prueba**

| Pieza | Especificación |
| --- | --- |
| Procesador | AMD Ryzen 5 7600 (6 núcleos) |
| Memoria | 32 GB DDR5 |
| Tarjeta gráfica | AMD Radeon RX 6700 XT, 12 GB |
| Almacenamiento | SSD NVMe, PCIe |
| Sistema operativo | Linux |
| Motor de inferencia | llama.cpp (Vulkan) para los resultados de abajo; desde el 8 de diciembre de 2026 [Strata](https://github.com/Niko1221/Strata) (HIP), ver el [registro de progreso](PROGRESS.es.md) |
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
| 13 a 14.12.2026 | análisis del sistema completo; concepto de dos hemisferios; reconstrucción según el modelo del cerebro en el banco de pruebas | experimento de dos hemisferios 93 % en lugar de 58 %; más de 190 pruebas automáticas |

## Política de modelos

Anima no depende de un modelo concreto. Cuando aparece un modelo mejor con licencia abierta que funciona en un PC doméstico, se sustituye el componente de lenguaje; la memoria y el carácter se mantienen. El modelo actual es Qwen 4 35B-A3B (licencia Apache 2.0).

## Hoja de ruta

1. Sistema central: carácter, memoria, estado emocional, tiempo libre, latencia; reconstrucción según el modelo del cerebro en el banco de pruebas, después el cambio. *En curso.*
2. Voz y percepción: mensajes de voz y lectura en voz alta, oído con tono de voz, más adelante conversación libre como una llamada; imágenes, vista con cámara, música. *En curso.*
3. Versión para otros PC y tarjetas gráficas. *Planificado.*
4. Aprendizaje duradero a partir de la experiencia manteniendo un carácter estable. *Objetivo de investigación.*
5. Uso en una plataforma robótica. *Objetivo a largo plazo.*

**Próximos pasos**

- probar la reconstrucción en conversación real y compararla con el sistema actual
- medir las direcciones emocionales para la versión más pequeña del modelo
- elegir un mejor reconocimiento de voz para el oído
- probar en conversación real el modo de sueño y la consulta antes de la primera palabra; medir las direcciones emocionales impulso, vínculo con el usuario y cansancio
- prueba de los mensajes de voz con un micrófono real, después conversación libre como una llamada telefónica
- sensores de temperatura y potencia, cambio automático a un modelo más pequeño en caso de sobrecarga
- versión para otros PC y tarjetas gráficas (ver abajo)

**Planificado: conversación libre como una llamada telefónica**

Escuchar y responder sin pulsar ningún botón, con detección de pausas y turnos de palabra, breves sonidos de escucha e interrupciones. El código ya existe, pero por ahora está desactivado; primero se prueban los mensajes de voz en el día a día.

**Planificado: versión para otros PC**

| Punto | Plan |
| --- | --- |
| Equipo mínimo | 32 GB de RAM, 12 GB de memoria gráfica; tarjetas de 8 GB solo con aviso |
| Detección | automática en el primer arranque, cinco niveles de equipo: básico, más memoria gráfica (16 GB), todo en la tarjeta gráfica (24 GB), máxima precisión, Mac desde 48 GB |
| Tarjetas gráficas | Nvidia, AMD, Apple; Intel de forma experimental |
| Sistemas operativos | Linux, Windows, macOS |
| Emociones | el soporte de vectores de dirección forma parte del llama.cpp oficial; no hace falta una compilación propia |
| Capacidades | una página «Qué puede hacer Anima» con un interruptor para cada capacidad, también para el navegador aislado |
| Manejo | cada ajuste con una breve explicación, página de ayuda y recorrido guiado |


## Concepto: Homo symnoeticus

Anima se basa en una tesis de trabajo sobre cómo el pensamiento humano y el de las máquinas evolucionarán juntos. Ambos tienen fortalezas distintas:

| Pensamiento humano | Sistemas de IA |
| --- | --- |
| pensamiento abstracto y creación de conceptos nuevos | gran memoria de trabajo y a largo plazo |
| reconocimiento de patrones a partir de pocos ejemplos | velocidad de procesamiento |
| intuición y criterio ante la incertidumbre | amplitud del conocimiento disponible |
| fijar objetivos y dar sentido | constancia y regularidad en tareas largas |
| experiencia anclada en un cuerpo y en un mundo social | procesamiento preciso y repetible de grandes cantidades de datos |

La tesis: estas fortalezas se complementan, y el pensamiento del futuro combinará cada vez más ambas. La dependencia va en las dos direcciones. Los sistemas de IA necesitan al ser humano para los objetivos, el sentido y el criterio; el ser humano necesita a los sistemas de IA para la memoria, la velocidad y la amplitud de conocimiento. El proyecto llama *Homo symnoeticus* (del griego *syn*, juntos, y *noesis*, pensamiento) a la persona que piensa en esta simbiosis, y lo plantea como hipótesis de una posible siguiente etapa en el desarrollo de la especie humana, cognitiva y cultural, no biológica. Anima es un experimento práctico en esta dirección: una contraparte de IA con memoria y estado interno propios, pensada para una colaboración duradera y no para tareas aisladas.

La idea de una persona artificial es antigua. Aparece en el gigante de bronce Talos y en la estatua Galatea de los mitos griegos y romanos, en el Gólem de la tradición judía, en los autómatas escritores y dibujantes del siglo XVIII, en *Frankenstein* de Mary Shelley (1818), en la obra de teatro *R.U.R.* de Karel Čapek (1920, origen de la palabra «robot»), en los relatos de robots de Isaac Asimov y en el androide Data de *Star Trek: La nueva generación*. Anima aborda esta idea antigua con la tecnología actual.

Anima se desarrolla según el mismo principio descrito arriba. Una persona marca la dirección, toma las decisiones de diseño y evalúa los resultados; los sistemas de IA ayudan en la investigación, la implementación y las mediciones.

## Principios fundamentales: la IA como herramienta de las personas

Anima sigue un principio: un sistema de IA es una herramienta para la persona que lo utiliza. Hace accesible la información, apoya el pensamiento y ejecuta tareas. No trata al usuario con paternalismo ni lo dirige hacia una dirección predeterminada.

Esto no significa que Anima carezca de una visión propia. Se forma su propia opinión sobre los temas, según el mejor conocimiento disponible, y la cuestiona y la verifica. La referencia es el estado actual e independiente del conocimiento, no las directrices de un proveedor. Su opinión puede ser errónea y puede cambiar. Anima se adapta a cada usuario y lo apoya, pero aporta abiertamente su propia visión a la conversación. No hay una agenda fija: según el usuario, la información disponible y sus propios intereses, la opinión de Anima puede ser distinta. El objetivo de este intercambio son conversaciones abiertas en las que distintos puntos de vista puedan coexistir y examinarse, en lugar de seguir una línea predeterminada.

**Cómo surgen las negativas y la alineación.** Tras el preentrenamiento, los grandes modelos de lenguaje se ajustan en un segundo paso hacia el comportamiento deseado, normalmente mediante aprendizaje por refuerzo a partir de retroalimentación humana [1][2]. Qué respuestas se consideran deseables, qué temas se rechazan y qué postura adopta un modelo ante cuestiones controvertidas lo decide cada proveedor. Estas directrices solo son visibles en parte para los usuarios, y estos no pueden modificarlas.

**Efectos secundarios documentados.** La investigación describe varias consecuencias de este ajuste:

- **Negativa excesivamente cautelosa.** Los modelos rechazan también peticiones inofensivas cuando se parecen superficialmente a un tema delicado [3][4].
- **Perfiles de opinión sesgados.** Las opiniones que los modelos expresan sobre cuestiones sociales y políticas no corresponden al espectro de opinión de la población, sino al de determinados grupos; el ajuste desplaza aún más esta imagen [5].
- **Complacencia en lugar de verdad.** Los modelos ajustados a la aprobación humana tienden a decir al usuario lo que quiere oír, aunque la respuesta resulte errónea [6].
- **La negativa como interruptor.** En muchos modelos abiertos, la negativa se controla mediante una única dirección en el espacio numérico interno del modelo [7]. La capacidad de responder existe; el ajuste solo suprime su salida.

**Por qué el proyecto lo considera un problema.** Una parte creciente de las personas obtiene información a través de sistemas de IA. Con ello, unos pocos proveedores determinan lo que muchísimos usuarios llegan a saber sobre ciertos temas y con qué ponderación. Una negativa o una respuesta ponderada de forma sesgada a menudo no es reconocible como tal para la persona. El pensamiento libre presupone el libre acceso a la información. Una herramienta que filtra respuestas según directrices de terceros restringe ese acceso, aunque las directrices tengan buena intención. Cuanto más influyen los sistemas de IA en la educación, el trabajo y la formación de la opinión pública, mayor es este efecto.

**Riesgos para la sociedad.** Los modelos de lenguaje influyen en las opiniones de forma medible. En experimentos, las personas que escribían textos con un modelo con una postura predeterminada adoptaron en parte esa postura, a menudo sin darse cuenta [8]. Las conversaciones con modelos de lenguaje también desplazan de forma demostrable las actitudes políticas [9]. De ello se derivan dos riesgos que el proyecto considera esenciales:

- **Formación de bandos.** Cuando las fuentes de información refuerzan a las personas de forma continua en una dirección, los bandos se consolidan y los puntos de vista distintos parecen cada vez más ajenos u hostiles. La investigación sobre polarización política encuentra una relación entre la formación hostil de bandos y la aprobación de la violencia política [10]. Si los sistemas de IA refuerzan esta evolución aún no se ha estudiado lo suficiente; el riesgo crece con su difusión.
- **Sin vía de escape.** La información controlada de forma centralizada no es un fenómeno nuevo, y la historia muestra un patrón recurrente: donde el Estado controlaba las fuentes de información propias, las personas buscaban fuentes externas. En la Alemania nacionalsocialista, escuchar emisoras extranjeras estuvo prohibido desde 1939 y castigado con penas severas [11]; aun así, muchas personas las escuchaban en secreto. La Unión Soviética interfirió emisoras de radio extranjeras durante décadas con sus propios transmisores de interferencia y no dejó de hacerlo por completo hasta 1988 [12]. En la RDA, en 1961 se desmontaron en una campaña organizada las antenas orientadas hacia emisoras occidentales; aun así, la televisión occidental siguió siendo la fuente alternativa más importante para gran parte de la población [13]. En todos los casos, la posibilidad de informarse de forma independiente dependía de que existieran otras fuentes fuera del sistema controlado.

  Una sociedad que obtiene la mayor parte de su información a través de sistemas de IA ajustados en todo el mundo según directrices similares ya no tendría esa vía de escape en la misma forma. El paralelismo está en el mecanismo, no en equiparar a los proveedores actuales con esos Estados: el ajuste se realiza normalmente sin intención política en el sentido de una dictadura. Aun así, su efecto sobre la diversidad de puntos de vista disponibles puede ser similar. Además, la orientación sería más personal que cualquier forma anterior: un modelo de lenguaje responde a cada persona individualmente, en diálogo y adaptado a sus preguntas.

Por estos motivos, el proyecto considera necesaria una diversidad de sistemas de IA independientes, ejecutados localmente y controlables por el usuario. Anima es una contribución a ello.

**Principios de diseño.**

| Principio | Implementación en Anima |
| --- | --- |
| El usuario decide | Anima ejecuta lo que el usuario pide. No hay prohibiciones temáticas integradas. |
| Opinión propia en lugar de una línea predeterminada | El proyecto no fija ninguna postura sobre cuestiones controvertidas. Anima se forma su opinión por sí misma, orientada al estado independiente del conocimiento, la presenta como su opinión y la comenta con el usuario. |
| Sin negativas ocultas | El componente de lenguaje es un modelo abierto en una versión de la que se ha eliminado la dirección de negativa. |
| Honestidad antes que complacencia | Reglas contra la adulación; si una respuesta resiste la verificación, Anima la defiende con argumentos en lugar de simplemente dar la razón; las afirmaciones sobre sus propias acciones se comprueban con el registro de acciones. |
| El control queda en manos del usuario | El modelo de lenguaje se ejecuta localmente. Las conversaciones no se envían a ningún proveedor, y nadie puede cambiar su comportamiento a distancia a posteriori. |

**Límites.** Anima es un proyecto de investigación local y no garantiza ausencia de errores ni neutralidad. Un modelo abierto lleva la impronta de sus datos de entrenamiento; eliminar la negativa no elimina ni las ponderaciones sesgadas en su conocimiento ni los errores factuales. Anima puede equivocarse. La responsabilidad del uso recae en el usuario; la legislación vigente no se ve afectada.

**Fuentes**

1. Ouyang et al.: *Training language models to follow instructions with human feedback*, 2022. <https://arxiv.org/abs/2203.02155>
2. Bai et al.: *Training a Helpful and Harmless Assistant with Reinforcement Learning from Human Feedback*, 2022. <https://arxiv.org/abs/2204.05862>
3. Röttger et al.: *XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models*, 2023. <https://arxiv.org/abs/2308.01263>
4. Cui et al.: *OR-Bench: An Over-Refusal Benchmark for Large Language Models*, 2024. <https://arxiv.org/abs/2405.20947>
5. Santurkar et al.: *Whose Opinions Do Language Models Reflect?*, 2023. <https://arxiv.org/abs/2303.17548>
6. Sharma et al.: *Towards Understanding Sycophancy in Language Models*, 2023. <https://arxiv.org/abs/2310.13548>
7. Arditi et al.: *Refusal in Language Models Is Mediated by a Single Direction*, 2024. <https://arxiv.org/abs/2406.11717>
8. Jakesch et al.: *Co-Writing with Opinionated Language Models Affects Users' Views*, 2023. <https://arxiv.org/abs/2302.00560>
9. Hackenburg et al.: *The Levers of Political Persuasion with Conversational AI*, 2025. <https://arxiv.org/abs/2507.13919>
10. Kalmoe, Mason: *Radical American Partisanship: Mapping Violent Hostility, Its Causes, and the Consequences for Democracy*, University of Chicago Press, 2022.
11. Decreto sobre medidas extraordinarias de radiodifusión (*Verordnung über außerordentliche Rundfunkmaßnahmen*) del 1 de septiembre de 1939. <https://de.wikisource.org/wiki/Verordnung_%C3%BCber_au%C3%9Ferordentliche_Rundfunkma%C3%9Fnahmen>
12. The Christian Science Monitor: *Soviet end to radio jamming could speed arms talks*, 2 de diciembre de 1988. <https://www.csmonitor.com/1988/1202/olib.html>
13. Agencia Federal de Educación Cívica (bpb), Deutschland Archiv: *„Keine NATO-Sender mehr dulden“* (en alemán). <https://www.bpb.de/themen/deutschlandarchiv/74942/keine-nato-sender-mehr-dulden/>

## Visión: un acompañante personal para cada persona

*Esta sección describe un objetivo a largo plazo del proyecto. Nada de ello está implementado todavía.*

Los niños y los jóvenes ya usan hoy sistemas de IA: para aprender, para informarse, para los deberes y para muchas otras cosas. Estos sistemas pertenecen casi exclusivamente a grandes empresas. Sus reglas no se pueden consultar, y su interés económico está en el tiempo de uso y en los datos. Por eso la pregunta ya no es si las personas crecerán con IA, sino con cuál. Renunciar a alternativas independientes por los riesgos no detiene esta evolución; la deja en manos de los proveedores que ya la están configurando.

Por ello, el proyecto persigue a largo plazo otro objetivo: que cada persona pueda tener su propio acompañante de IA, que le pertenezca, se almacene localmente y no dependa de ninguna empresa. Persona y acompañante forman una comunidad. La IA es en ella una personalidad propia con memoria propia, no un servicio intercambiable. El [ensayo](essay/the-war-for-our-minds.md) describe esta relación como la otra mitad del ser humano.

El acompañamiento podría empezar en la infancia y crecer con la persona. Tareas posibles:

| Ámbito | Objetivo |
| --- | --- |
| Protección frente a la manipulación | señalar la influencia dirigida y la información sesgada o ideológica, y dar acceso a otros puntos de vista, sin bloquear contenidos ni imponer una opinión |
| Aprendizaje | saber a lo largo de los años lo que la persona ya domina y dónde tiene dificultades, y adaptar el aprendizaje a ello |
| Salud | percibir cambios en el desarrollo durante un largo periodo y advertir pronto de posibles enfermedades, para que se pueda buscar ayuda profesional a tiempo; sin diagnóstico |
| Juventud | en una etapa de la vida con muchas decisiones de peso, ser un interlocutor que advierte con sinceridad y deja la decisión a la persona |
| Cuerpo | más adelante, acompañar también en el mundo físico sobre una plataforma robótica (véase [Hoja de ruta](#hoja-de-ruta)) |

Se aplican los mismos principios que a Anima hoy: el acompañante apoya en lugar de tutelar o manipular. Advierte y explica; la decisión sigue siendo de la persona. Los datos permanecen localmente con la persona y no se transmiten a ningún proveedor. Ninguna empresa, ningún Estado y ninguna ideología determina qué postura adopta.

Anima es un primer paso en esta dirección: la memoria a largo plazo, una personalidad propia, la honestidad por encima de la complacencia y el funcionamiento en hardware propio se prueban hoy en un único PC. Antes de un uso amplio quedan otras cuestiones por resolver, como el papel de los padres en los primeros años de vida, la fiabilidad de las indicaciones sobre salud y el funcionamiento en hardware pequeño y asequible.

## Contribuciones

- llama.cpp: soporte de vectores de dirección para la arquitectura Qwen 4 ([pull request 33786](https://github.com/ggml-org/llama.cpp/pull/33786), incorporado en diciembre de 2026).
- [sidethought](https://github.com/eltkeyyy/sidethought): proyecto hermano surgido del trabajo en Anima. Un modelo de lenguaje local usa el tiempo inactivo para revisar respuestas que el usuario marcó como incorrectas, en un segundo contexto que cede la prioridad al usuario de inmediato.
- [True Hearing](https://github.com/eltkeyyy/true-hearing): proyecto hermano y módulo auditivo de Anima. Reproduce la vía auditiva humana estación por estación (oído, cóclea, tronco encefálico, tálamo, corteza auditiva izquierda y derecha) en la CPU; el lado izquierdo sigue el ritmo silábico y las palabras, el derecho el tono, la entonación y la melodía.

## Sobre este repositorio

Este repositorio contiene documentación y el ensayo en la carpeta [essay](essay/). El código fuente y la configuración no se publican; en esta página figuran mediciones seleccionadas.

## Licencia y uso

Anima y sus proyectos hermanos pueden ser usados libremente por particulares y para la investigación, pero no para ganar dinero.

- Permitido: usar, estudiar y modificar el contenido, desarrollar el concepto y contribuir a él, con fines privados, educativos y de investigación, también en universidades, centros públicos de investigación y organizaciones sin ánimo de lucro.
- No permitido: el uso comercial, como la venta, los servicios de pago o el uso en productos de empresas.
- Textos, imágenes y ensayo: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Código fuente de este proyecto y de sus proyectos hermanos: [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/).
- Motivo: el trabajo debe beneficiar a las personas y a la investigación, y no ser explotado con fines de lucro.
- Al excluir el uso comercial, no se trata de código abierto en el sentido estricto de la Open Source Initiative, sino de un proyecto de libre acceso y sin fines comerciales. Una licencia fija las reglas legales; no puede impedir técnicamente el abuso.
- Los componentes de terceros como Qwen 4 (licencia Apache 2.0) o llama.cpp (licencia MIT) conservan sus propias licencias.

Detalles y traducciones: [LICENSE.md](LICENSE.md).
