El documento del proyecto debe ser un documento que sintetice los aspectos del proyecto elegido para su desarrollo con respecto a los temas vistos en clases. 

Debe tener claramente identificados los nombres y apellidos de cada componente, grupo al que pertenecen (1, 2, o 3 mañana o tarde), curso académico, nombre del proyecto (seguir la política de nombres). Use este [[modelo de portada]] para el documento del proyecto y alójelo en su repositorio o en una página del [wiki](https://1984.lsi.us.es/wiki-egc/) de la asignatura.  

Debe ser un documento elaborado en formato [wiki]. 

Debe ser un documento presentado de manera profesional guardando la forma en los estilos y contenidos y con el máximo nivel de rigor académico y profesional.

Este curso se recomienda que el documento se aloje o bien en el [wiki de la asignatura](https://1984.lsi.us.es/wiki-egc/) o bien en el repositorio del proyecto usando para ello el lenguaje de [markdown](https://guides.github.com/features/mastering-markdown/) que ofrece github. 

Tenga en cuenta los siguientes comentarios generales: 

* Siempre diferencie claramente las secciones y subsecciones y para ello use etiquetas de encabezado como las que se disponen en los lenguajes tipo _markdown_

# Apartados del documento 

El documento del proyecto tendrá (al menos) que sintetizar los siguientes apartados:

### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve 
[Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve 
[Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve 
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración: 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 

## Resumen ejecutivo (800 palabras aproximadamente)
Este resumen ejecutivo servirá para describir de una forma general los distintos aspectos que han formado parte de nuestro proyecto para la asignatura de Evolución y Gestión de la Configuración impartida en el cuarto año de Ingeniería Informática de Software. El nombre de nuestro proyecto es Decide Zambrano. El proyecto está realizado en forma de colaboración entre dos grupos distintos, que los llamamos como dos partes: Part Zambrano 1 y Part Zambrano 2. Este documento pertenece a Part Zambrano 1.

Part Zambrano 1 está formado por seis miembros del equipo de desarrollo que aparecen en la tabla de arriba, y somos: Aurora Navas Jiménez, María Núñez Reyes, Félix Ángel Gudiel Güemes, Samuel Luis Rodríguez Maness y Álvaro Rodríguez García. Formamos parte del Grupo 1 y del Grupo 3, en específico del grupo 3 para EGC en el curso académico 2023/2024. Las coordinadoras de nuestro grupo son Aurora Navas y María Núñez, y han mantenido contacto con el equipo de desarrollo y con los coordinadores de la otra parte mediante la aplicación de Discord.

En colaboración con Part Zambrano 2, se han producido tres reuniones en formato virtual que quedan reflejadas en el Acta de Reuniones, en las cuales se describen los distintos acuerdos tomados, los participantes de estas reuniones y su fecha y duración. Estas reuniones han servido a modo de planificación, para tener clara la forma en la que se procedería con la ejecución del proyecto y que todos los miembros tuvieran una serie de pautas comunes a la hora de trabajar.

El proyecto en el que hemos trabajado se basa en la plataforma de voto electrónica segura llamada Decide, que cumple con el anonimato y secreto tanto del voto como del usuario. Decide a su vez es un proyecto orientado a la educación, por lo que es eficiente y relativamente simple trabajar y aprender a partir de ella. Existen varias carencias para permitir una buena comprensión de su código y también una que sea extensible de muchas maneras. 

Nuestro proyecto, Decide Zambrano, hace uso de estas características para implementar manualmente una serie de funcionalidades y avances a la plataforma de voto electrónico. Nuestro objetivo es aprender a manejar el programar y a agregar nuevas funcionalidades y también, incluso con mayor peso, a gestionar nuestro equipo de trabajo  y el código fuente de manera eficiente mediante el uso de una serie de buenas prácticas. Esto implica tener un conjunto de protocolos para gestionar el código fuente, las incidencias que pueden surgir a lo largo del proyecto, la comunicación entre los miembros del equipo y los miembros del otro equipo, la política de contribución en forma de incrementos de cada miembro, la integración en nuestro caso con el otro equipo de trabajo y mucho más…

En el resto del documento se explicarán los aspectos clave de nuestro proyecto con más precisión y detalle, cuyas partes son las siguientes:
En primer lugar, empezaremos con una descripción del sistema donde se proporcionará una descripción funcional y técnica del sistema, incluyendo sus componentes que son conocidos como subsistemas. También se enumerarán explícitamente los cambios desarrollados para el proyecto, detallando su impacto y relevancia.

Tras esto, describiremos la visión global del proceso de desarrollo del proyecto. En este apartado se proporcionará una visión general del proceso de desarrollo que se ha seguido, siempre conectándolo con las herramientas utilizadas. Se presentará un ejemplo de un cambio propuesto al sistema, y demostraremos nuestra forma de abordar todo el ciclo de desarrollo hasta tener una implementación en producción con dicho cambio. Más adelante habrá un apartado explicando cómo hacer el cambio.

En el apartado de entorno de desarrollo, se explicará detalladamente el entorno de desarrollo utilizado para la producción del proyecto, y se incluirá sus versiones y todos los pasos que hay que seguir para instalar tanto el sistema como los subsistemas relacionados. Al ser un proyecto formado por dos grupos donde  en total somos 12 personas distintas, es posible que existan variaciones respecto a la metodología de desarrollo, por lo que se tomará nota de dichas variaciones.

Luego, mostraremos un ejemplo de un ejercicio de una propuesta de cambio, donde se presentará un ejercicio ilustrativo que detallará, paso a paso, una propuesta de cambio con comandos y las herramientas que utilizadas por los miembros de nuestros equipos. Este ejercicio servirá como ejemplo práctico del proceso de evolución y gestión de configuración de nuestro proyecto.

Finalmente, en el apartado de conclusiones y trabajo futuro, de destacarán las conclusiones obtenidas y las lecciones aprendidas a lo largo del proyecto. Esto ayudará a presentar una sección sobre mejoras propuestas para el futuro, que podrían ser implementadas a la hora de afrontar un nuevo proyecto o curso.



### Descripción del sistema (1.500 palabras aproximadamente)
_Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto._

Este proyecto es un fork de la plataforma de voto electrónico Decide que está desarrollada en Django, un framework de desarrollo web con licencia de software libre permisiva MPL (no copy-left) escrito en Python. La plataforma, en cambio, tiene licencia copyleft AGPL-3.0.

El **funcionamiento básico** de la aplicación es el siguiente:
* Un administrador (admin) inicia sesión en su cuenta y crea una votación. Esta votación incluye un título, una descripción y una o más preguntas con varias opciones para votar. También tiene que designar un censo para determinar qué usuarios tendrán permiso para votar y cuáles no, y unas autoridades que recuenten los votos posteriormente.
* El admin abre la votación para que el resto de usuarios puedan votar en una interfaz (cabina de votación) designada para ello, tras iniciar sesión en ella y que el sistema compruebe que tienen permiso para hacerlo.
* Una vez el admin lo desee, se cierra la votación e inicia el recuento de votos (ambos procesos son distintos). Una vez el recuento sea exitoso, los usuarios podrán visualizar los resultados de la votación en una interfaz, tanto de forma numérica como en gráficas.

La aplicación está formada por múltiples **subsistemas** que manejan funciones específicas. Son independientes entre sí, pero se interconectan implementando una API concreta. Entre paréntesis se enumeran los nombres que tienen dichos subsistemas dentro de la aplicación.

* **Autenticación (authentication).** Se encarga de la autenticación de los usuarios, comprobando que las credenciales que introduzcan sean correctas. Está interconectado con el subsistema de cabina de votación (para autenticar al usuario que inicie sesión en ella) y el subsistema de almacenamiento de votos (para comprobar su validez).

* **Censo (census).** Controla los permisos de los usuarios para votar en votaciones específicas. Para ello, está interconectado con el subsistema de cabina de votación.

* **Votaciones (voting).** Administra las votaciones y sus preguntas, de las cuales existen múltiples tipos y configuraciones. Dada su relevancia dentro del contexto de la aplicación, está interconectado con casi todos los subsistemas: cabina de votación (booth), censo (census), recuento/MixNet (mixnet), almacenamiento de votos (store) y visualización (visualizer).

* **Cabina de votación (booth).** Administra las interfaces donde los usuarios pueden votar, incluyendo los métodos para iniciar sesión. Interconectado con autenticación (para autenticar al usuario) y visualización de resultados (para que este determine de qué cabina mostrar los resultados).

* **Almacenamiento de votos (store).** Gestiona el almacenamiento de los votos de una votación, que están cifrados, concretamente con el método de cifrado ElGamal. Solo está interconectado con votaciones (para saber la estructura de los votos).

* **Recuento/MixNet (mixnet).** Se encarga de la parte criptográfica de la votación y de recontar los votos una vez esta finaliza. La mixnet es una red de ordenadores que generan una clave compartida para cifrar los votos, asegurando que, a la hora de hacer el recuento, solo se puedan descifrar si todas las autoridades implicadas están de acuerdo. En el proceso de recuento cada autoridad barajará los votos antes de descifrar su parte, así que cuando se obtenga el listado de votos no se podrá saber qué votó cada usuario. Interconectado con votaciones (para saber la estructura de los votos).

* **Postprocesado (postproc).** Una vez mixnet recuenta los votos en forma de una lista de números, este subsistema se encarga de traducirlos a un resultado que corresponda al tipo de votación. Por ejemplo, si la votación es de tipo simple contará el número de veces que aparezca cada opción y dará como ganadora a la opción más votada. También aplica otras normas a los resultados, como reglas de paridad. Interconectado con votaciones y visualización de resultados (para enviar dichos resultados).

* **Visualización de resultados (visualizer).** Muestra los resultados de las votaciones en una interfaz de forma gráfica y entendible, con gráficas y tablas. Interconectado con cabina de votación (para determinar de qué cabina sacarlos).

Ambos grupos hemos implementado múltiples **funcionalidades y mejoras** a la aplicación, incluyendo:
* **Página de inicio.** Dispone de botones para ver las votaciones disponibles, registrar un nuevo usuario e iniciar sesión.

* **Registro de usuarios.** Una página de registrar usuario con el mismo diseño que la página de inicio. Dicha página también comprueba que la contraseña introducida cumpla con los criterios típicos para que una contraseña sea segura.

* **Iniciar sesión con Google.** La página de login permite iniciar sesión con una cuenta de Google, facilitando el proceso a la mayoría de usuarios.

* **Iniciar sesión con Github.** La página de login permite iniciar sesión con una cuenta de Github, facilitando el proceso.

* **Cerrar sesión.** La página permite cerrar sesión desde el botón de usuario en la página de inicio.

* **Cambiar contraseña.** Permite al usuario cambiar su contraseña por otra desde el botón de usuario en la página de inicio, en caso de necesitarlo.

* **reCAPTCHA.** Implementa reCAPTCHA en las páginas de registro y login, para impedir que los bots puedan registrarse en la página y abusar del sistema.

* **Email tras registrarse.** Después de que un usuario se registre, la aplicación le enviará un email para verificarlo. Si un usuario no verificado intenta votar en una cabina, se le devolverá a la página de inicio y se le dirá que verifique su cuenta.

* **Lista de votaciones.** Muestra a los usuarios una lista con las votaciones disponibles, accesible desde la página de inicio.

* **Votación múltiple.** Permite crear una votación donde se puedan elegir múltiples respuestas, a diferencia del resto de votaciones donde solo se puede elegir una. Esto aumentará la variedad de votaciones que se puedan realizar con la aplicación.

* **Votación en blanco.** Permite que una votación se pueda votar en blanco mediante un atributo que, si se activa al crear la pregunta, crea una opción de votar en blanco debajo de las demás. Esto permitirá a los usuarios que no estén de acuerdo con las opciones de la pregunta votar igualmente.

* **Votación booleana.** Permite crear una votación que solo tenga opciones de sí y no, facilitando crear preguntas que se respondan de dicha forma. A diferencia de otros tipos de votaciones este crea las opciones automáticamente, sin permitir crear más. También es compatible con la votación en blanco, añadiendo una tercera opción al respecto si el atributo se activa.

* **Reabrir votaciones.** Permite volver a abrir una votación después de cerrarla, dando la oportunidad a usuarios que no pudieron votar en el plazo a hacerlo. Al hacerlo, el atributo de fecha de finalización de la votación se reiniciará.

* **Opiniones.** Los usuarios que pertenezcan al censo de una determinada votación pueden dejar comentarios anónimos en una sala de chat de dicha votación, permitiendo dejar feedback al respecto.

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

### Entorno de desarrollo (800 palabras aproximadamente)
Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

### Ejercicio de propuesta de cambio
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega