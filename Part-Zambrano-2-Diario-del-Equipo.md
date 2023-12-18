Esta es una plantilla propuesta para llevar el diario del equipo. Esta plantilla se puede modificar o adaptar según las necesidades pero el diario del equipo debe seguir las recomendaciones que se exponen en este documento y en el enunciado del "Proyecto de curso" que se encuentra disponible en la [wiki de la asignatura](https://1984.lsi.us.es/wiki-egc/).

Es importante que no haga un diario con todas las decisiones que tome, solo incluya las que sean de interés para el desarrollo del proyecto en equipo

# Decide-Part-Zambrano-2
* grupo 1 / grupo 3
* Curso escolar: 2023/2024
* Asignatura: Evolución y gestión de la configuración

## Miembros del grupo (en orden alfabético según apellido): 
* [Chasco Barry, Marco](https://github.com/Marchabar)
* [García Aguilar, Javier](https://github.com/JaviGarc1a)
* [García Casillas, José Miguel](https://github.com/JMGarCas)
* [González Diánez, Marta Inés](https://github.com/MartaInes)
* [Rodríguez Ruiz, Antonio](https://github.com/AntonioRodriguezRuiz)

# Resumen de total de reuniones empleadas en el equipo
* Total de reuniones: 5
* Total de reuniones presenciales: 0
* Total de reuniones virtuales: 5
* Total de tiempo empleado en reuniones presenciales: 0h
* Total de tiempo empleado en reuniones virtuales: 5h 36m

# Actas de acuerdos de las reuniones en las que se tomaron decisiones importantes
## ACTA 2023-01
* Fecha: 22/10/2023
* Duración: 11:00 - 12:40
* Asistentes:
<ul>
<li>Chasco Barry, Marco</li>
<li>García Aguilar, Javier </li>
<li>García Casillas, José Miguel </li>
<li>Inés González Diánez, Marta</li>
<li>Navas Jiménez, Aurora </li>
<li>Nuñez Reyes, María </li>
<li>Periáñez Cabrero, Pablo</li>
<li>Rodríguez Ruiz, Antonio</li>
</ul>

* Acuerdos tomados:

  * Acuerdo 2023-01-01: Se ha acordado los coordinadores de cada grupo. 
    decide-part-zambrano-1: 
	Navas Jiménez, Aurora 
        Nuñez Reyes, María 
    decide-part-zambrano-2:
	Inés González Diánez, Marta
        Rodríguez Ruiz, Antonio 

  * Acuerdo 2023-01-02: Se ha acordado que la comunicación entre los equipos 
    conformantes del proyecto se realizará a través de los coordinadores de 
    estos. Más detalles en el documento Acta Fundacional, Punto 1.1

  * Acuerdo 2023-01-02: Se ha acordado cómo se va a realizar el desarrollo de 
    las actividades, ambos equipos seguirán las mismas directrices. Más 
    detalles en el documento Acta Fundacional, Punto 1.2

  * Acuerdo 2023-01-03: Se ha acordado cómo se va a gestionar el código y se 
    ha especificado el git workflow. Más detalles en el documento Acta 
    Fundacional, Punto 1.3

  * Acuerdo 2023-01-04: Se ha acordado la resolución de conflictos. Se ha 
    preparado una lista de los conflictos que pueden suceder en el proyecto y 
    la resolución a los mismos. Más detalles en el documento Acta Fundacional, 
    Punto 2

  * Acuerdo 2023-01-05: Se ha acordado de manera general los cambios y mejoras 
    que se van a realizar al proyecto decide. Más detalles en el documento 
    ENTREGABLE EVALUACIÓN CONTINUA EVOLUCIÓN Y GESTIÓN DE LA CONFIGURACIÓN 
    CURSO 2023/2024

## ACTA 2023-02
* Fecha: 28/10/2023
* Duración: 11:00 - 12:12
* Asistentes:
<ul>
<li>García Casillas, José Miguel </li>
<li>Inés González Diánez, Marta</li>
<li>Navas Jiménez, Aurora </li>
<li>Nuñez Reyes, María </li>
<li>Rodríguez Ruiz, Antonio</li>
</ul>

* Acuerdos tomados:

  * Acuerdo 2023-02-01: Se ha acordado cuál va a ser la lista de tareas que se 
    van a realizar, cada miembro de los distintos grupos elegirá 
    periódicamente algunas de estas tareas hasta que la tabla quede 
    completamente rellenada.


| Subsistemas        | Tarea                                                                           | Desarrollador | Dependencias         | Test        |
|--------------------|---------------------------------------------------------------------------------|---------------|----------------------|-------------|
| Autenticación      | Registro de usuarios (Fácil)                                                    | María         | No depende           | Aurora      |
|                    | Email al registrarse (Medio)                                                    | Félix         | Registro de usuarios | Samuel      |
|                    | Inicio de sesión con Google (Medio)                                             | Marco         |No depende           | José Miguel |
|                    | Inicio de sesión con GitHub (Medio)                                             | Marco         |No depende           | Javier |
|                    | Cambiar contraseña (Fácil/Media)                                                | Javi          | No depende           | Marco       |
|                    | Cerrar Sesión (Fácil)                                                           | José Miguel   | No depende           | Antonio     |
|                    | Restaurar contraseña olvidada (Media)                                           | María         | Cambiar contraseña   | Aurora      |
| Votaciones         | Votación múltiple (Media)                                                       | Aurora        | No depende           | María       |
|                    | Votación por prioridad (Media)                                                  | Pablo         | No depende           | Marta Inés  |
|                    | Votación booleana (Fácil)                                                       | Álvaro        | No depende           | Pablo       |
|                    | Permitir votos en blanco (Fácil)                                                | Samuel        | No depende           | Félix       |
|                    | Reabrir votación (Fácil)                                                        | Samuel        | No depende           | Félix       |
| Cabina de votación | Homepage (Fácil)                                                                | José Miguel   | No depende           | Antonio     |
|                    | Actualizar página de login (Fácil)                                              | Antonio       | No depende           | Marco       |
|                    | Ver la lista de votaciones que puedes realizar y el estado de la misma  (Medio) | Antonio       | No depende           | Javi        |
|                    | Vista votación múltiple (Media)                                                 | Marta Inés    | Votación Múltiple    | José Miguel |
|                    | Opiniones (Media)                                                               | José Miguel   | No depende           | Marco       |
| Visualizador       | Visualizar resultados de los nuevos  tipos de votación (Fácil)                  | Marco         | Tipos de votación    | Marta Inés  |



  * Acuerdo 2023-01-02: Los test de una tarea lo realizará un miembro del 
    mismo equipo que aquel a cargo de la implementación pero que trabaje en un 
    módulo diferente.

## ACTA 2023-03
* Fecha: 12/11/2023
* Duración: 11:00 - 11:48
* Asistentes:

<ul>
<li>García Aguilar, Javier </li>
<li>García Casillas, José Miguel </li>
<li>Inés González Diánez, Marta</li>
<li>Navas Jiménez, Aurora </li>
<li>Periáñez Cabrero, Pablo</li>
<li>Rodríguez Ruiz, Antonio</li>
</ul>
<ul>
<li> Acuerdos tomados:</li>
  <li>Acuerdo 2023-03-01: Se ha acordado como se van a gestionar las incidencias, para ello se ha creado el documento Plantilla de Incidencias y el documento Gestión de Incidencias. Los puntos acordados son:</li>

  <li>Identificada una de las incidencias descritas en el apartado de Resolución de Conflictos del Acta Fundacional, se creará un reporte de incidencia siguiendo la plantilla propuesta por el equipo.</li>

 <li>Los coordinadores revisarán el reporte, y tomarán las acciones necesarias dada la siguiente información: Gravedad, Urgencia, Involucrados, Acciones Sugeridas</li>

  <li> Acuerdo 2023-03-02: Se ha acordado que si alguna tarea le resulta muy complicada al miembro que ha decidido realizarla, puede delegarla a otro miembro.</li>
</ul>

## ACTA 2023-04
* Fecha: 18/12/2023
* Duración: 15:53 - 16:47
* Asistentes:

<ul>
<li>Chasco Barry, Marco </li>
<li>García Aguilar, Javier </li>
<li>García Casillas, José Miguel </li>
<li>Inés González Diánez, Marta</li>
<li>Rodríguez Ruiz, Antonio</li>
</ul>

<ul>
<li> Acuerdos tomados:</li>
<ul>
<li>Acuerdo 2023-04-01: Realización de la wiki del proyecto de github decide-part-zambrano-2</li>
</ul>
</ul>

## ACTA 2023-05
* Fecha: 18/12/2023
* Duración: 19:01 - 20:03
* Asistentes:

<ul>
<li>Chasco Barry, Marco </li>
<li>García Aguilar, Javier </li>
<li>García Casillas, José Miguel </li>
<li>Inés González Diánez, Marta</li>
<li>Rodríguez Ruiz, Antonio</li>
</ul>

<ul>
<li> Acuerdos tomados:</li>
<ul>
<li>Acuerdo 2023-05-01: Realización del video de las features para decide-part-zambrano-2</li>
</ul>
<ul>