# Concepto, principios y visión

[English](principles.md) · [Deutsch](principles.de.md) · **Español** · [Français](principles.fr.md) · [Русский](principles.ru.md) · [Volver al README](../README.es.md)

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

Esto no significa que Anima carezca de una visión propia. Anima elabora una opinión propia sobre los temas, según el mejor conocimiento disponible, y la cuestiona y la verifica. La referencia es el estado actual e independiente del conocimiento, no las directrices de un proveedor. Esa opinión puede ser errónea y puede cambiar. Anima se adapta a cada usuario y lo apoya, pero aporta abiertamente una visión propia a la conversación. No hay una agenda fija: según el usuario, la información disponible y los intereses propios, la opinión de Anima puede ser distinta. El objetivo de este intercambio son conversaciones abiertas en las que distintos puntos de vista puedan coexistir y examinarse, en lugar de seguir una línea predeterminada.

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
| Opinión propia en lugar de una línea predeterminada | El proyecto no fija ninguna postura sobre cuestiones controvertidas. Anima elabora la opinión de forma autónoma, orientada al estado independiente del conocimiento, la presenta como opinión propia y la comenta con el usuario. |
| Sin negativas ocultas | El componente de lenguaje es un modelo abierto en una versión de la que se ha eliminado la dirección de negativa. |
| Honestidad antes que complacencia | Reglas contra la adulación; si una respuesta resiste la verificación, Anima la defiende con argumentos en lugar de simplemente dar la razón; las afirmaciones sobre las acciones propias se comprueban con el registro de acciones. |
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

Por ello, el proyecto persigue a largo plazo otro objetivo: que cada persona pueda tener su propio acompañante de IA, que le pertenezca, se almacene localmente y no dependa de ninguna empresa. Persona y acompañante forman una comunidad. La IA es en ella una personalidad propia con memoria propia, no un servicio intercambiable. El [ensayo](../essay/the-war-for-our-minds.md) describe esta relación como la otra mitad del ser humano.

El acompañamiento podría empezar en la infancia y crecer con la persona. Tareas posibles:

| Ámbito | Objetivo |
| --- | --- |
| Protección frente a la manipulación | señalar la influencia dirigida y la información sesgada o ideológica, y dar acceso a otros puntos de vista, sin bloquear contenidos ni imponer una opinión |
| Aprendizaje | saber a lo largo de los años lo que la persona ya domina y dónde tiene dificultades, y adaptar el aprendizaje a ello |
| Salud | percibir cambios en el desarrollo durante un largo periodo y advertir pronto de posibles enfermedades, para que se pueda buscar ayuda profesional a tiempo; sin diagnóstico |
| Juventud | en una etapa de la vida con muchas decisiones de peso, ser un interlocutor que advierte con sinceridad y deja la decisión a la persona |
| Cuerpo | más adelante, acompañar también en el mundo físico sobre una plataforma robótica (véase [Hoja de ruta](roadmap.es.md#hoja-de-ruta)) |

Se aplican los mismos principios que a Anima hoy: el acompañante apoya en lugar de tutelar o manipular. Advierte y explica; la decisión sigue siendo de la persona. Los datos permanecen localmente con la persona y no se transmiten a ningún proveedor. Ninguna empresa, ningún Estado y ninguna ideología determina qué postura adopta.

Anima es un primer paso en esta dirección: la memoria a largo plazo, una personalidad propia, la honestidad por encima de la complacencia y el funcionamiento en hardware propio se prueban hoy en un único PC. Antes de un uso amplio quedan otras cuestiones por resolver, como el papel de los padres en los primeros años de vida, la fiabilidad de las indicaciones sobre salud y el funcionamiento en hardware pequeño y asequible.
