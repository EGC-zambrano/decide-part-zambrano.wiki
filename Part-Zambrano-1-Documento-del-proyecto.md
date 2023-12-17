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

## Resumen ejecutivo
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



## Descripción del sistema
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

## Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

## Entorno de desarrollo
El entorno de desarrollo que se ha usado dentro de _zambrano-part-1_ ha sido _Visual Studio Code_, concretamente la versión 1.85.1. Al estar bastante familiarizados con esta IDE, llegamos a ese acuerdo. Además, al aprender a usar Decide usando Ubuntu, los miembros de decide-part-zambrano-1 han decidido usar distribuciones de Linux para trabajar.

Puesto que Decide está programado usando _Django_, _Python_ (versión 3.10.12) es nuestro lenguaje de programación, junto a _HTML_ y _JavaScript_. Adicionalmente, todos los integrantes de ambos _parts_ deben usar la extensión _Black Formatter_ en _Visual Studio Code_, dado que en nuestra integración continua, uno de los “checks” al hacer una Pull Request a la rama _develop_, es el uso de dicho formateador de código.

Respecto al gestor base de datos usados, el utilizado ha sido _PostgreSQL_, concretamente la versión 14.10.

A continuación, mostraremos las instrucciones a seguir para la instalación de decide-part-zambrano en su máquina local:
1. Instale las principales dependencias del proyecto:
```
sudo apt update
sudo apt install python3.10 python3.10-dev python3.10-venv python3-pip
sudo apt install postgresql libpq-dev
```
2. Si no tiene _Git_ instalado en su máquina ejecute los siguientes comandos:
```
sudo apt install git
git config --global user.name "[[nombre]]" 
git config --global user.email [[email]]
```
> Si necesita generar una clave SSH para usar su cuenta de GitHub en local, siga las instrucciones de este enlace https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account

3. Para crear la base de datos en _PostgreSQL_:
```
sudo su - postgres
psql -c "create user decideuser with password 'decidepass123'"
psql -c "create database decidedb owner decideuser"
exit
```
4. A continuación, clone nuestro repositorio:
```
git clone https://github.com/EGC-zambrano/decide-part-zambrano.git
```
5. Navegue hacia el directorio donde ha clonado el repositorio y cree un entorno virtual de Python:
```
python3.10 -m venv env
source egcenv/bin/activate
```
6. Instale las dependencias de la aplicación web (en el directorio raíz):
```
pip install -r requirements.txt
```
7. Cree el archivo local_settings.py de la siguiente manera:
```
cd decide
nano local_settings.py
```
8. Copie el siguiente contenido y péguelo dentro del archivo:
```
ALLOWED_HOSTS = ["*"]

# Modules in use, commented modules that you won't use
MODULES = [
    'authentication',
    'base',
    'booth',
    'census',
    'mixnet',
    'postproc',
    'store',
    'visualizer',
    'voting',
]

BASEURL = 'http://localhost:8000'

APIS = {
    'authentication': BASEURL,
    'base': BASEURL,
    'booth': BASEURL,
    'census': BASEURL,
    'mixnet': BASEURL,
    'postproc': BASEURL,
    'store': BASEURL,
    'visualizer': BASEURL,
    'voting': BASEURL,
}

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'decidedb',
        'USER': 'decideuser',
        'PASSWORD': 'decidepass123',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}

# number of bits for the key, all auths should use the same number of bits
KEYBITS = 256
```
9. Cree un super usuario para poder acceder al panel de administrador de Decide (en el mismo directorio que local_settings.py):
```
python manage.py createsuperuser
Username: admin
Email: admin@admin.com
Password: admin
Password: admin
```
10. Haga las migraciones y ejecute la aplicación:
```
python manage.py makemigrations
python manage.py migrate
python manage.py runserver
```
Y tras este tutorial, ya puede disfrutar de Decide. ¡A votar!

## Ejercicio de propuesta de cambio

En la primera fase se propondrá el nuevo cambio, es decir, la nueva funcionalidad en el repositorio de Zambrano-part. Para ello se empezará escribiendo la nueva funcionalidad como un nuevo issue en el repositorio, donde seleccionaremos “Feature request”, y aparecerá una plantilla que debemos rellenar para solicitar esta nueva funcionalidad.

![Issue example](https://i.imgur.com/pcj1MpW.png)

Vamos a poner el ejemplo de solicitar una nueva funcionalidad de votos por el sistema D’Hont.
Como título habrá que poner:
feature -> zambrano1-> voting -> d-hont

Aquí también debemos asignarnos al issue, así como debemos asignar las etiquetas correspondientes a este mismo issue.
A partir de aquí, y habiendo usado el apartado anterior para obtener el entorno de desarrollo, podremos crear nuestra nueva rama para poder desarrollar la nueva funcionalidad. Pero antes de nada deberemos configurar la extensión BlackFormatter. Esta se instala en las extensiones de VS-Code:

![Black Formatter](https://i.imgur.com/drNBY62.png)

Y habrá que configurarla en el propio VS-Code usando:

```
"python.formatting.provider": "black",
"editor.formatOnSave": true
```
Ahora que ya tenemos creado el issue y configurado el formateador de codigo, debemos abrir una rama para trabajar en la nueva funcionalidad. Esta rama podemos abrirla usando:
```
git checkout -b feature/d-hont-voting
```
Esta rama habrá que vincularla una vez que esté en remoto con el issue que hemos creado anteriormente.
A partir de aquí, haremos los cambios convenientes para integrar nuestra funcionalidad. Todo ello realizando commits atómicos y descriptivos que representen cambios lógicos y funcionales. Dividiendo el trabajo en unidades pequeñas y significativas, y realizando commits cuando cada parte esté completa y funcione correctamente.
```
git add archivos_modificados
```

Los commits además deberán ser nombrados según la especificaciones de conventional commits (www.conventionalcommits.org), por ejemplo, para añadir función al censo en la que soporta los distritos para D’Hont, se podría escribir como:

feat(census): Added support for districts

For the correct function of the new D’hont system, the census has been updated to support the district selection.

Por lo tanto nuestro comando quedaría como:
```
git commit -m "feat(census): Added support for districts …"
```
Una vez que tengamos toda la nueva funcionalidad de d’hont lista, deberemos solicitar a un compañero que la testee, para ello deberá crear nuevos test y comprobar que nuestra funcionalidad esta correctamente implementada. Para ejecutar los test unitarios simplemente podemos hacer:
```
./manage.py test
```
O si solo queremos hacer los test de voting, podríamos hacer:
```
./manage.py test voting
```
Tambíen se podrá crear otro tipo de tests como los de carga, usando la herramienta locust. Y para ejecutarlos simplemente podemos hacer:
```
locust TestDHont
```
Y se ejecutará en http://localhost:8089/ la aplicación de locust donde podremos hacer test personalizados de caga en los diferentes modulos de la aplicación.

Una vez que tenemos nuestra funcionalidad implementada, asi como los diferentes test, podemos proceder a la creación de una Pull Request. Un paso que es recomendable es asegurarnos de mergear la rama develop en la nuestra antes de hacer pull request, para que no se generen conflitos en la Pull Request y se agilice el proceso. Para mergear simplemente podemos hacer:

```
git checkout develop
git pull
git checkout feature/d-hont-voting
git merge develop
```
El siguiente paso es hacer la Pull Request en sí. Para ello es necesario seguir un formato concreto, en el caso de la funcionalidad de D’Hont podría ser:

Title: Feature/D-Hont voting

Description: This Pull Request aims to add a D’hont tally option to votes, doing the propper tally and post-process taking into account the different districts of the census.

Steps: 
```
pip install -r requirements.txt
python manage.py makemigrations
python manage.py migrate
```

Ahora, podemos proceder a publicar esta nueva PR. En ella tendremos que vincular nuestra rama y por tanto nuestra issue de la funcionalidad. Además tendremos que seleccionar a dos personas diferentes a el creador de la feature y el creador de los tests, para que aprueben esta PR. Estas dos personas pueden poner comentarios en el caso de que necesiten más explicaciones o vean algun fallo. Solo cuando estás dos personas vean el visto bueno, y cuando la PR pase los tests automáticos integrados, se podrá completar la PR, y por tanto merger la funcionalidad.

Cuando esto suceda se cerrará la rama, y se resolverá a issue, terminando así todo el proceso de creacion de una funcionalidad nueva.

## Conclusiones y trabajo futuro

Para empezar, podemos comentar los logros que hemos conseguido realizar a este proyecto, tales como la modernización y la creación de nuevas y potentes características para la existente aplicación de votaciones de decide. Hemos conseguido implementar como equipo prácticamente todas las características propuestas cooperando y ayudándonos entre nosotros.

Durante todo este proyecto también hemos aprendido nuevas herramientas y habilidades desconocidas para la mayoría de nosotros, donde se puede destacar la Integración de equipos y la gestión de la configuración. Así como herramientas, como Django.

Desde nuestro punto de vista hemos abordado el proyecto de una forma correcta. Cada persona ha contribuido a este proyecto de la forma esperada y consensuada en las reuniones, lo que ha permitido completar todas las tareas propuestas en el tiempo estimado a ello, sin que se haya producido ningún retraso o incidencia de manera grave. 

Para el trabajo futuro de este proyecto, en primer lugar, habría que tratar mejoras pendientes que no han podido salir adelante debido al limitado tiempo de este proyecto, como una gestión de usuarios más extensa o una mejora del sistema de votaciones y recuentos de votos para hacerlo más eficiente. Así como una refactorización de código para que sea más legible.

Una de las cosas a mejorar para futuros proyectos es el uso de técnicas de clean code, debido a que muchos usuarios trabajando en el mismo código puede dar lugar a confusión, errores, fallos… Esto también nos hubiera ahorrado bastante tiempo en entender el código y evitar colisiones o fallos. 

En resumen, este proyecto ha sido un éxito en términos de colaboración, aprendizaje y cumplimiento de objetivos. Hemos reconocido las áreas de mejora e identificamos claramente las direcciones para el progreso futuro, lo que nos da lecciones y puntos de enfoque para los proyectos que realicemos en un futuro.
