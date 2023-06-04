# INTRODUCCIÓN

Bienvenido a la Wiki de nuestro proyecto, en está Wiki afrontaremos desde temas de como surgió la idea del proyecto hasta otros como problemas con los que nos hemos encontrado o curiosidades como las librerías empleadas en el proyecto.

## IDEA

La idea del proyecto en un principio era la de crear una aplicación de una tienda en la cual los usuarios podrán navegar entre los diferentes productos disponibles para su futura compra, dicho de otra forma, una **ecommerce**.

## OBJETIVOS

En un principio teníamos pensado incluir una **gran cantidad** de objetivos a cumplir en nuestra aplicación pero al final debido a diversos **problemas** que fueron surgiendo ya fuesen debidos a causas externas, derivados de nuestra falta de conocimientos o bien por falta de tiempo nos fuimos viendo obligados a reducir poco a poco los mismos. Nuestros objetivos en un principio eran los siguientes; los dividiremos en 2 secciones, los que realmente hemos incluido y los que no nos fue posible implementar:

![Catalogo](https://github.com/PachecoASIR/ProyectoTiendaV2/assets/92458106/caa3357a-a9ca-46d8-9dee-e4ff4242814a)
<sub>Vista previa del menú principal del proyecto</sub>

### IMPLEMENTADOS

De cara al **USUARIO** tenemos implementado lo siguiente:

* Catálogo con los diferentes productos sin importar si tienes cuenta o no.
* Posibilidad de crear una cuenta.
* Posibilidad de logearse una vez tengas creada dicha cuenta para comenzar a comprar productos.
* A la hora de realizar una compra posibilidad de seleccionar el método de pago.

De cara al **ADMINISTRADOR** este dispone de las siguientes posibilidades:

* Posibilidad de crear o eliminar usuarios.
* Posibilidad de crear o eliminar nuevos productos.

De cara a la **APLICACION** esta también cuenta con las siguientes características:

* **Cifrado hash** de la base de datos (en la versión actual este presenta errores de los cuales ya se está desarrollando la solución).
* **Interfaz gráfica** para la sencilla navegación a través de la aplicación por parte del usuario.

### POR IMPLEMENTAR

* Carrito de la compra para que el usuario pueda ver los artículos que va a comprar.
* Barra superior con las diferentes categorías de los productos donde al hacer clic sobre una de ellas estos productos se filtren (la barra está implementada y se podría hacer de manera arcaica creando el propio administrador una página(s) donde estén dichos productos filtrados introducidos 1 a 1 a mano).
* Buscador de productos por palabras clave.
* Posibilidad para el usuario de editar o eliminar su perfil.
* Saludo personalizado para el usuario (en desarrollo).
* A la hora de hacer una compra que el usuario pueda seleccionar direcciones/tarjetas guardadas.
* Al realizar una compra poder imprimir una factura por parte del usuario (en desarrollo).
* Despliegue en Web del proyecto (en desarrollo).

## DESARROLLO

A la hora de desarrollar nuestra aplicación se fueron siguiendo por orden, los siguientes pasos:

1. Pseudocódigo. El primer paso antes de comenzar a realizar nada fue la creación de un sencillo pseudocódigo para hacernos a la idea de todo lo que íbamos a tener que llevar a cabo.

2. El siguiente paso después de la creación de nuestro pseudocódigo fue comenzar ya con la creación del código y el primer paso para llegar a nuestro objetivo final era la forma en la que los usuarios iban a poder interactuar con nuestra aplicación la cual, no iban a poder utilizar sin tener una cuenta registrada en la base de datos y es por ello que nuestro primer paso no fue otro que, la creación del código necesario para que un usuario pudiera crearse dicha cuenta.

3. Una vez nuestros usuarios ya podían crear sus cuentas el siguiente paso no era otro que el crear una interfaz con varios productos con los que pudiesen interactuar pues, como vas a tener una tienda sin productos. A partir de aquí comenzamos con la creación de nuestro catálogo y todas sus funcionalidades que fueron surgiendo durante el desarrollo de la aplicación.

4. Una vez teníamos toda nuestra base creado, decidimos crear una v2 de nuestro proyecto donde decidimos implementar el MVC que no habíamos decidido implementar de primeras así como la corrección de una gran cantidad de pequeños errores que se produjeron en los testeos de la aplicación.


### PROBLEMAS Y SOLUCIONES

Ahora bien, una vez sabéis cual es nuestra idea y las características que presenta la aplicación así como cómo fue el desarrollo podremos pensar que porque no está todo implementado si no suena tan difícil, ante esto, la respuesta es sencilla, es imposible o prácticamente imposible crear una aplicación/programa sin que se presenten diversos problemas y esta no fue la excepción pues, surgieron diversos problemas durante el desarrollo del mismo y mientras que unos fue posible solucionarlos, otros están pendientes de su arreglo.

1. Imágenes. Porque poner imágenes fue un problema? Todo se debe al lenguaje empleado pues Java no es un lenguaje diseñado para contar con un interfaz gráfica y por ende subir las imágenes fue toda una odisea. Cuál fue la solución a este problema? Subir la primera imagen la cual fue el logo fue todo un quebradero de cabeza pues había que redimensionar la imagen y colocarla en un sitio que tuviese sentido así como colocar la misma como logo así que, para el resto de imágenes, se optó por una sencilla solución la cual fue redimensionar las imágenes mediante una aplicación externa para que al subirlas simplemente el único quebradero de cabeza fuese colocarlas en la venta.

2. Redimensionamiento. Una vez colocadas todas las imágenes e interfaces nos encontramos con un pequeño problema, al redimensionar la ventana y ponerla en pantalla completa todo se colocaba como podía y la aplicación dejaba de tener forma. Solución? Bloquear el redimensionamiento con una sencilla línea de código.

3. Cifrado Hash. Al tener la intención de subir el proyecto a la web optamos por tener un extra de seguridad y cifrar la base de datos mediante un hash, el problema? Fuimos capaces de cifrar la base de datos pero no de descifrarla. Actualmente aún estamos trabajando en su solución.

4. MVC. La implementación del MVC fue algo que dejamos para el final dado que nos parecía algo muy tedioso de hacer dada la gran cantidad de código que íbamos a tener que reconstruir. Finalmente con algo de tiempo y esfuerzo acabamos implementándolo.

5. Tiempo y conocimientos. La falta de tiempo y de conocimientos avanzados del lenguaje ha mermado en gran medida todas las ideas del proyecto y dicho problema se ha visto reflejado en el resultado final del proyecto.

### RECURSOS

Para el desarrollo del proyecto se han empleado diferentes recursos tales como diferente aplicaciones para el desarrollo del mismo o diferentes librerías de Java para ayudar en el funcionamiento del proyecto.

#### APLICACIONES

En el desarrollo se emplearon las siguientes aplicaciones:

* Visual Studio Code
* Apache NetBeans
* IntelliJ IDEA
* XAMPP
* Photoshop

#### LIBRERIAS

Para plasmar nuestro proyecto en Java fueron empleadas diferentes librerías tales como:

* java.sql.Connection
* java.sql.DriverManager
* java.sql.SQLException
* java.sql.ResultSet
* java.sql.Statement
* java.util.logging.Logger
* java.util.logging.Level
* java.awt.Image
* java.awt.Toolkit
* javax.swing.ImageIcon
* javax.swing.JOptionPane
* javax.swing.JFrame

## CONCLUSIONES

La realización de dicho proyecto nos ha ayudado a ampliar nuestros conocimiento en gran medida a pesar de que el mismo no es perfecto pues tal y como se mencionó anteriormente se han presentado graves problemas a lo largo de su desarrollo. A pesar de ello, fue un proyecto que nos ayudo a ver como es trabajar en equipo en un proyecto de estás características y a aprender a aceptar las diferentes opiniones del resto de compañeros si a la hora de tener que crear un proyecto de dichas características no se tiene una base pactada por un cliente.

## DESARROLLADORES

Autor: @PachecoASIR

Colaboradores: @FranciscoFerreiraT