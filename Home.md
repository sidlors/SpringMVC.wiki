###Welcome to the SpringMVC wiki!

Spring tiene sus propios módulos que conforman un framework para el desarrollo de aplicaciones Java basadas en web, Este framework sigue el patrón de diseño MVC. A este conjunto de módulos se le conoce con el nombre de Spring MVC.

En esta serie de tutoriales aprenderemos a usar Spring MVC. En este primer tutorial aprenderemos cómo configurar el framework de dos formas, una a través de archivos de configuración en XML y otra a través de código Java y haremos el respectivo Hola Mundo.

Al igual que Struts 2, Spring MVC es un framework de capa de presentación, basado o dirigido por peticiones. Esto quiere decir que los programadores estructuramos el diseño de la aplicación web en términos de métodos que manejan peticiones HTTP individuales.

El framework define una serie de interfaces que siguen el patrón de diseño Strategy para todas las responsabilidades que deben ser manejadas por el framework. El objetivo de cada interface es ser simple y clara, para que sea fácil para los usuarios de Spring MVC (o sea, nosotros) crear nuestras propias implementaciones.

La pieza central de Spring MVC es un componente llamado el "DispatcherServlet", el cual sigue el patrón de diseño front controller, este envía las peticiones a los componentes designados para manejarlas.


Las interfaces más importantes definidas por Spring MVC son:

* Controller: Se encuentra entre el Modelo y la Vista, maneja las peticiones que entran y redirige a las respuestas apropiadas. Estos serán los componentes que estaremos programando para manejar las peticiones.
* HandlerAdapter: Es quien realiza en realidad la invocación del manejador de la petición (el DispatcherServlet delega esa tarea a este componente), esto incluye inyectar los parámetros adecuados usando reflexión.
* HandlerInterceptor: Intercepta las peticiones de entrada. Es comparable, pero no igual, a los filtros en el API de Servlets.
* HandlerMapping: Selecciona objetos que manejan las peticiones de entrada basado en cualquier atributo o condición interna o externa a esos atributos.
* LocaleResolver: Resuelve y opcionalmente guarda el Locale de un usuario individual.
* MultipartResolver: Facilita trabajar con la carga de archivos, envolviendo las peticiones de entrada.
* View: Responsable de regresar una respuesta al cliente. Algunas peticiones pueden ir directo a la vista sin pasar por el modelo.
* ViewResolver: Selecciona una vista basado en un nombre lógico para la vista.


Cada una de las interfaces anteriores tiene una responsabilidad importante dentro del framework, y la abstracción ofrecida por estas interfaces permite tener variaciones en sus implementaciones. Obviamente Spring MVC contiene implementaciones de casi todas estas interfaces (digo casi todas porque nosotros debemos construir nuestros propios Controllers), las cuales están construidas sobre el API de Servlets. Sin embargo, los desarrolladores somos libres de escribir nuestras propias implementaciones.

Un principio clave en Spring MVC es el principio de diseño "Abierto / Cerrado" o, por su nombre en inglés, "Open for extension, closed for modification". Algunos métodos en las clases core de Spring MVC están marcados como final para que los desarrolladores no podamos sobre-escribirlos y proporcionar nuestro propio comportamiento, de esta forma el framework garantiza que su comportamiento básico no puede ser modificado.

Antes de comenzar con el ejemplo hablaremos un poco más del "DispatcherServlet" que, como dijimos hace un instante, es la pieza central de Spring MVC. Spring MVC está, como muchos otros frameworks orientado a peticiones, diseñado alrededor de un Servlet central que despacha las peticiones a los controladores y ofrece otra funcionalidad que facilita el desarrollo de aplicaciones web. Sin embargo, el "DispatcherServlet" hace más que sólo eso, se encuentra completamente integrado con el contenedor de IoC de Spring, lo cual nos permite usar el resto de características de Spring.

El flujo del procesamiento de peticiones del "DispatcherServlet" se ilustra en el siguiente diagrama.

![](http://3.bp.blogspot.com/-zm6VAsNrcWE/Vns3P3IM3HI/AAAAAAAACAg/WsDin3AMOHA/s400/S6_17.png)

1. El cliente hace una petición a la aplicación web, esta petición llega al DispatcherServlet.
1. El DispatcherServlet determina qué componente debe atender la petición y la envía a este.
1. El Controller implementa la lógica específica para responder la petición, para lo que puede hacer uso de cualquier recurso que esté al alcance de cualquier aplicación Java (incluyendo conexiones con servicios web o con base de datos).
1. Una vez que el Controller termina su proceso, regresa la petición al DispatcherServlet, estableciendo los datos adecuados del modelo e indicando el nombre lógico de la vista que debe regresarse al cliente y un modelo lleno con los nombres y valores de los atributos que se usarán para generar la vista final.
1. En base al nombre lógico regresado por el Controller, el DispatcherServlet usa un ViewResolver para determinar qué recurso debe utilizar para generar la vista final que se mostrará al usuario, este recurso puede ser una JSP, una página HTML, un template de Velocity, un archivo de Excel, un PDF, etc.
1. El DispatcherServlet obtiene la vista que será regresada al cliente.
1. El DispatcherServlet finalmente regresa la vista adecuada al cliente.

Como vemos, a partir del paso 5 decimos que debemos indicar qué componente y de qué forma se resolverá la vista (en este caso una página) debe regresarse en respuesta a la petición que haya hecho el usuario. Para esto Spring tiene un componente llamado "ViewResolver", el cual (como su nombre lo indica) se encarga de, en base a un nombre lógico, identificar el recurso (o página) al cual se está haciendo referencia. 

La resolución de vistas en Spring es extremadamente flexible. Un Controller es típicamente responsable de preparar el modelo con datos y seleccionar el nombre de la vista que será regresada al usuario, sin embargo también podría escribir la respuesta directamente en el stream de respuesta (esto lo veremos en un tutorial posterior). La resolución del nombre de la vista es altamente configurable y se puede integrar con representación basada en tecnologías de templates como JSP, Velocity y Freemarker, o generar directamente XML, JSON, Atom, y muchos otros tipos de contenido.

Spring MVC tiene varias implementaciones de ViewResolver, como las que se muestran a continuación:


|ViewResolver|Descripción|
|---|---|
| AbstractCachingViewResolver  | Es un ViewResolver abstracto que coloca vistas en caché. Algunas veces las vistas necesitan cierta preparación antes de que puedan ser usadas; extendiendo esta clase proporciona ese caché.  |
|  XmlViewResolver | Implementción de ViewResolver que acepta un archivo de configuración en XML con los mismos DTDs que los bean factories de Spring. El archivo de configuración por default es "/WEB-INF/views.xml"  |
| ResourceBundleViewResolver  | 	Implementación de ViewResolver que usa definiciones de beans en un ResourceBundle, especificado por el nombre base del bundle. Tipicamente definimos el bundle en un archivo de propiedades, localizado en el classpath. El nombre por default es "views.properties"  |
| UrlBasedViewResolver|	Implementación simple de ViewResolver que realiza la resolución directa de nombres de vistas lógicas a URLs, sin una definición explícita de mapeo. Es apropiado si nuestros nombres lógicos coinciden con los nombres de los recursos de vista de forma directa, sin la necesidad de mapeos adicionales.   |
|InternalResourceViewResolver |Subclase de UrlBasedViewResolver que soporta vistas basadas en JSPs. Tiene otras subclases útiles como JstlView y TilesView.   |
| VelocityViewResolver / FreeMarkerViewResolver| Subclase de UrlBasedViewResolver soporta vistas creadas usando templates creados usando Velocity o Freemarker, respectivamente, y sublclases propias de estos.  |
| ContentNegotiatingViewResolver| Subclase de UrlBasedViewResolver soporta vistas creadas usando templates creados usando Velocity o Freemarker, respectivamente, y sublclases propias de estos.  |


Los anteriores son sólo algunos ejemplos, ya que Spring MVC tiene muchas implementaciones de ViewResolver, como por ejemplo vistas que permiten generar archivos de Excel, archivos PDF, etc.

Como ya habrán notado, el "DispatcherServlet" es una implementación del patrón de diseño "Front Controller" (esto es algo que Spring MVC comparte con muchos otros frameworks MVC). Este Servlet recibe las peticiones del usuario y dependiendo de la URL a la que vaya esta petición, el "DispatcherServlet" enviará la petición al Controller adecuado; el determinar cuál es el Controller adecuado depende de ciertas reglas, algunas de las cuales veremos a lo largo de este tutorial.

El Controller creará los objetos de modelo necesarios para la respuesta y los regresará al "DispatcherServlet", el cual nuevamente delegará la generación de la representación de la respuesta al motor de generación de vista, o "View", en base a una plantilla de la misma. 

Finalmente será el mismo "DispatcherServlet" quien regresará la respuesta al usuario.

Suficiente teoría, comencemos con el ejemplo.