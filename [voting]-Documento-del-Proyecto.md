# Decide-Dialga-Votación
* Grupo 2
* ID de opera: 168
* Curso escolar: 2019/2020
* Asignatura: Evolución y gestión de la configuración
* Milestone en el que se entrega la documentación: M3

## Miembros del equipo (en orden alfabético según apellido): escala de 1 al 10 con el esfuerzo hecho en el proyecto (10 mayor implicación, 1 menor implicación)
* [Apellidos, Nombre](https://github.com/user)
* [Apellidos, Nombre](https://github.com/user)
* [Apellidos, Nombre](https://github.com/user)
* [Apellidos, Nombre](https://github.com/user)
* [Apellidos, Nombre](https://github.com/user)

## Enlaces de interés:
* [Repositorio de código](https://)
* [Sistema desplegado](https://)
* [Otros enlaces de interés](https://)

# Apartados del documento

## 1.- Resumen ejecutivo (800 palabras aproximadamente)
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información: 

## 2.- Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve 
[Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve 
[Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve 
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

## 3.- Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración: 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 

## 4.- Descripción del sistema (1.500 palabras aproximadamente)
se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 

## 5.- Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. 

## 6.- Entorno de desarrollo (800 palabras aproximadamente)
debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

## 7.- Gestión de incidencias (1.500 palabras aproximadamente)
se describirá el proceso de gestión de incidencias que ha seguido en el proyecto. También deberá enlazar partes de su proyectos donde se evidencie que ha seguido ese proceso. 

La gestión de incidencias debería contener explícitamente dos apartados. Uno de cómo se han gestionado la incidencias internas y otro el cómo se han gestionado y se ofrece protocolo para gestionar las incidencias externas tanto las recibidas como las que se reporten a otros subsistemas. Las internas son aquellas incidencias relacionadas con el propio equipo, las externas son aquellas que se gestionan con el resto de equipos del proyecto.

Cuando una incidencia esté relacionada con un _commit_, señalar el _commit_ dentro de la propia incidencia y viceversa. 

Céntrese en los aspectos particulares de su proyecto en concreto:
* Guía de cómo y cuándo crear incidencias: dé enlaces concretos a ejemplos que se puedan ver en su repositorio de cómo ha seguido esas guías.
* Plantilla(s) que ha usado para la gestión de incidencias
* Elementos de las incidencias: prioridad, estado, tipo, roles

En este apartado sería ideal que pudiera tener un ejemplo de una incidencia que haya gestionado y que haya dado lugar a un proceso de depuración y cómo, usando el proceso definido, pudo solventarla. 

## 8.- Gestión del código fuente (1.500 palabras aproximadamente)
En todo proyecto de desarrollo informático existen diversas técnicas de gestión del código fuente que nos permite realizar un control y gestión de las distintas versiones que han tenido los ficheros existentes.

La gestión del código fuente es igual para todos los subsistemas que componen el proyecto Decide-Dialga ya que es un apartado que ha sido coordinado y que se le ha puesto especial enfasis para su correcto desarrollo por su nivel de importancia. 

A continuación se va a realizar una explicación de cómo se ha llevado a cabo este apartado dentro del subsistema votación:

Para este proceso, se ha seguido con el habitual flujo de trabajo de Git. Dicho flujo establece que debe haber dos ramas principales: `master `y `develop`.
* Master: Contiene una versión estable del proyecto preparado para su puesta en producción. Nadie puede realizar ningún commit hacia dicha rama, sólo se podrá crear _Pull Requests_ para su posterior revisión.
* Develop: Contiene una versión del código que debe ser comprobada antes de su puesta en producción. Al igual que ocurre con la rama `master`, ningún miembro del equipo podrá realizar un commit, sólo _Pull Requests_.

Una vez tenemos estas dos ramas principales del proyecto, se crea un rama por cada subsistema del proyecto, en nuestro caso hemos creado un rama llamada `voting` que contendrá una versión estable de cada una de las nuevas funcionalidades o mejoras desarrolladas. A su vez por cada nueva funcionalidad o mejora que se quiera realizar sobre el código existente, se va a crear una rama que debe seguir el siguiente patrón: 
> [subsistema]-feature/[nombre de la funcionalidad/mejora]

Un ejemplo de rama de mejora para el subsistema voting sería:

> voting-feature/senate_candidates_input

Los desarrolladores realizarán un commit a su rama `feature` una vez por semana mínimo desde que empiezan a desarrollar dicha funcionalidad. Los commits deben seguir el siguiente patrón (ejemplo para nuestro subsistema):

```
[<tipo>](voting) <Titulo>
# Línea en blanco
<Descripción>
# Línea en blanco
<Pie>
```
- **Tipo:** Los valores permitidos serán:
  - **feat:** Nuevas funcionalidades.
  - **fix:** Reparaciones de bugs.
  - **docs:** Cambios en documentación.
  - **style:** Formateo, falta de `;` por ejemplo, pero sin cambios en el código.
  - **refactor:** Refactorización del código.
  - **test:** Nuevos tests, refactorizar los existentes. Sin cambios en el código de producción.
- **Titulo:** Breve y conciso. Expresa la idea general en una línea. Preferencia por participios, infinitivos y sustantivos.
- **Descripción:** *Campo opcional.* Debe contar con un nivel de detalle suficiente como para que los demás miembros puedan comprender los cambios realizados.
- **Pie:** *Campo opcional.* Indicar las incidencias que se cierran usando el prefijo ***Closes*** y el número de la incidencia precedido por la *#*. Como ejemplo `Closes #431`. Si hay más de una `Closes #231, #132`.

Un ejemplo real siguiendo la plantilla de commits sería el siguiente [38a95c9](https://github.com/decide-dialga/decide/commit/38a95c9e7e925e7c26b39e2e98c988cbebb35984):
![image](https://user-images.githubusercontent.com/36482719/72211404-11365400-34cb-11ea-9421-a5d0650b68ac.png)

Una vez desarrollada la nueva funcionalidad o mejora por parte del desarrollador, debe realizar un _Pull Request_ a la rama del subsistema del que forma parte, dichos _Pull Requests_ deben seguir la misma plantilla que para los commits. Tras crearlo, los miembros del equipo encargados de la revisión comprobarán que cumplen con los estándares previstos y que pasen las comprobaciones de integración contínua y de calidad del código. Por último y tras aceptar los cambios, el coordinador del subsitema realizará el merge de la rama `feature `a la rama `voting`. Cabe destacar que el encargado de la nueva funcionalidad o mejora, tras hacer merge de su rama `feature `a la rama `voting `, debe comprobar el correcto funcionamiento del código implementado en la última rama. 

Ejemplo de [pull request](https://github.com/decide-dialga/decide/pull/125) creado desde la rama voting:

![image](https://user-images.githubusercontent.com/36482719/72211530-3c21a780-34cd-11ea-818e-9bfc13e20f18.png)

El coordinador de la rama `voting` será el encargado de crear los _Pull Requests_ de dicha rama a `develop`, los revisores de estos se irán rotando entre los encargados de las revisiones de los _Pull Requests_ de los subsistemas. Tras el visto bueno, se volverá a crear un último _Pull Requests_ de `develop `a `master` siguiendo la misma línea de revisiones que en `develop`, este último paso se dará tras revisar por parte de los subsistemas el correcto funcionamiento de sus mejoras en la rama `develop`.

Para terminar, tras llevar los cambios a `master`, se eliminarán las ramas `features` para evitar que se almacenen ramas "muertas" en el repositorio.

Se deja una referencia a la gestión del código común a todos los subsistemas que componen el proyecto Decide-Dialga donde podrá encontrar el proceso detallado de las pautas que se deben adoptar para llevar unas buenas prácticas.

[Gestión del código del proyecto Decide-Dialga](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-del-c%C3%B3digo)

## 9.- Gestión de la construcción e integración continua (1.500 palabras aproximadamente)
Se explicarán los procesos, técnicas y herramientas para la gestión de la construcción e integración continua del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto: 
* Proceso de integración continua que usa
* Herramientas que está usando para dar soporte a ese proceso
* Cuáles son los (al menos) 5 indicadores de calidad de los builds que ha utilizado para guiar su proceso. De detalles sobre este aspecto. 

## 10.- Gestión de liberaciones, despliegue y entregas (1.500 palabras aproximadamente)
Se explicarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto: 
* Proceso definido para las liberaciones con un apartado explícito de cómo ha elegido la licencia de software para su proyecto
* Proceso definido para el despliegue
* Proceso definido para las entregas
* Política de nombrado e identificación de los entregables

## 11.- Ejercicio de propuesta de cambio
se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

## 12.- Conclusiones y trabajo futuro
Durante la realización de las mejoras correspondientes en el proyecto Decide durante el curso 2019-2020 se han desarrollado diversos retos a la hora de abordar la coordinación entre todos los subsistemas existentes en Decide-Dialga. Estos retos han servido como aprendizaje para futuros proyectos ya que se ha tenido que estar en constante comunicación con numerosos coordinadores que, a su vez, han tenido que trasladarles a sus equipos la información oportuna. 

Otro de los puntos de aprendizaje ha sido la visión global que se obtiene a la hora de realizar una modificación en el proyecto, teniendo que realizar todo el proceso desde la apertura de la incidencia en GitHub hasta su puesta en producción, así como todo lo relativo a gestión del código, esta última como punto importante al haber tanto subsistemas involucrados en el proyecto.

Para terminar, se detallan una serie de mejoras para trabajos futuros en el subsistema Votación.
1. Personalización de las URLs. El administrador podrá editar la URL de las votaciones que cree. Un ejemplo de esta mejora sería cambiar la url de votación existente (http://10.5.0.1:8000/booth/<id_votacion>/) por otra más intuitiva (http://10.5.0.1:8000/booth/VotaciónTest/)
2. Cambiar la vista de administración de votaciones para que sea más amigable.
3. Implementar la opción de respuesta booleana (Sí/No) en la vista de administración para así evitar tener que escribir en las respuestas dichas opciones.
4. Restringir que sólo pueda haber una pregunta por votación.
