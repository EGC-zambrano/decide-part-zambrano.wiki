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
Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

### Entorno de desarrollo (800 palabras aproximadamente)
Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

### Ejercicio de propuesta de cambio
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega