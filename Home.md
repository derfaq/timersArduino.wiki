# Introducción
### ¿Qué es y para qué sirve un timer?
  Algunas definiciones:
   >A timer is a specialized type of clock for measuring time intervals.  
 Un temporizador es un tipo de reloj especializado para medir intervalos de tiempo. -[Wiki::Timer](https://en.wikipedia.org/wiki/Timer)

  >Un temporizador o minutero es un dispositivo, con frecuencia programable, que permite medir el tiempo. -[Wiki::Temporizador](https://es.wikipedia.org/wiki/Temporizador)
   
  > Sistema de control de tiempo que se utiliza para abrir o cerrar un circuito en uno o más momentos determinados, y que conectado a un dispositivo lo pone en acción; p. ej., el destinado a disparar una cámara fotográfica o a activar una carga explosiva. -[RAE/DLE::Temporizador](http://dle.rae.es/?id=ZRTumsv)

  Por lo tanto, para todo lo que tenga que ver con el tiempo y una acción asociada a él, vamos a necesitar un timer. De hecho estamos **rodeados** de timers: cuando ponemos la alarma para despertarnos, cuando ponemos a calentar la comida al microondas, cuando contamos el tiempo en un partido de basquet (de fútbol también, pero en el basquet el tiempo es pasión y profesión), etc; sí, también para disparar una cámara fotográfica o una carga explosiva (gracias RAE). 

  [![Timers y basket una buena combinación](https://img.youtube.com/vi/mE0ptkNYVRI/0.jpg)](https://www.youtube.com/watch?v=mE0ptkNYVRI)

  En **Arduino** la función mas importante que cumplen es generar las [señales PWM](https://www.arduino.cc/en/Tutorial/PWM) a través de `analogWrite()` en aquellos pines marcados con ~. Más adelante veremos en detalle por qué en esos pines y cómo, la función analogWrite, tiene muy poco de analógica.
 
---

  Medir el tiempo es, después de todo, definirlo:
  >El tiempo es una magnitud física con la que medimos la duración o separación de acontecimientos -[Wiki::Tiempo](https://es.wikipedia.org/wiki/Tiempo)
  
  Pero no nos volvamos locos, como ya nos advertía András Calamaro, el tiempo es [tremendo invento sabandija](https://youtu.be/KasCWbLUcfs).

---

### Timers en el Arduino UNO
  #### ¿Qué es Arduino?  
  A día de hoy, todavía no encuentro una definición clara de lo que es Arduino. La que más se aproxima proviene de [acá](https://www.arduino.cc/en/Hacking/HomePage), que traducida al criollo vendría a ser:
 > El hardware Arduino esta basado en los [microcontroladores AVR de Atmel](http://www.atmel.com/products/microcontrollers/avr/), en particular el Arduino UNO en el [ATmega328](http://www.atmel.com/devices/atmega328.aspx). Los sketches de Arduino son basados en C/C++, compilados con el compilador open-source [avr-gcc](http://www.avrfreaks.net/) y linkeados contra la librería open-source [AVR Libc](http://www.nongnu.org/avr-libc/). El lenguaje Arduino proviene de [Wiring](http://wiring.org.co/). El ambiente (IDE) Arduino es basado en [Processing](http://processing.org/) e incluye modificaciones hechas por Wiring.

 En esta guía, nos vamos a centrar en el Arduino UNO, pero los conceptos van a valer también para otras placas con arquitectura AVR, e incluso con otras arquitecturas.

  #### Entrando al bosque