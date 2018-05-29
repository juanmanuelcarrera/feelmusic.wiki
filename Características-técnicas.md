## Arquitectura

### Flux
Es una arquitectura para el manejo y el flujo de los datos en una aplicación web, particularmente en el Front-End. Fue ideada por Facebook y vendría a sustituir el patrón MVC.


### Redux

## Lenguajes
* JSX: Un lenguaje que acompaña a React, el cual es un lenguaje que permite fácilmente conectar la lógica de la aplicación con los elementos que se muestran en la vista en tiempo real.

## Frameworks

El framework base sobre el que trabajamos es React Native, un framework de desarrollo multiplataforma móvil creado por Facebook para poder crear apps para iOS y Android utilizando el mismo código base. Se ha escogido este framework porque ofrece mejor rendimiento que una aplicación web y porque seguimos teniendo acceso al código nativo de ambas plataformas en el caso de que haya que hacer algún cambio a bajo nivel. 

## Librerías

### Sonido

Para poder reproducir sonidos, utilizamos la librería de [React Native Sound](https://github.com/zmxv/react-native-sound), una librería que permite trabajar contra ficheros de audio de forma nativa en ambas plataformas. Las funcionalidades que incluye no son compatible al 100% entre todas las plataformas, pero si lo es para lo que se requiere por parte del proyecto, y nos permite jugar con la reproducción de sonidos para lo que queremos.

### Brújula

Para la brújula, se ha utilizado la librería [RNSimpleCompass](https://github.com/vnil/react-native-simple-compass), para su uso, se utiliza la única función implementada que permite recibir en grados (De 0 a 360) la situación actual. El dato se actualiza según el umbral mínimo de grados que se escoja para refrescar el valor. Es la única librería de React native que permite el acceso a la brújula.

## Gestos

Para obtener los datos de los moivimentos del teléfono y mapearlos para reproducir un sonido utilizamos [RNSensor](https://github.com/react-native-sensors/react-native-sensors), la cuál permite recoger los datos del acelerómetro y del giroscópio, aunque para la aplicación solo hemos necesitado los datos del acelerómetro.

## Grabación:
Para la grabación se utilizan dos librearias de react-native-audio [AudioRecorder](https://github.com/jsierles/react-native-audio) y [AudioUtils](https://github.com/jsierles/react-native-audio), y otra de react-native [PermissionAndroid](https://github.com/jsierles/react-native-audio) que se utiliza en Android para que el usuario autorice el uso del micro.


## Layout

Para poder organizar un poco la vista, dado que React Ntive no admite las clásicas etiquetas de HTMl. Para poder trabajar de forma similar a una tabla, hemos utilizado [React Native Easy Grid](https://github.com/GeekyAnts/react-native-easy-grid). Que permite separar los elementos en un Grid