## Gestión de dependencias ##
Para la adecuada gestión de las dependencias del proyecto Decide y evitar problemas en el empaquetamiento del software que se entrega, se deben seguir las recomendaciones que aquí se incluyen.

La gestión de las dependencias y sus versiones es una de las problemáticas de la entrega de un código fuente. Por tanto, para el correcto control de las dependencias del software que se entrega y para que sea fácilmente publicable y reutilizable en el futuro hay que cumplir las siguientes pautas:

Despliegue de las dependencias de un proyecto por parte del equipo de proyecto. Si durante el desarrollo del proyecto se ha configurado el archivo requirements.txt como única fuente de artefactos quiere decir que a lo largo del desarrollo del proyecto se han realizado las oportunas peticiones de actualización del archivo desde el procedimiento definido para tal propósito. Si esto es así no será necesario entregar ninguna dependencia adicional puesto que ya estarán todas en el archivo del repositorio.

En caso que se hayan utilizado otras dependencias, habrá que identificar ese conjunto de dependencias que se aportan desde otros módulos y solicitar una petición de actualización del repositorio de Decide y como indica el procedimiento.
Algunos módulos disponen de un requirements.txt propio para el despliegue y testeo de sus features. En este caso, los proyectos deben solicitar la actualización de las librerías que necesiten al responsable del archivo requirements.txt de la rama master y éste realizar la actualización, y notificar las posibles incidencias que surgieran.

## Empaquetado
Una vez el sistema que se encuentra en la rama _develop_ sin errores, funcional y con los indicadores de calidad con la calificación adecuada, se hará un petición _pull-request_ a la rama _master_. Una vez que esta petición se mezcla a la rama _master_, de manera automática, Travis realizará el empaquetado del sistema con el versionado adecuado.

## Versionado
Para el versionado se va seguir la siguiente nomenclatura:

`MX-build.Z-YYYY` _Ej. M2-build.84-2019_

- X : Denominado el número del milestone.
- Z : El número del build en Travis.
- YYYY : Denota el año cuando se realiza la build.

## Proceso de integración utilizado
Los integrantes del grupo decide-dialga trabaja en ramas hijas de las ramas de vis, auth, post y voting y se crea un rama nueva desde la rama principal de su equipo para trabajar en la issue que tenga asignado o asignada.

Una vez terminado de integrar la issue en la rama, se pide un pull request desde la rama hija a la rama padre de su grupo, donde los encargados de revisarla verán si realizan el pull request o no.

En el pull request o el commit aparece un apartado que indica qué tests ha pasado y cuáles no. Si pasa todos los test, se realiza un build en travis para desplegar el proyecto en heroku.

Con respecto a la integración de las ramas feat/fix den rama de los subsistemas durante la semana, los coordinadores crearán los pull-request a develop y asignarán a estos dos revisores del equipo del subsistema en cuestión.

En el pull-request del subsistema a develop se debe indicar que es lo que debe hacer el revisor (de manera escueta) para probar la funcionalidad implementada

El viernes de cada semana, cada subsistema debe tener el pull-request de su rama a develop. Ese mismo día, los revisores #1 y #2 deben publicar (si ocurriese el caso) las issues correspondientes antes de las 00:00. En caso de que hubiese issues, el subsistema afectado debe solventarlas antes del sábado a las 00:00.

Si el domingo existiensen nuevas issues se comunicarían con alta prioridad al susbistema para arreglarla antes de las 16:00. (Si hubiese algún tipo de problema no contemplado aquí, se prodecería a gestionar el problema de manera manual)

El pull-request será creado por uno de los coordinadores y tendrá como revisor a otro de los coordinadores de los 
distintos subsistemas. El domingo por la tarde, se procederá a hacer el merge de la rama develop a master mediante un 
pull-request de uno de los coordinadores y deberá ser aceptado por otro coordinador.

Las ramas se eliminarán semanalmente cuando se haga el merge hacia develop (los encargados de eliminarlas serán los coordinadores) y todo esté correcto. En caso de que haya que arreglar o añadir alguna mejora, crear la issue con el mismo nombre de feature que la anterior pero en vez de indicar feature, indicar fix.

Una vez que se integra todo en develop y se solucionan los conflictos, se hace un merge a master. Una vez tengamos una versión funcional en master, debe hacerse otro merge a las ramas de equipo para tener los últimos cambios añadidos antes de seguir trabajando.

El merge de la rama master hacia la rama de cada subsistema se hace el domingo entre las 21:00 y las 00:00, los encargados son los coordinadores de cada subsistema.


## Herramientas utilizadas **(ACTUALIZAR)**
**Travis**: Esta herramienta ejecutará las tareas (cuyo conjunto de tareas se llama build). Una vez se hayan ejecutado las tareas, el resultado verificará si las ha pasado o no. Si no ha pasado el build, el resultado será broken, en cambio, si pasa el build, recibiremos un passed. Si el grupo tiene configurado un servidor de despliegue, y el resultado es passed, Travis puede desplegar el proyecto en dicho servidor.

**Codacy**: Con esta[poner esta y el link a la página web de codacy] herramienta, el grupo se asegurará de que la calidad del código de cada pull request esté dentro del marco de aceptación que ha decidido y especificado en el documento [añadir link al apartado donde se especifica esto]. ((PARSEAR EL XML Y EXPLICAR COMO LO HACEMOS))

**Flake8**: Esta herramienta analiza el código fuente del pull request y comprueba la codificación frente au nas pautas de codificación, dando la oportunidad de que el grupo corrija errores antes de realizar el pull a la rama padre. ((PARSEAR EL XML O LO QUE GENERAR Y EXPLICAR COMO LO HACEMOS))


## Indicadores de calidad de los builds que ha utilizado para guiar su proceso
1. **Variables no utilizadas:** Las variables no utilizadas deben ser eliminada del código fuente.
2. **Imports no utilizadas:** Las importaciones no utilizadas deben ser eliminadas del código fuente.
3. **Métodos no utilizados:** Los métodos que no son utilizados o no serán utilizados deben ser eliminados del código de fuente.
4. **Líneas demasiado largas (<80):** Las líneas con una longitud mayor a 79 caracteres deben ser acortadas para estar dentro de este intervalo.
5. **hardcoded-default password:** Las contraseñas por defecto escritas en el código de fuente deben ser eliminadas.
6. **Añadir espacio al block-comment (#_):** Añadir un espacio en blanco entre la almohadilla # y la primera letra del comentario.
7. **Hacer pruebas de nuevas funcionalidades:** Los nuevos incrementos funcionales deben tener al menos una prueba creada para obtener una buena cobertura de tests.