## Arquitectura

### Flux

### Redux

## Lenguajes
* JSX: Un lenguaje que acompaña a React, el cual es un lenguaje que permite fácilmente conectar la lógica de la aplicación con los elementos que se muestran en la vista en tiempo real.

## Frameworks

El framework base sobre el que trabajamos es React Native, un framework de desarrollo multiplataforma móvil creado por Facebook para poder crear apps para iOS y Android utilizando el mismo código base. Se ha escogido este framework porque ofrece mejor rendimiento que una aplicación web y porque seguimos teniendo acceso al código nativo de ambas plataformas en el caso de que haya que hacer algún cambio a bajo nivel. 

## Librerías

### Sonido

### Brújula

Para la brújula, se ha utilizado la librería [RNSimpleCompass](https://github.com/vnil/react-native-simple-compass), para su uso, se utiliza la única función implementada que permite recibir en grados (De 0 a 360) la situación actual. El dato se actualiza según el umbral mínimo de grados que se escoja para refrescar el valor. Es la única librería de React native que permite el acceso a la brújula

### Giroscopio y acelerómetro

Para obtener los datos de los moivimentos del teléfono y mapearlos para reproducir un sonido utilizamos [RNSensor](https://github.com/react-native-sensors/react-native-sensors), la cuál permite recoger los datos del acelerómetro y del giroscópio, aunque para la aplicación solo hemos necesitado los datos del acelerómetro.

## Gestos