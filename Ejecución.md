## Android

## iOS
La app en iOS no se ha podido compilar para producción, puesto que es necesario una cuenta de desarrollador de iOS. Para ejecutar al app en un dispositivo iOS, necesitamos un dispositivo con MacOS, para poder instalar Xcode y los SDK's de iOS.

A continuación, tenemos que bajarnos el proyecto en nuestro dispositivo y compilarlo nosotros mismos con los siguientes pasos:
1. Clonamos el proyecto `git@github.com:juanmanuelcarrera/feelmusic.git`.
2. Nos situamos en la carpeta root del proyecto.
3. Ejecutamos los pasos de configuración listados en la web de [React Native](https://facebook.github.io/react-native/docs/getting-started.html), exceptuando el paso "Creating a new application".
4. Ejecutamos el comando `npm install`.
5. Para ejecutar en un simulador de iOS:
    5.1. Ejecutamos `react-native run-ios`
6. Para ejecutar en un dispositivo:
    6.1. Abrimos la carpeta `ios` dentro del proyecto y abrimos el archivo `feelmusic.xcodeproj` con Xcode.
    6.2. En la esquina superior izquierda seleccionamos nuestro dispositivo.
    6.3. Pulsamos en `feelmusic` y comprobamos el apartado `signing`. Debemos tener la app firmada.
    6.4. Pulsamos en `Run` para ejecutar la aplicación en nuestro dispositivo.

1. Dog
    1. German Shepherd
    2. Belgian Shepherd
        1. Malinois
        2. Groenendael
        3. Tervuren

