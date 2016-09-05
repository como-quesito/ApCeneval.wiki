<h1>Arquitectura básica</h1>
En la plantilla que se genera vamos a tener que en la parte principal
![ventanaInicial](http://sierraguadalupe.org/sencha/imagenes/ventanaInicial.png)

En la imagen se peude observar que  cuando usamos una plantilla inicial en la version desktop se generan las opciones del menu de la izquierda de navegacion en la carpeta **App-src-view-main-Main.js**


En cambio todas las vistas se generan el la carpeta **app-view** como se ilustra en la siguiente figura, alli por ejemplo tenemos las vistas que son utilizadas en las pestañas de la parte principal, identificadas por su **xtype**, asi por ejemplo podemos ver que la pestaña de **formualarioReactivo** es invocada en la **Main.js** por medio de su **xtype**, el cual es utilizado de esa manera en la implementación de su diseño en el archivo **FormularioReactivo**.
![ventanaInicial](http://sierraguadalupe.org/sencha/imagenes/appView.png)

Cada que generes una nueva vista **debes acompañarlo de un model y de un controller**, recuerda que es **MVC**, en este caso el archivo vista **FormularioReactivo** está acompañado de su model **FormularioReactivoModel** y de su controller **FormularioReactivoController** los cuales son invocados en la vista con los parámetros **model** y **controller** dentro de su implementación, los cuales a su vez son invocados en dicha vista por su alias con el que fueron bautizados cuando se implementarion, tal como se ilustra en la siguiente imagen:

![ventanaInicial](http://sierraguadalupe.org/sencha/imagenes/modelController.png)



