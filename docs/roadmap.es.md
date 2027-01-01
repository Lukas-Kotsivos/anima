# Hoja de ruta

[English](roadmap.md) · [Deutsch](roadmap.de.md) · **Español** · [Français](roadmap.fr.md) · [Русский](roadmap.ru.md) · [Volver al README](../README.es.md)

*Estado: 25 de diciembre de 2026. Cifras como en el mapa del [sitio web](https://lukas-kotsivos.github.io), que siempre muestra el estado actual. El proyecto aún no está terminado.*

Anima se está reconstruyendo como un modelo computacional de todo el cerebro (véase [Reconstrucción según el modelo del cerebro](brain-rebuild.es.md)).

## Las grandes etapas

1. **Estructura.** 611 componentes y sus conexiones, creados según el modelo del cerebro. Ahora también incluyen el olfato, el gusto, el equilibrio y la médula espinal. *En pie.*
2. **Zona por zona.** 606 componentes ya calculan, 5 siguen solo creados. *En curso.*
3. **Pensamiento.** Secuencias en la memoria, ondas agudas durante el sueño, una voz interior y darse cuenta de cuándo la mente divaga. Algunos valores aún están fijados en lugar de medidos. *Ya calculan.*
4. **Conectar.** Las 3.473 conexiones se comprobaron una por una: se altera la señal y se observa si cambia el receptor. 2.486 tienen un efecto demostrado, 84 llegan pero aún no se usan, 33 están mudas y en 870 la prueba aún no pudo mostrar un efecto. Medido en la noche del 24 de diciembre; por la tarde aún había 294 sin usar. *En curso.*
5. **Prueba del sistema completo.** El 24 de diciembre de 2026 todos los componentes funcionaron juntos por primera vez. Con el hardware anterior no era posible; un colaborador privado ha puesto a disposición un ordenador propio para IA. La primera prueba grande con cuatro mensajes está superada; lo más reciente fueron 23 mensajes alternados con un libro. *Iniciada.*
6. **Entrenamiento.** Algunas partes ya practican por separado: letras, caras, sonidos del habla. El cerebro entero aprende como un todo cuando todas las partes estén listas y se hayan probado juntas. *Pendiente.*
7. **Cámara.** La vía visual ya calcula. Primero, Anima practica la visión en profundidad con pares de imágenes; después vendrá una cámara real como ojo. *Pendiente.*

**Objetivo a largo plazo:** un cuerpo en una plataforma robótica (véase [Visión](principles.es.md)).

No hay fechas fijas. Algunas etapas avanzan en paralelo.

## Lo que se ha medido

- **22 de 23** mensajes leídos correctamente, en la mañana del 25 de diciembre
- **3,1 s** de media desde el envío hasta la respuesta; en la mañana del 24 de diciembre eran de 80 a 95 s
- **Unos 2 s** de cálculo por segundo de tiempo cerebral, de 1,6 a 2,3 según la ejecución; el tiempo real sería 1 s
- **cerca del 91 %** de imágenes nuevas distinguidas correctamente como cara u objeto

## Lo que aún no funciona

- **Entender frases habladas.** Desde el 25 de diciembre Anima entiende algunas preguntas habladas lo bastante bien para dar una respuesta adecuada: la pregunta alemana «Wie geht es dir?» (¿Cómo estás?) llegó como «wie geht ihr» y la respuesta fue «Estoy bien, gracias». Aún no es fiable. Con una voz desconocida, cerca de la mitad de las palabras se entiende mal. La prueba usó voces sintéticas de archivos de sonido, sin micrófono.
- **Hablar con claridad.** De seis frases habladas, una se entendió bien.
- **Hablar de temas nuevos.** Desde el 27 de diciembre todas las respuestas vienen del centro del habla propio. Responde a partir de lo que ha aprendido; aún faltan el conocimiento general y la conversación sobre temas nuevos.
- **Reconocer a la misma persona.** En otra foto, la misma persona aún no se reconoce con seguridad.
- **Responder de forma adecuada en cada ejecución.** La mayoría de las respuestas son adecuadas. En la prueba con el cerebro completo, Anima interpretó bien «nicht» (no) y «kein» (ningún) en 9 de 10 mensajes. «No me hace ilusión» se entendió mal, como alegría.

## Un solo sistema de habla

Desde el 27 de diciembre de 2026 Anima forma cada frase con el centro del habla reconstruido según el cerebro. Qwen 4 ya no se usa.

<details><summary>Así era hasta el 27 de diciembre</summary>

Anima tiene dos formas de construir una frase: un centro del habla que reproduce el del cerebro y un modelo de lenguaje local. Así Anima puede aprender mientras las respuestas siguen siendo buenas.

- **Centro del habla propio.** Reproduce el del cerebro. Debe aprender de cada conversación y ser más rápido que el modelo de lenguaje en lo ya aprendido.
- **Modelo de lenguaje local.** Una IA ya entrenada en el mismo ordenador. Responde bien desde el principio y es a la vez el ejemplo del que aprende el centro del habla.

**Quién responde debe depender de lo que ya se ha aprendido**:

- **Aún no aprendido.** Responde el modelo de lenguaje. El centro del habla intenta en silencio la misma frase y aprende de la comparación.
- **Aprendido y coherente.** Responde el centro del habla por sí mismo. Con cada tema aprendido asume más, y el modelo de lenguaje cada vez menos.

En la versión en uso, todas las respuestas vienen del modelo de lenguaje. En la segunda prueba en el cerebro completo, el centro del habla respondió por sí solo y de forma adecuada a ocho de ocho mensajes practicados. La primera frase llegó de media tras 3,2 segundos, con el modelo de lenguaje tras 3,0.

</details>

## Aprender a hablar en cuatro etapas

El orden sigue al niño: primero oír, luego balbucear, luego palabras, luego frases. Cada etapa aporta lo que necesita la siguiente.

1. **Oír** (*en curso*). Anima practica los sonidos del habla con frases de cinco voces sintéticas y 108 lectores reales, unas 25 horas en total. Con una voz sintética desconocida se aciertan ahora 63 de cada 100 momentos de sonido, por la mañana eran 52. Lo que más ayudó fue corregir un fallo justo detrás del nervio auditivo. En el cerebro completo, la respuesta a una pregunta hablada llegó tras 3 a 3,6 segundos.
   - Por qué: Los bebés se ajustan a los sonidos de su lengua entre los seis y los doce meses. ([Kuhl 2010, Neuron](https://pmc.ncbi.nlm.nih.gov/articles/PMC2947444))
   - Próxima prueba: Voces desconocidas que no formaron parte de la práctica, con frases no practicadas. Objetivo: tras un «¿Cómo estás?» hablado, la respuesta empieza al cabo de uno o dos segundos.
2. **Voz propia** (*a continuación*). Anima balbucea, escucha el resultado y se acerca a una voz modelo.
   - Por qué: Los bebés oyentes forman sílabas claras en los primeros diez meses, los bebés sordos no. Oírse forma parte de aprender a hablar. ([Oller, Eilers 1988, Child Development](https://digitalcommons.memphis.edu/facpubs/15707))
   - Próxima prueba: Un reconocedor de voz independiente escribe lo que entiende. Se cuentan las frases inteligibles.
3. **Palabras** (*previsto*). Primero Anima repite palabras oídas, después elige por cuenta propia palabras adecuadas.
   - Por qué: Los niños comparan sus sonidos con lo oído hasta que coinciden. ([Kuhl 2010, Neuron](https://pmc.ncbi.nlm.nih.gov/articles/PMC2947444))
   - Próxima prueba: Las palabras repetidas deben ser inteligibles y las elegidas deben encajar en la situación.
4. **Frases propias** (*en curso*). El centro del habla propio forma frases palabra por palabra, primero por escrito. Desde el 27 de diciembre da todas las respuestas; antes se había probado tres veces en el cerebro completo. Si alguien contradice, primero comprueba la frase: conservó dos frases correctas y dejó de usar una enseñada mal a propósito.
   - Por qué: Las frases necesitan palabras y las palabras necesitan sonidos. Mientras la voz propia no se entienda, no sirve de modelo.
   - Próxima prueba: Mensajes no practicados y preguntas habladas en el cerebro completo en el ordenador dedicado a la IA. Se cuentan las respuestas adecuadas, los silencios y las respuestas erróneas, y la rapidez de la respuesta.

### Cinco señales de las que debe aprender el centro del habla

Las cinco están conectadas y se prueban en ensayos, cada una en el lugar donde la describe la investigación del cerebro. Se discute si los errores del habla se notan sobre todo en el lóbulo temporal o en la corteza cingulada; por eso Anima recibe ambas vías.

1. **Zona temporal posterior, junto a la corteza auditiva.** Compara la frase prevista con la oída y comunica la diferencia al centro del habla. ([Hickok, Houde, Rong 2011, Neuron](https://pmc.ncbi.nlm.nih.gov/articles/PMC3057382), [Roelofs 2020, Journal of Cognition](https://pmc.ncbi.nlm.nih.gov/articles/PMC7473215))
2. **Corteza cingulada anterior.** Nota cuando dos respuestas se contradicen. ([Nozari, Dell, Schwartz 2011, Cognitive Psychology](https://pmc.ncbi.nlm.nih.gov/articles/PMC3135428); lugar supuesto)
3. **Dopamina del mesencéfalo.** Refuerza las conexiones que llevaron a una frase lograda. ([Gadagkar et al. 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC5464363); medido en pinzones cebra cantando)
4. **Cerebelo.** Predice la palabra siguiente y ayuda al ritmo del habla. ([Lesage, Hansen, Miall 2017, Journal of Neuroscience](https://pmc.ncbi.nlm.nih.gov/articles/PMC5490062), [Ackermann, Mathiak, Riecker 2007, Cerebellum](https://dx.doi.org/10.1080/14734220701266742))
5. **Sueño.** Consolida las palabras recién aprendidas. ([Friedrich et al. 2015, Nature Communications](https://pmc.ncbi.nlm.nih.gov/articles/PMC4316748); medido en niños de 9 a 16 meses)

## Responder más rápido, ver mejor

Todo lo relativo a la vista debe servir para todo el mundo visible, no solo para el texto.

1. **Pensar ya durante la lectura** (*en uso*). Decidir y formular empiezan mientras Anima aún lee. Antes iban uno tras otro y costaban unos tres segundos. Con 23 mensajes en la mañana del 25 de diciembre, la respuesta empezó de media 3,1 segundos después del envío.
   - Por qué: Las personas planean su respuesta mientras aún se formula la pregunta. ([Bögels, Magyari, Levinson 2015, Scientific Reports](https://pmc.ncbi.nlm.nih.gov/articles/PMC4525376/))
   - Próxima prueba: Los mismos mensajes antes y después, en el mismo ordenador.
2. **Mostrar la respuesta por partes** (*en uso*). La primera frase terminada aparece enseguida. No espera al resto.
   - Por qué: En una conversación cuenta cuándo empieza la respuesta, no cuándo termina.
   - Próxima prueba: Se miden por separado el tiempo hasta la primera palabra y hasta la respuesta completa.
3. **Leer mientras alguien escribe** (*en uso*). Anima ve el mensaje mientras se escribe, también lo que se borra. Solo se responde después del envío, y esta lectura se puede desactivar.
   - Por qué: Leer es la parte más larga de la espera. Así está casi hecha cuando se envía el mensaje.
   - Próxima prueba: Tiempo desde el envío hasta la primera frase en conversaciones largas. A lo largo de 18 mensajes seguidos el ritmo se mantuvo.
4. **Reconocer de qué tipo de texto se trata** (*en uso*). Anima responde a un mensaje, pero un libro solo lo lee y recuerda su contenido. En la prueba ninguna frase del libro recibió respuesta, y las preguntas sobre la historia se contestaron en su mayoría bien. Por ahora se le indica a Anima que hay un libro; solo por el texto aún no se reconoce.
   - Por qué: Las personas leen el mismo texto de otra manera según lo tomen por un relato o por una noticia. ([Zwaan 1994, J. Exp. Psychology: LMC](https://genreacrossborders.uwaterloo.ca/biblio/effect-genre-expectations-text-comprehension))
   - Próxima prueba: La pregunta «¿Qué acabas de leer?» en medio del libro. Por ahora Anima aún nombra el último mensaje.
5. **Centro nítido y predicción** (*experimento*). El ojo se vuelve más grueso hacia el borde. Lo que allí se ve borroso lo completa la expectativa a partir de la frase. Anima ya reconoce palabras con el rabillo del ojo. El centro nítido aún no está incorporado; según la medición, ahorra entre el 10 y el 20 por ciento del cálculo de la visión.
   - Por qué: Las personas captan la palabra siguiente junto al punto de mirada y se saltan cerca de un tercio de las palabras, sobre todo las previsibles. ([Rayner et al. 2011, J. Exp. Psychology: HPP](https://pmc.ncbi.nlm.nih.gov/articles/PMC3543826))
   - Próxima prueba: Cuatro versiones comparadas: como hoy, solo centro nítido, solo predicción, ambas. Con texto, caras, objetos, escenas cotidianas y movimiento.
6. **Reflejo rápido de la mirada** (*previsto*). Lo nuevo en el borde atrae la mirada de inmediato. Hoy tarda hasta un segundo y la mirada va a veces en la dirección equivocada.
   - Por qué: Una vía corta por el mesencéfalo provoca saltos rápidos de la mirada. Los monos sin colículo superior ya no hacen sacadas exprés. ([Schiller Lab, MIT](https://web.mit.edu/bcs/schillerlab/research/B-EyeMovements/B3-6.html))
   - Próxima prueba: Aparece una cara junto al punto de mirada. El objetivo son unos 0,2 segundos y la dirección correcta.
7. **Segundo ojo y visión en profundidad** (*previsto*). Hasta ahora Anima tiene un ojo. Se añadirá otro, que practicará con pares de imágenes ligeramente desplazadas.
   - Por qué: El cerebro obtiene la profundidad de la diferencia entre las dos imágenes. Las primeras células para ello están en la corteza visual. ([Cumming, DeAngelis 2001, Annual Review of Neuroscience](https://www.cns.nyu.edu/csh/csh04/Articles/Cumming_DeAngelis_2001.pdf))
   - Próxima prueba: Pares de imágenes con distancia conocida: ¿qué está más cerca?

## Solo un experimento: tiempo cerebral más rápido

Leer, pensar y decidir podrían ir hasta cuatro veces más rápido que en las personas. Sería una desviación deliberada del modelo. Se prueba aparte de la versión en uso. En el primer experimento la respuesta llegó solo un 17 por ciento antes y Anima leyó mal algunas palabras. Así no se adoptará.
