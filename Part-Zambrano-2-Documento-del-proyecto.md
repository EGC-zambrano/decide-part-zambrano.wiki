### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Chasco Barry, Marco](https://github.com/Marchabar) | HH | 47 | 650 | ZZ | 9 | Implementación de autenticación con Google mediante el uso de Allauth. Implementación de autenticación con GitHub mediante el uso de SocialAuth. Implementación del visualizador de resultados con el uso de ChartJS. Testing de otras features y revisiones mediante Pull Requests
[García Aguilar, Javier](https://github.com/JaviGarc1a) | HH | 19 | 350 | ZZ | 4 | Implementación de ReCaptcha en la autenticación. Implementación del cambio de contraseña en la autenticación. Testing de otras features y revisiones mediante Pull Requests 
[García Casillas, José Miguel](https://github.com/JMGarCas) | HH | 26 | 368 | ZZ | 5 | Implementación de la homepage y reutilización de los estilos. Implementación de logout en la autenticación. Implementación de las opiniones para las votaciones.Testing de otras features y revisiones mediante Pull Requests
[González Diánez, Marta Inés](https://github.com/MartaInes) | HH | 18 | 334 | ZZ | 6 | Implementación del frontend de todos los tipos de votaciones con Html y Javascript. Testing de otras features y revisiones mediante Pull Requests
[Rodriguez Ruiz, Antonio](https://github.com/AntonioRodriguezRuiz) | 30~35 | 78 | 2225-1100 (Formateo de codigo del proyecto en PR #10) | 4 | 9 | Foco principal en la coordinación del trabajo dentro del grupo de trabajo y en colaboración con el otro equipo, además de trabajar en la creación de nuevas características, testing de otras, revisiones de trabajo e implementación de scripts para mejorar el proceso de CI.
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
* [Part Zambrano 1](https://github.com/EGC-zambrano): Part Zambrano 1 es un equipo formado por 6 personas, en su mayoría pertenecientes al grupo 3 de teoría. Se decidió integrarse con ellos ya que compartíamos la opinión de que tratar de colaborar para aspirar a una mayor nota era beneficioso. Se llegó al consenso de que nos dividiríamos ciertas partes del sistema pero siempre manteniendo cierta correlación para incentivar la colaboración y la comunicación.

## Resumen ejecutivo
Este resumen ejecutivo servirá para describir de una forma breve y resumida los distintos aspectos que han formado parte de nuestro proyecto para la asignatura de Evolución y Gestión de la Configuración impartida en el cuarto año de Ingeniería Informática de Software, tales como la coordinación entre equipos, el foco funcional de nuestro grupo, y la gestión de código e incidencias. El nombre de nuestro proyecto es Decide Zambrano. El proyecto está realizado en forma de colaboración entre dos grupos distintos, que los llamamos como dos partes: Part Zambrano 1 y Part Zambrano 2. Este documento pertenece a Part Zambrano 2. Part Zambrano 2 está formado por los cinco miembros que aparecen en la portada del mismo, siendo así sus integrantes: Marco Chasco Barry, Javier García Aguilar, José Miguel García Casillas, Marta Inés González Diánez, y Antonio Rodríguez Ruiz. Todos los integrantes pertenecen al grupo 1 de teoría a excepción de José Miguel, que pertenece al grupo 3.

Siendo nuestro proyecto uno en el que trabajan más de un equipo conjuntamente, es necesario definir una serie de políticas de trabajo y coordinación, tanto entre grupos como internamente. Para ello se llegó al concenso de que sería necesario, por una parte, que cada grupo tuviera 2 representates, uno principal y otro que serviría para sustituir al representante principal en caso de que este no esté disponible en un momento determinado. Estos representantes, junto a un secretario designado, se reuniran puntualmente para tomar aquellas decisiones que impacten a todos los integrantes del proyecto y que puedan ser claves en el avance del mismo. Un ejemplo de estas reuniones serían las reuniones de kickoff para decidir en que se trabajará o las reuniones posteriores a los milestones para discutir mejoras en las metodologías utilizadas. Todas estas reuniones se encuentran registradas en el diario del equipo de Part Zambrano 2.

Además de esto, internamente nuestro equipo de trabajo realiza reuniones informales a lo largo de la semana para discutir el estado de las tareas y plantear posibles soluciones a problemas encontrados por el equipo ya sean estos relacionados a ciertas tareas o a las metodologías utilizadas. También se incita la colaboración y el esfuerzo conjunto al compartir distintas responsabilidades dentro de una misma tarea como se discutirá mas adelante.

El proyecto sobre el que nos basamos para realizar mejoras funcionales en colaboración con Part Zambrano 1 es la plataforma Decide, una plataforma libre y de código de abierto centrada en ofrecer servicios de voto electrónico. El foco principal de Part Zambrano 2 en este proyecto es el de extender y mejorar la experiencia de un usuario (votante) para que sea mas atractiva y funcional que la ya provista por la plataforma existente. Esto es posible lograrlo gracias a una colaboración estrecha con Part Zambrano 1, que trabaja realizando cambios en la lógica de la plataforma brindando así nuevas capacidades al sistema.

Para lograr realizar un trabajo eficiente, dinámico y gestionar la gran cantidad de procesos pararelos en el desarrollo de nuestra versión de Decide ha sido necesario definir una serie de reglas y procesos para la gestión de código e incidencias. Estas reglas incluyen pero no se limitan a: El uso de un único repositorio de código para ambos Part Zambrano, una metodología de gestión de incidencias con plantillas y tags definidas, la incorporación de un servidor de integración continua y automatización de tareas, o la definición de reglas de ramas para prevenir accidentes inesperados.

De manera más detallada se explicará en en apartado de **Descripcion del sistema** qué cambios se ha realizado el grupo Part Zambrano 1.

En el apartado de **Visión global del proceso de desarrollo** se detallará que metodología y que herramientas se han utilizado para la integración de características, ya sean estas humanas o automatizadas mediante un servidor de CI. Así pues se hablará también de las políticas de código y gestión de incidencias, dando por tanto una visión general del proceso completo necesario para integrar una nueva característica en el sistema y terminar desplegando esta en un servidor de producción.

Posteriormente se detallará los distintos entornos de trabajo y de pruebas locales de los que han hecho uso el equipo, en la sección de **Entorno de desarrollo**, donde se darán instrucciones para su instalación y puesta en marcha del proyecto Decide realizado por Part Zambrano.

Finalmente se detallará como implementar un nuevo cambio desde 0 siguiendo las políticas definidas anteriormente y se discutirán posibles mejoras y trabajo futuro.

## Descripción del sistema (1.500 palabras aproximadamente)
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

Nuestro grupo, Part Zambrano 2, ha implementado múltiples **funcionalidades y mejoras**, abordando diversas áreas y mejorando significativamente la aplicación Decide. A continuación, detallamos algunas de las funcionalidades y mejoras que hemos implementado:

* **Cambio de contraseña.** Ahora, cualquier usuario tiene la capacidad de cambiar su contraseña directamente desde la aplicación. Este proceso implica la verificación de la antigua contraseña para garantizar la seguridad de las cuentas de usuario.

* **ReCAPTCHA.** Con el objetivo de reforzar la seguridad, hemos integrado la funcionalidad de reCAPTCHA durante los procesos de registro e inicio de sesión. Esto ayuda a prevenir el acceso no autorizado al sistema, asegurando que los usuarios sean auténticos.

* **Login con Google y GitHub.** Facilitamos aún más el acceso a la aplicación mediante la implementación de opciones de inicio de sesión con cuentas de Google y Github. Esto amplía las opciones de autenticación para los usuarios, proporcionando flexibilidad y comodidad.

* **Rehacer la página de login.** Hemos rediseñado por completo la página de inicio de sesión, no solo desde el punto de vista estético, sino también implementando la lógica necesaria para generar y gestionar los tokens de sesión de manera eficiente.

* **Workflow de Black Formatter.** Implementamos un flujo de trabajo automatizado utilizando Black Formatter, que facilita el formateo automático del código. Además, se realiza un commit automático en caso de realizar algún formateo, lo que contribuye a mantener un código limpio y consistente.

* **Workflow de automatización de entrega.** Establecimos un flujo de trabajo que automatiza la creación de imágenes Docker, las cuales se almacenan en el repositorio. Además, al realizar un push con una tag específica, se genera automáticamente una release correspondiente a dicha tag, agilizando el proceso de entrega.

* **Listado de votaciones.** Implementamos una funcionalidad que permite a los usuarios visualizar todas las votaciones en las que están incluidos en el censo. Además, se indica el estado de cada votación, ya sea abierta o cerrada.

* **Visualizer.** Realizamos mejoras significativas en la vista de visualización, incorporando dos tipos de gráficas adicionales: una de barras y un pie chart. Esto proporciona a los usuarios una representación más visual y comprensible de los resultados de las votaciones.

* **Cabina de votación para multivoting.** Desarrollamos una interfaz específica para votaciones con múltiples opciones, incluyendo el correspondiente JavaScript para garantizar un funcionamiento correcto. También actualizamos la paleta de colores de la aplicación para una experiencia visual mejorada.

* **Página de inicio.** La creación de una página de inicio completa y la estandarización de los estilos CSS en toda la aplicación han sido dos aspectos fundamentales que han contribuido significativamente a mejorar la usabilidad, la estética y la experiencia general del usuario en la plataforma Decide. Estas acciones no solo representan un esfuerzo estético, sino que también están respaldadas por principios sólidos de diseño y desarrollo que buscan optimizar la interacción del usuario y proporcionar un entorno coherente y agradable.

* **Cerrar sesión.** La implementación de la funcionalidad de cerrar sesión ha sido una adición crucial para asegurar la integridad y la seguridad en la experiencia del usuario dentro de la plataforma Decide. Esta característica no solo representa un elemento esencial en términos de gestión de cuentas y seguridad, sino que también refleja nuestro compromiso con proporcionar una interacción fluida y confiable para los usuarios. Al cerrar sesión, un usuario activo puede finalizar su sesión actual de manera segura y, por lo tanto, desconectarse de la plataforma. Este proceso implica varios pasos que garantizan la protección de la cuenta y la privacidad del usuario. 

* **Opiniones sobre  votaciones.** Introducimos una funcionalidad de opiniones, que abarca la creación del modelo de opiniones, formularios correspondientes, vistas, rutas, la inclusión en el panel de administrador y la integración del frontend. Esto ofrece a los usuarios la oportunidad de expresar y compartir sus opiniones sobre las votaciones.
 


## Visión global del proceso de desarrollo
En este apartado se tratarán de explicar todos los aspectos que influyen en cómo ha trabajado el equipo para gestionar el codigo, las incidencias y la integración de características, entre otras cosas.

### Gestión de Código y Políticas de Integración

Nuestro enfoque principal para la gestión de código y las políticas de integración se basa en un implementacion simplificada de GitFlow adaptada a nuestras necesidades particulares. Este modelo implica un flujo de trabajo estructurado, donde mantenemos una rama "main" estable y donde se encuentra la última versión del código, una rama "develop" para la integración continua y la evolución del código durante el transcurso de un conjunto de incrementos funcionales que, en un futuro, pueden dar a una nueva versión del software, y ramas "feature" que se utilizan para desarrollar nuevas funcionalidades.

Las revisiones de código son fundamentales para asegurar la calidad y coherencia del código. Nuestras Pull Requests se ajustan al flujo establecido por GitFlow, de forma que las ramas feature solo pueden interactuar, ya sea integrando cambios de ella o solicitando la introducción de las características desarrolladas en la misma, con la rama de develop, y a su vez esta con la rama main. Se requieren además al menos dos aprobaciones antes de la fusión de las ramas feature en develop, o de develop en main. Adicionalemente, para ser aprobadas, las Pull Requests deben superar exitosamente los procesos de Continuous Integration (CI), ejecutados mediante GitHub Actions. También se exige que las ramas estén sincronizadas con la rama "develop", minimizando conflictos potenciales y asegurando la estabilidad del código en desarrollo.

En términos de pruebas automatizadas, nuestro enfoque es adaptativo a cada característica. Dependiendo de la naturaleza de la funcionalidad, se ejecutan pruebas específicas, como pruebas de API simples o pruebas de interfaz de usuario más complejas con herramientas como Selenium. Estas pruebas garantizan la integridad y el funcionamiento correcto de las nuevas características antes de la integración con el código principal.

### Gestión de Incidencias e Integración Continua

La gestión de incidencias y la integración continua, junto a las políticas de gestión de código definen el proceso general de implementación de características y resolución de incidencias. En nuestro proyecto la gestión de incidencias se ha estructurado para priorizar y resolver problemas de manera eficiente, minimizando las incidencias con un nivel de complejidad demasiado bajo y tratando de extender cualquier incidencia encontrada dentro de una de las ya definidas si es posible, con el objetivo de centralizar la información y reducir la complejidad del análisis del estado del proyecto, a la vez que se facilita el trabajo con una Kanban Board al agrupar la información en elementos de alto nivel.

Los dos equipos llegaron al concenso de dividir las incidencias en dos categorías principales: "bug" y "feature", cada una con sus plantillas específicas que cubren los detalles que se han considerados necesarios para cada uno de estos casos. También se incluye una asignación de etiquetas de prioridad ("Alta", "Media", "Baja") que facilita la clasificación y resolución ordenada de problemas.

Un proceso normal de gestión de una incidencia "feature" en nuestro repositorio seria el siguiente:
- Identificación de una posible mejora del sistema.
- Creación de incidencia tipo "feature" con una etiqueta de prioridad segun la urgencia de su implementación y asignación a un developer y un tester.
- Creación de una nueva rama a partir de la rama feature.
- Una vez se cumplen con todos los criterios necesarios se fusiona con la rama develop y se cierra la incidencia.

Si durante el proceso anterior se encuentran problemas con la tarea que está desarrollando, esta se podrá plasmar en la misma issue, comenzando una discusión de posibles soluciones al problema. Si el problema afecta no solo a la rama de desarrollo, sino que es un bug generalizado, se crea una incidencia nueva, que podrá o no resolverse en la misma rama dependiendo de la complejidad y de la iniciativa de aquel que la encuentre. Si el problema es encontrado por un revisor, la discusión dará lugar dentro de la pull request.

Los procesos de resolución de bugs son similares a los de caracterícticas, con la diferencia de que no necesitarán siempre de una rama nueva, o si su urgencia es mayor, no necesitarán esperar a una nueva mayor o minor release para ser incluidos en la rama main, ya que se podrá crear una rama bugfix para atajar cuanto antes el problema.

Por otra parte, la Integración Continua es un pilar esencial en nuestro proceso de desarrollo. Para cada Pull Request y actualización en las ramas "develop" y "main", se ejecutan procesos automatizados de CI, que tienen como objetivo minimizar el peligro de introducir errores a ramas estables o semi-estables (develop):
- Despliegue: Verificación exhaustiva para garantizar el funcionamiento correcto de la aplicación y la aprobación de todas las 
- Formato de Código: Uso de herramientas de linting para mantener el código conforme a los estándares definidos y formatear archivos según las directrices 
- Cobertura: Validación para garantizar que las nuevas características aumenten la cobertura global del código y cumplan con los estándares mínimos de cobertura.

### Políticas de Despliegue y Entrega

El despliegue en producción se ejecuta semiautomáticamente. Cuando nuevos cambios alcanzan la rama "main", se ejecuta un script a través de github actions que despliega automáticamente en Render la última versión del código en esta rama. Además, al crear una nueva tag (manualmente), se genera una release con el mismo nombre y se construye una imagen de Docker que se puede encontrar disponible en el repositorio. Dicha imagen esta almacenada en el repositorio de imágenes en GitHub.

Estas prácticas y políticas representan la columna vertebral de nuestro enfoque de desarrollo, garantizando una integración eficiente, gestión efectiva de incidencias y un despliegue seguro en producción.

La implementación de GitFlow, junto con las revisiones de código rigurosas, garantiza una gestión de ramas coherente y un proceso de aprobación bien definido. Las pruebas automatizadas, adaptadas a cada funcionalidad, aseguran la calidad del código mientras que la gestión de incidencias, con su clasificación por tipo y prioridad, permite una resolución ordenada y ágil.

Además, la Integración Continua, mediante sus procesos de despliegue, formato de código y control de cobertura, establece un estándar de calidad constante. El despliegue semiautomático agiliza la entrega en producción, manteniendo al mismo tiempo un nivel de control sobre los cambios que se implementan.

En resumen, estas prácticas y políticas garantizan un proceso de desarrollo sólido y estructurado, enfocado en la calidad y eficiencia en cada etapa, desde la gestión del código hasta el despliegue en un entorno de producción estable y seguro.

### Ejemplo de Cambio Propuesto: Implementación de un Nuevo Tipo de Votación con Opciones de Imágenes

Para ilustrar nuestro proceso de desarrollo, consideremos la solicitud de implementar un nuevo tipo de votación que incluya opciones de imágenes en lugar de texto. Siguiendo nuestras políticas y procesos establecidos para la gestión de código, la integración de características y la resolución de incidencias, abordamos este cambio con un enfoque sistemático y estructurado.
Identificación y Creación de la Incidencia:

- Identificación de la Mejora: A partir de la observación de la necesidad de enriquecer el sistema de votación, se identifica la oportunidad de implementar un nuevo tipo de votación con opciones basadas en imágenes en lugar de texto.

- Creación de Incidencia Tipo "Feature": Se crea una incidencia del tipo "feature" en nuestro repositorio, detallando la descripción de la funcionalidad propuesta, asignando una etiqueta de prioridad acorde a la urgencia y asignando roles a los responsables del desarrollo y prueba de esta característica.

Proceso de Desarrollo y Gestión de Código:

- Creación de una Rama Nueva: A partir de la incidencia, se crea una nueva rama específica para el desarrollo de esta funcionalidad basada en imágenes para la votación.

- Iteraciones y Pruebas Automatizadas: Durante el desarrollo, se llevan a cabo iteraciones para implementar las opciones de votación con imágenes. Se realizan pruebas automatizadas adaptativas a esta nueva funcionalidad, que incluyen pruebas de interacción con el usuario, asegurando su correcto funcionamiento y validando la integridad del código.

- Pull Request y Revisión de Código: Una vez se han completado las iteraciones y se considera que la funcionalidad está lista para la integración, se abre una Pull Request que sigue el flujo definido por GitFlow. Se requieren al menos dos aprobaciones por parte de revisores antes de la fusión con la rama "develop".

Integración Continua y Despliegue:

- Pruebas de Integración Continua: La Pull Request pasa por los procesos automatizados de Continuous Integration (CI) que garantizan la estabilidad y calidad del código. Esto incluye pruebas de despliegue, formato de código y verificación de la cobertura de pruebas.

- Fusión y Despliegue: Una vez que la Pull Request es aprobada y supera con éxito los procesos de integración continua, se fusiona con la rama "develop". Tras esta fusión, se despliega automáticamente en el entorno de desarrollo para pruebas finales y validación.

Validación y Despliegue en Producción: Después de las pruebas en el entorno de desarrollo, se procede con la validación final. Al alcanzar un nivel aceptable de validación, se fusiona la rama "develop" con "main". Esto desencadena automáticamente el despliegue de esta nueva característica en el entorno de producción de manera semiautomática.

## Entorno de desarrollo (800 palabras aproximadamente)
El entorno de desarrollo que se ha usado dentro de _zambrano-part-2_ ha sido _Visual Studio Code_, concretamente la versión 1.85.1, ya que estamos bastante familiriazados en el equipo. Uno de los miembros utiliza _nvim_ versión 0.9.4, [aquí](https://github.com/AntonioRodriguezRuiz/nvim) puedes encontrar la configuración de este miembro para nvim. La mayoría de miembros utiliza Ubuntu 22.04 y un par de miembros utilizan Fedora 39.

Puesto que Decide está programado usando _Django_, _Python_ (versión 3.10.12) es nuestro lenguaje de programación, junto a _JavaScript_. Adicionalmente, todos los integrantes de ambos _parts_ deben usar la extensión [_Black Formatter_](https://marketplace.visualstudio.com/items?itemName=ms-python.black-formatter) en _Visual Studio Code_, dado que en nuestra integración continua, uno de los “checks” al hacer una Pull Request a la rama _develop_ o _master_, es el uso de dicho formateador de código.

Respecto al gestor base de datos usados, el utilizado ha sido _PostgreSQL_, concretamente la versión 14.10.

A continuación, mostraremos las instrucciones a seguir para la instalación de decide-part-zambrano en su máquina local:
1. Instale las principales dependencias del proyecto:

Para Ubuntu:
```
sudo apt update
sudo apt install python3.10 python3.10-dev python3.10-venv python3-pip
sudo apt install postgresql libpq-dev
```

Para Fedora:
```
sudo dnf update
sudo dnf install python3.10 python3.10-devel python3.10-venv python3-pip
sudo dnf install postgresql libpq
```

2. Si no tiene _Git_ instalado en su máquina ejecute los siguientes comandos:

Para Ubuntu:
```
sudo apt install git
git config --global user.name "[[nombre]]" 
git config --global user.email [[email]]
```
Para Fedora:
```
sudo dnf install git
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
python3.10 -m venv .venv
source .venv/bin/activate
```
6. Instale las dependencias de la aplicación web (en el directorio raíz):
```
pip install -r requirements.txt
```
7. Cree el archivo local_settings.py de la siguiente manera:
```
cd decide
vim local_settings.py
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
feature -> zambrano-2 -> voting -> d-hont

Aquí también debemos asignarnos al issue, así como debemos asignar las etiquetas correspondientes a este mismo issue.
A partir de aquí, y habiendo usado el apartado anterior para obtener el entorno de desarrollo, podremos crear nuestra nueva rama para poder desarrollar la nueva funcionalidad. Pero antes de nada deberemos configurar la extensión BlackFormatter. En este ejemplo se enseña la instalación en VSCode:

![Black Formatter](https://i.imgur.com/drNBY62.png)

Y habrá que configurarla en el propio VS-Code usando:

```
"python.formatting.provider": "black",
"editor.formatOnSave": true
```
Ahora que ya tenemos creado el issue y configurado el formateador de codigo, debemos abrir una rama desde develop para trabajar en la nueva funcionalidad. Esta rama podemos abrirla usando:
```
git checkout -b feature/d-hont-voting
```
Esta rama habrá que vincularla una vez que esté en remoto con el issue que hemos creado anteriormente.
A partir de aquí, haremos los cambios convenientes para integrar nuestra funcionalidad. Todo ello realizando commits atómicos y descriptivos que representen cambios lógicos y funcionales. Dividiendo el trabajo en unidades pequeñas y significativas, y realizando commits cuando cada parte esté completa y funcione correctamente.
```
git add archivos_modificados
```

Los commits además deberán ser nombrados según la especificaciones de conventional commits sin hacer uso del scope (www.conventionalcommits.org). Supongamos que queremos añadir una función al censo en la que soporta los distritos para D’Hont, se podría escribir como:

feat: Added support for districts

Para el correcto funcionamiento del nuevo sistema D'Hont, se ha actualizado el censo para apoyar la selección de distritos.

Por lo tanto nuestro comando quedaría como:
```
git commit -m "feat: Added support for districts …"
```
Una vez que tengamos toda la nueva funcionalidad de D'Hont lista, deberemos solicitar a un compañero que la testé, para ello deberá crear nuevos test y comprobar que nuestra funcionalidad esta correctamente implementada. Para ejecutar los test unitarios simplemente podemos hacer:
```
./manage.py test
```
O si solo queremos hacer los test de voting, podríamos hacer:
```
./manage.py test voting
```
También se podrá crear otro tipo de tests como los de carga, usando la herramienta locust. Y para ejecutarlos simplemente podemos hacer:
```
locust TestDHont
```
Y se ejecutará en http://localhost:8089/ la aplicación de locust donde podremos hacer test personalizados de caga en los diferentes módulos de la aplicación.

Una vez que tenemos nuestra funcionalidad implementada, así como los diferentes test, podemos proceder a la creación de una Pull Request. Un paso que es recomendable es asegurarnos de mergear la rama develop en la nuestra antes de hacer pull request, para que no se generen conflictos en la misma y se agilice el proceso. Para mergear simplemente podemos hacer:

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
A lo largo del proyecto hemos aprendido muchas metodologías y herramientas que nos han ayudado a desarrollar el proyecto y que nos ayudarán a mejorar el desarrollo de cualquier proyecto software que tengamos que realizar en el futuro.

Por una parte hemos aplicado por primera vez unos principios y metodologias robustas de integracion continua, lo que nos ha hecho aprender no solo como integrar código hecho de forma paralela para evitar conflictos y usar herramientas como github actions, si no tam bién errores comunes que se pueden cometer en el desarrollo de un proyecto software y como evitarlos, como por ejemplo asegurarse de que los tests cubren la mayor cantidad de casos posibles y que la cobertura no lo es todo. Un ejemplo de esto es un fallo que se encontro a una altura avanzada del proyecto que impedia filtrar votaciones en la lista de votaciones correctamente a pesar de que la cobertura del codigo javascript era muy alta en ese momento, el error yacía en que si bien los tests cubrían la mayoría de casos, no comprobaba que se ocultaban alguna de las votaciones en la lista.

También hemos aprendido a trabajar con código de terceros con el que no estamos familiarizados, y cómo navegar y depurar una aplicación de forma óptima para encontrar los problemas sin gastar demasiado tiempo en ello.

Por último nos gustaría destacar trabajo futuro que se podría realizar en el proyecto, como por ejemplo un panel de administración para
crear votaciones, que actualmente no existe más allá de las herramientas de desarrollo de Django, o la incorporación de workflows que creen
de forma automática nuevas branches de desarrollo cuando se crea una nueva issue en github, para que los desarrolladores puedan trabajar
inmediatamente en la nueva funcionalidad sin tener que preocuparse de crear la branch correctamente y sin riesgos a que haya que trasladar posteriormente el código desarrollado en caso de que en lugar de develop, se haya creado por ejemplo desde master u otra rama feature.