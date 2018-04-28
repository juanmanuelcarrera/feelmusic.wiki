En este apartado se describen las instrucciones a aplicar en el desarrollo del proyecto, y el flujo de trabajo de a seguir para incluir nuevas características.

## Git workflow

El flujo de trabajo utilizado en el desarrollo del proyecto está basado en **Gitflow**. Este workflow nos permite un alto seguimiento de las características de nuestra aplicación, diferenciando el estado o fase en el que se encuentra cada una de ellas; y un muy buen control del versionado de las releases, permitiendo la inclusión de hotfixes para la resolución rápida de problemas en alguna release.

El funcionamiento de Gitflow es el siguiente:
 * Se crea una rama de `develop` a partir de `master`.
 * Las ramas de `release` se crean partir de una rama de `develop`.
 * Las ramas de `features` se crean a partir de la rama de `develop`.
 * Cuando una `feature` se completa se realiza un `pull request` a rama de `develop`.
 * Cuando la rama de `release` está terminada se fusiona en `develop` y `master`.
 * Si se detecta un problema en `master` se crea una rama de `hotfix` desde el `master`.
 * Una vez finalizada la revisión, se fusiona `hotfix` en `develop` y `master`.

![Gitflow](https://www.atlassian.com/dam/jcr:61ccc620-5249-4338-be66-94d563f2843c/05%20(2).svg | width=48)

## Etiquetas

Las etiquetas están agrupadas por temas y diferenciadas por colores. Esto facilita la asociación de issues por temática, simplemente, relacionando issues con etiquetas del mismo color, sin entrar en detalle en el contenido de la etiqueta.

![Platform](http://placehold.jp/20/c0d5f1/000000/100x30.png?text=Platform)

Especifican la plataforma del issue. Al trabajar sobre diferentes plataformas es necesario poder definir issues específicos para alguna de ellas.

![Problem](http://placehold.jp/20/ec414b/ffffff/100x30.png?text=Problems)

Describen problemas en el software, es conveniente utilizarlas con etiquetas de plataforma para acotar el problema lo máximo posible.

![Experience](http://placehold.jp/20/fec17a/000000/120x30.png?text=Experience)

Issues relativos a experiencia de usuario o issues de diseño de la aplicación.

![Environment](http://placehold.jp/20/f9d8c8/000000/140x30.png?text=Environment)

Descripción de la fase en la que se encuentra el issue. Nos sirve para poder mantener un control de calidad, y saber las características preparadas para incluir en producción.

![Feedback](http://placehold.jp/20/ca357c/000000/120x30.png?text=Feedback)

Precisan revisión del issue por parte del equipo o algún miembro de él.

![Improvements](http://placehold.jp/20/62bffc/000000/140x30.png?text=Improvements)

Actualizaciones sobre características o procesos funcionales, que aporta una mejora de rendimiento, calidad o automatización en el software.

![Additions](http://placehold.jp/20/63d123/000000/120x30.png?text=Additions)

Nuevas funcionalidades. Incluye tanto funcionalidades de la aplicación como cualquier documentación o proceso que se genere en el proyecto.

![Pending](http://placehold.jp/20/fbca04/000000/120x30.png?text=Pending)

Especifican issues para los que no se tiene suficiente información. Requieren especificaciones o detalles extra, o precisan de la finalización de otro issue con el que genera una relación de dependencia.

![Inactive](http://placehold.jp/20/d2dae1/000000/120x30.png?text=Inactive)

Issues que se han solucionado, no aplican o han quedado fuera del alcance de la aplicación, no es necesario realizar acciones sobre ellos, pero se mantienen en la planificación como desestimados.

### Creación de etiquetas

Cuando una nueva etiqueta sea necesaria:
* Si el tema se encuentra definido, añadir la etiqueta con una autodescripción en el campo descripción de la misma. 
* Si el tema no se encuentra definido:
  * Crear el nuevo tema y añadirlo a la lista.
  * Especificar el tema que trataran las etiquetas.
  * Añadir la etiqueta con una autodescripción en el campo descripción de la misma.

