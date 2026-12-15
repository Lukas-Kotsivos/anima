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
