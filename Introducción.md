<h1>Arquitectura básica</h1>
En la plantilla que se genera vamos a tener que en la parte principal
![ventanaInicial](http://sierraguadalupe.org/sencha/imagenes/ventanaInicial.png)

En la imagen se peude observar que  cuando usamos una plantilla inicial en la version desktop se generan las opciones del menu de la izquierda de navegacion en la carpeta **App-src-view-main-Main.js**


En cambio todas las vistas se generan el la carpeta **app-view** como se ilustra en la siguiente figura, alli por ejemplo tenemos las vistas que son utilizadas en las pestañas de la parte principal, identificadas por su **xtype**, asi por ejemplo podemos ver que la pestaña de **formualarioReactivo** es invocada en la **Main.js** por medio de su **xtype**, el cual es utilizado de esa manera en la implementación de su diseño en el archivo **FormularioReactivo**.
![ventanaInicial](http://sierraguadalupe.org/sencha/imagenes/appView.png)
