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

## Proceso de integración utilizado **(MEJORAR)**
El equipo de decide-dialga (equipo a partir de este momento) ha decidido emplear la técnica de integración continua “Big Bang”, dicha técnica consiste en la creación de una rama nueva por cada feature o fix que no tenga relación con ninguna otra rama ya creada.

Esta técnica es muy práctica pues, la creación de ramas es algo muy sencillo de hacer y, si se siguen ciertas técnicas (como el nombrado de las ramas o tener un patrón de commits y pull request) el número de problemas disminuyen de forma significativa.

El equipo ha definido una serie de ramas principales, como son la rama `master`, `develop`, y una rama por cada subsistema activo en el proyecto (vis, voting, auth y postproc). Posteriormente, en estas ramas se crean otras ramas implementar nuevas funcionalidades o reparar errores.

En dicha rama, se irán realizando los cambios y, una vez terminado, se realizará un pull request desde la rama vis hija a la rama vis padre. En dicho pull request, estará asignado como reviewers dos personas del módulo y, si no hay problemas y se han pasado los tests, dicha rama podrá ser mezclada a la rama padre.
Una vez por semana, los Project Managers de cada subgrupo se reúnen para mergear cada rama padre (vis, auth, voting y postprocesado) en la rama release.

Pese a hablar de las ventajas de dicha rama, también existe el gran problema de que, se crean muchas ramas y la unión de dichas ramas pueden provocar problemas de merges al haber conflictos entre archivos y que, dichos conflictos ocasionen errores de código.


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