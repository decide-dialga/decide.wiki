## Gestión de dependencias ##
Para la adecuada gestión de las dependencias del proyecto Decide y evitar problemas en el empaquetamiento del software que se entrega, se deben seguir las recomendaciones que aquí se incluyen.

La gestión de las dependencias y sus versiones es una de las problemáticas de la entrega de un código fuente. Por tanto, para el correcto control de las dependencias del software que se entrega y para que sea fácilmente publicable y reutilizable en el futuro hay que cumplir las siguientes pautas:

Despliegue de las dependencias de un proyecto por parte del equipo de proyecto. Si durante el desarrollo del proyecto se ha configurado el archivo requirements.txt como única fuente de artefactos quiere decir que a lo largo del desarrollo del proyecto se han realizado las oportunas peticiones de actualización del archivo desde el procedimiento definido para tal propósito. Si esto es así no será necesario entregar ninguna dependencia adicional puesto que ya estarán todas en el archivo del repositorio.

En caso que se hayan utilizado otras dependencias, habrá que identificar ese conjunto de dependencias que se aportan desde otros módulos y solicitar una petición de actualización del repositorio de Decide y como indica el procedimiento.
Algunos módulos disponen de un requirements.txt propio para el despliegue y testeo de sus features. En este caso, los proyectos deben solicitar la actualización de las librerías que necesiten al responsable del archivo requirements.txt de la rama master y éste realizar la actualización, y notificar las posibles incidencias que surgieran.

## Empaquetado
Una vez el sistema que se encuentra en la rama _develop_ sin errores, funcional y con los indicadores de calidad con la calificación adecuada, se hará un petición _pull-request_ a la rama _master_. Una vez que esta petición se mezcla a la rama _master_, de manera automática, Travis realizará el empaquetado del sistema con el versionado adecuado.

## Versionado **(ACTUALIZAR)**
Para el versionado se va seguir la siguiente nomenclatura:
`vX.Y.Z-Mm Ej. v1.4.5-M3`

- X (denominado gran cambio): Cambios que afectan a los demás subsistemas.
- Y (denominado cambio mediano): Cambios que afectan al propio subsistema o añadir nuevos incrementos funcionales.
- Z (denominado bug fix): Una corrección de código en una función del subsistema.
- m: denota el milestone asociado, este indicador no es secuencial, puede cambiar en cualquier momento según la entrega en el Milestone.

Además, 10 bug fix (“Z”) equivale a un 1 cambio mediano (“Y”) y 5 cambios medianos equivalen a un gran cambio (“X”).
Por lo que el número de "Z" será modulo 10, "Y" es módulo 5 y "X" no tiene módulo, es decir, el valor máximo de “Z” es 9, “Y” es 4 y “X” no tiene valor máximo.  

A continuación se describen algunos ejemplos sin tener en cuenta el milestone asociado:
- Si el proyecto se encuentra en la versión `v1.4.9` y se añade un bugfix pasaría a la versión `v2.0.0` 
- Si el proyecto se encuentra la versión `v1.2.9` y se añade un bugfix pasaría a la versión `v1.3.0`
- Si el proyecto se encuentra la versión `v1.3.4` y se añade un nuevo incremento funcional y un bugfix pasaría a la versión `v1.4.5`

## Proceso de integración utilizado **(COMPLETAR)**

## Herramientas utilizadas **(ACTUALIZAR)**
**Travis**: Esta herramienta ejecutará las tareas (cuyo conjunto de tareas se llama build). Una vez se hayan ejecutado las tareas, el resultado verificará si las ha pasado o no. Si no ha pasado el build, el resultado será broken, en cambio, si pasa el build, recibiremos un passed. Si el grupo tiene configurado un servidor de despliegue, y el resultado es passed, Travis puede desplegar el proyecto en dicho servidor.

**Codacy**: Con esta[poner esta y el link a la página web de codacy] herramienta, el grupo se asegurará de que la calidad del código de cada pull request esté dentro del marco de aceptación que ha decidido y especificado en el documento [añadir link al apartado donde se especifica esto]. ((PARSEAR EL XML Y EXPLICAR COMO LO HACEMOS))

**Flake8**: Esta herramienta analiza el código fuente del pull request y comprueba la codificación frente au nas pautas de codificación, dando la oportunidad de que el grupo corrija errores antes de realizar el pull a la rama padre. ((PARSEAR EL XML O LO QUE GENERAR Y EXPLICAR COMO LO HACEMOS))


## Indicadores de calidad de los builds que ha utilizado para guiar su proceso
1. **Variables no utilizadas:** Las variables no utilizadas deben ser eliminada del código fuente.
2. **Imports no utilizadas:** Las importaciones no utilizadas deben ser eliminadas del código fuente.
3. **Métodos no utilizados: Los métodos que no son utilizados o no serán utilizados deben ser eliminados del código de fuente.**
4. **Líneas demasiado largas (<80):** Las líneas con una longitud mayor a 79 caracteres deben ser acortadas para estar dentro de este intervalo.
5. **hardcoded-default password:** Las contraseñas por defecto escritas en el código de fuente deben ser eliminadas.
6. **Añadir espacio al block-comment (#_):** Añadir un espacio en blanco entre la almohadilla # y la primera letra del comentario.
7. **Hacer pruebas de nuevas funcionalidades:** Los nuevos incrementos funcionales deben tener al menos una prueba creada para obtener una buena cobertura de tests.

