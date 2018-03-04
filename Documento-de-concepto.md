# Feel Music

## Equipo

El equipo encargado del desarrollo de FeelMusic es el _**Grupo 2**_, formado por:

* Juan Manuel Carrera
* José Miguel Sarasola
* Michael Tomé
* Edgar Escobar


## Motivación
¿A quién no le gusta la música?  A todo el mundo, en mayor o menor medida, ya sea un género u otro: _jazz, pop, rap, hip hop, rock, soul…_; nos gusta la música. Es más, aunque tengamos ciertas preferencias, en lo que a gustos musicales se refiere, es muy probable que en más de una ocasión nos hayamos sentido atraídos por ritmos desconocidos, que nunca antes habíamos escuchado.

A quién no le ha pasado alguna vez, que con escuchar un par de notas musicales, haya sido capaz de recordar situaciones pasadas olvidadas. Situaciones capaces de sacar una sonrisa o evocar un recuerdo tan triste, que te remueva por dentro y te acongoje. Ambos recuerdos son muy diferentes, pero tienen algo en común, son capaces de emocionarte. La música, es capaz de jugar con tus emociones. Este es el poder de la música.

Entonces pensamos, ¿por qué no jugar nosotros con la música y hacerla nuestra?. Y, con esta premisa en mente, tuvimos claro nuestra parte multimedia a explotar, pero aún nos faltaba algo. Como ingenieros y tecnólogos, necesitábamos algo más que componer melodías desde la pantalla del ordenador, nos faltaba esa parte disruptora capaz de transformar una idea monótona y aburrida en un reto novedoso y divertido. De aquí surgió nuestra idea o, más bien, la pregunta que dio paso a nuestra motivación.

¿Por qué no sentir la música?

## Descripción

### Descripción general

FeelMusic es una forma perfecta de adentrarte en el mundo de  la música y ser tú mismo, con el movimiento de tu cuerpo, el compositor de tus propias canciones. Esta app móvil es la mejor manera de divertirse mientras creamos nuestras melodías simplemente con un dispositivo móvil, pasión e imaginación. ¡Así que empieza a jugar y siente la música como nunca antes lo habías hecho!

### Descripción específica

El objetivo del proyecto es planificar, prototipar, diseñar e implementar la aplicación móvil encargada de producir sonidos en base al movimiento del dispositivo móvil.

Para ello, la aplicación creará una retícula musical virtual, dividiendo el área alrededor del usuario en distintas celdas, mapeando en cada una de ellas un instrumento musical.

Cuando el usuario realice un movimiento con su smartphone, utilizando la información que generan los sensores del dispositivo móvil, se detectará el tipo de movimiento y la posición actual sobre la retícula virtual, reproduciendo el sonido correspondiente.

El MVP de la aplicación se basará en un prototipo con una retícula musical de cuatro posiciones, con la que se harán pruebas de concepto y rendimiento para evaluar el funcionamiento de la app, tanto en el procesado de datos como en la gestión de los sonidos,  en distintos dispositivos. Según los resultados obtenidos, se podría valorar la utilización de una segunda app en un dispositivo con mayor capacidad de cómputo, que sería el encargado del procesamiento de los datos y la gestión multimedia.

Un vez desarrollado el MVP, se evaluarán los siguientes pasos y mejoras a seguir en la aplicación. Algunas de ellas podrían ser:

* Diseño de la interfaz.
* Creación de retículas más complejas.
* Customización de los sonidos asociados a los lugares de la retícula.
* Inclusión de sonidos personalizados y propios del usuario en la retícula, mediante grabación de audio o adición de pista de audio.
* Creación de una segunda aplicación para añadir características más complejas como modificar los sonidos en tiempo real.
* Utilización de gestos para hacer diferentes acciones sobre una misma posición de la retícula y, por lo tanto, sobre un mismo sonido. Por ejemplo, al girar el móvil a izquierda o derecha, disminuir o aumentar el tempo del sonido, respectivamente.

### Tecnologías

En el apartado de tecnologías, crearemos la aplicación móvil, para Android e iOS, empleando React Native. **React Native** es un framework desarrollado por Facebook, que nos va a permitir crear una aplicación móvil nativa utilizando JavaScript y React y, hacer uso de componentes y hardware nativo del dispositivo como los sensores o sistema de audio.

En caso de obtener un rendimiento bajo o, llegados a cierto punto, querer añadir funcionalidad más compleja, que requiera de una mayor capacidad de cómputo, se plantea la opción de utilizar **Node.js** para crear una aplicación en un dispositivo con las características necesarias, que hará las veces de servidor y gestor de música, recibiendo y procesando los datos de los sensores del dispositivo móvil.

## Referencias

* Recursos musicales:
    * [SampleSwap](http://sampleswap.org/)
    * [DL SOUNDS](https://www.dl-sounds.com/)
    * [musicradar](https://www.musicradar.com/news/tech/free-music-samples-download-loops-hits-and-multis-627820)

* Usos similares y motivacionales:
    * [Wikipedia - Theremín](https://es.wikipedia.org/wiki/Therem%C3%ADn)
    * [GyroSynth](https://itunes.apple.com/us/app/gyrosynth/id386527164?mt=8)

* Procesamiento de datos del giroscopio:
    * [Detección de movimientos de cabeza utilizando acelerómetro y giroscopio, mediante índice de correlación de Pearson, David Octavio Roa Rico, 2016](http://bit.ly/2FbGgTn)
    * [Acelerómetro, José Francisco Bravo Sánchez y Pedro Fernández Bosch, 2015](http://bit.ly/2oJPdgs)

