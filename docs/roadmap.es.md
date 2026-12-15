# Hoja de ruta

[English](roadmap.md) · [Deutsch](roadmap.de.md) · **Español** · [Français](roadmap.fr.md) · [Русский](roadmap.ru.md) · [Volver al README](../README.es.md)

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

**Planificado: soñar en la reconstrucción**

Investigado el 15 dic 2026, aún no construido. El banco de pruebas solo tiene por ahora la repetición en el sueño profundo; el sistema actual tiene un paso de sueño sencillo que reevalúa experiencias con carga emocional y las guarda con el origen «sueño», nunca como hecho. El plan sigue los dos tipos de procesamiento nocturno del cerebro: el sueño profundo repite y consolida, el sueño REM recombina, ensaya y suaviza las emociones.

| Componente | Modelo en el cerebro | Plan |
| --- | --- | --- |
| Conmutador de fases del sueño | protuberancia (pons) del tronco encefálico | ciclos de 90 minutos, la proporción de sueño REM crece hacia la mañana; señal de alarma apagada, comprobación lógica atenuada, todas las acciones bloqueadas (sin herramientas, sin mensajes) |
| Generador de sueños | hipocampo y corteza en el sueño REM | fragmentos de experiencias recientes y antiguas se combinan en una escena que pasa por todos los componentes; la intensidad emocional baja y el contenido se mantiene; se ensayan situaciones raras y difíciles; solo aprenden los componentes pequeños y siempre mezclado con recuerdos reales; los sueños nunca se guardan como hechos, la mayoría se olvida |
| Espacio para imágenes | corteza visual, estimulada desde el tronco encefálico en el sueño REM | un espacio para códigos de imagen que de día llena la cámara y de noche el sueño, por la misma vía; los recuerdos guardan códigos cortos en lugar de imágenes de cámara |
| Protección contra pesadillas | añadido propio | si una emoción no disminuye en tres noches, el sueño ensaya un desenlace mejor |

Evaluación: primero en modo sombra (calcula sin efecto), luego comparación en situaciones raras y en la resonancia emocional por la mañana.

Pequeño ensayo previo, no una medición en Anima: red de juguete con dígitos manuscritos de 8×8 píxeles, 20 ejecuciones, el mismo número de pasos de aprendizaje por noche. Imágenes de sueño recombinadas y parcialmente tapadas en lugar de la simple repetición elevaron el reconocimiento de una clase rara del 53 % al 62–65 % y el de imágenes medio tapadas del 46 % al 58 %; la precisión global apenas cambió (del 83 % al 84 %). Los sueños sin recuerdos reales mezclados redujeron la precisión global.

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
