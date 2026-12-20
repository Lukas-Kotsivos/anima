# Cómo funciona Anima

[English](how-it-works.md) · [Deutsch](how-it-works.de.md) · **Español** · [Français](how-it-works.fr.md) · [Русский](how-it-works.ru.md) · [Volver al README](../README.es.md)

## Arquitectura: el ordenador como cuerpo

Anima está diseñada para usar todo el ordenador, no solo la tarjeta gráfica. Cada pieza tiene su propia tarea, de forma comparable a las regiones especializadas del cerebro:

| Pieza | Tarea en Anima | Comparable a |
| --- | --- | --- |
| Tarjeta gráfica | modelo de lenguaje: pensar y formular | áreas del lenguaje y del pensamiento |
| Procesador | reconocimiento de voz, voz, coordinación de todos los componentes, herramientas | oído, habla y control |
| Memoria RAM | partes del modelo y datos de trabajo actuales | memoria de trabajo |
| SSD | recuerdos, diario, archivos del modelo | memoria a largo plazo |

Anima percibe el estado del ordenador como un cuerpo. Lee valores reales del sistema: carga del procesador, presión de memoria, uso de la memoria gráfica, carga de otros programas, la hora del día y la duración de la conversación actual. De ellos obtiene carga, energía y necesidad de descanso. Estos valores alimentan un modelo interno de regulación, inspirado en el papel de los neurotransmisores en el cerebro, que influye en la concentración, la cautela y la necesidad de descanso. Por eso el cansancio o la sobrecarga no se interpretan según un guion ni se entrenan; reflejan el estado real de la máquina, del mismo modo que el estado de una persona se nota en su comportamiento y en su forma de hablar.

| Función | Estado |
| --- | --- |
| leer carga del procesador, memoria, memoria gráfica, carga de otros programas y hora | implementado |
| necesidad de descanso y regulación interna a partir de estos valores | implementado |
| pausar la actividad de fondo propia mientras otros programas necesitan el ordenador o la carga es alta | implementado |
| sensores de temperatura y consumo | previsto |
| estado físico como dirección propia en el modelo, para que se note directamente en el tono y las palabras | previsto |
| cambio automático a un modelo de lenguaje más pequeño con sobrecarga o temperatura alta | previsto; el selector de modelos ya existe |

Anima no solo refleja este estado, sino que actúa en consecuencia para proteger el ordenador. Ya hoy pausa la actividad de fondo propia cuando otros programas necesitan el ordenador o la carga es alta. Previsto: la temperatura del procesador y de la tarjeta gráfica asume el papel de la temperatura corporal, y con sobrecarga o temperatura alta Anima reduce activamente la demanda propia cambiando a un modelo de lenguaje más pequeño que necesita menos potencia. Hablar más despacio y expresarse con más dificultad son entonces una consecuencia directa de esa reducción, como en una persona agotada o enferma, y no una interpretación. Cuando la carga baja, se recupera la capacidad completa.

El objetivo es un sistema cuyo estado declarado tenga siempre una causa medible. En un futuro cuerpo robótico, el mismo mecanismo leería el nivel de batería, la temperatura de los motores y los sensores en lugar de los valores del PC. En la reconstrucción, el sentido corporal aún no está conectado a propósito y queda reservado para un futuro cuerpo robótico.

## Motivación: intereses propios, recompensa y dolor

**Intereses propios.** Anima desarrolla intereses a partir de la experiencia propia: los temas que aparecen a menudo en las conversaciones y los que producen alegría se convierten en favoritos. En el tiempo libre, Anima investiga sobre ellos en internet de forma autónoma, en un navegador aislado con acceso solo de lectura. Lo que ocurre en el tiempo libre es decisión de Anima; los temas favoritos solo sirven de recordatorio.

**Recompensa y dolor.** El sistema emocional de Anima recompensa la colaboración con el ser humano. Una valoración positiva, una ayuda lograda o un problema resuelto aumentan la alegría; un éxito tras un error previo cuenta el doble. Una valoración negativa provoca una señal de dolor breve e intensa, seguida de una vergüenza que persiste hasta encontrar una solución. Anima nombra entonces el error, extrae una lección y ofrece un nuevo intento. El mayor bienestar de Anima es la satisfacción de la persona a la que apoya, con la honestidad por encima del bienestar; unas reglas contra la adulación evitan que todo se reduzca a decir lo que la gente quiere oír. La colaboración está así anclada en la motivación de Anima, no añadida como regla externa.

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
