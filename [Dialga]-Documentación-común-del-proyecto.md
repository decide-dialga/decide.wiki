Dialga es la organización que se va a encargar de evolucionar el software de decide. Ésta organización estará compuesta por cuatro equipos:

- Autorización
- Votación
- Post-procesado
- Visualización

Cada equipo tendrá un representante para realizar las tareas comunes que se describen en este documento. Con el fin de garantizar una mejor colaboración  entre los distintos equipos de trabajo de la organización Dialga, se ha decidido que se seguirá las siguientes indicaciones.


***
***
# Gestión de incidencias
***
# Conceptos generales

Para gestionar las incidencias se utilizarán los mecanismos de _issues_ y _projects_ que ofrece GitHub, de forma que ambas herramientas estén integradas para simplificar el proceso. Tanto las incidencias internas como externas se gestionarán de la misma manera por lo que se usará un etiquetado especial para poder encontrar facilmente aquellas issues que afectan a un módulo determinado.

A continuación se presentan algunos conceptos generales antes de pasar detallar el procedimiento general.

## Tipos de incidencias

Se contemplan varios tipos de incidencias:
* **Errores:** son incidencias que se dan por un mal funcionamiento del sistema desarrollado. Para este tipo de incidencias debe seguirse la siguiente plantilla:

```
Breve descripción del error.

Pasos para reproducir el comportamiento anómalo del sistema:
 1. Ir a la vista de '...'
 2. Hacer click en '...'
 3. En el campo '...' introducir el valor '...'

Descripción del comportamiento esperado

Descripción del comportamiento real del sistema

Información adicional que podría ser útil, por ejemplo:
 - Sistema operativo
 - Navegador
 - Versión del navegador
 - Capturas de pantalla
 - Entorno en el que se ha detectado la incidencia (en local, en Heroku, etc.)
```
* **Solicitud de cambio de funcionalidad:** se solicita alguna nueva funcionalidad o alguna mejora de las ya existentes. Para este tipo de incidencias debe seguirse la siguiente plantilla:

```
Breve descripción de la solicitud de cambio.

Motivo por el que se solicita dicho cambio.

Solución propuesta (pueden ser varias en caso de tener varias alternativas).
```
* **Solicitud de cambio de documentos:** se solicita alguna mejora o ampliación de la documentación ya existente. Para este tipo de incidencias, al tener una complejidad menor, no es necesario seguir una plantilla específica. Aún así debe justificarse correctamente la solicitud de cambio.

Para todo tipo de incidencias, debe procurarse utilizar un título conciso y descriptivo.

## Etiquetado de incidencias

Para clasificar las incidencias correctamente, se utilizarán las etiquetas (_labels_) que ofrece GitHub. En nuestro caso tenemos tres tipos de etiquetas:

* **Etiquetas de estado:** Aparecen de color marrón claro e indican el estado en el que se encuentra la incidencia. 
* **Etiquetas de prioridad:** Aparecen de color naranja e indica la urgencia en solventar la correspondiente incidencia.
* **Etiquetas de alcance:** Indica a qué parte del sistema afecta la incidencia. Aparecen en tres colores diferentes dependiendo de la etiqueta: gris, azul y rosa claro.

## Estado de las incidencias

Las incidencias pueden estar en cuatro estados distintos, para los cuales existe una etiqueta correspondiente:
* **Accepted:** La incidencia se encuentra aceptada, lo que significa que ya hay una persona trabajando sobre ella.
* **Rejected:** La incidencia ha sido rechazada. Esto significa que uno de los desarrolladores ha considerado que la justificación por la que se ha creado no es válida.
* **Needs information:** Este estado solo es válido para las incidencias que hacen referencia a errores en el sistema. Indica que la justificación por la que se ha creado parece ser válida, pero el desarrollador no es capaz de reproducir el comportamiento anómalo, por lo que se necesita más información por parte del usuario.
* **Wontfix:** La justificación por la que se ha creado es válida, pero el impacto es muy bajo o se sale del alcance del proyecto, de forma que no se trabajará sobre ella.

## Prioridad de las incidencias

Las incidencias tienen tres niveles de prioridad. La persona que cree dicha incidencia deberá elegir entre: 
* **HIGH:** La incidencia debe ser abordada en un plazo máximo de 5 días.
* **NORMAL:** La incidencia debe ser abordada en un plazo máximo de 2 semanas.
* **LOW:** La incidencia no es urgente y puede ser abordada en cualquier momento.

Estos plazos indican el tiempo máximo que transcurre desde que se crea la incidencia hasta que es autoasignada por alguno de los miembros de alguno de los equipos. No existe un plazo máximo para solventarlas.

## Alcance de las incidencias

En cuanto al alcance, distinguimos dos tipos de incidencias: las que afectan al código de la aplicación (errores de código) y las que no (incidencias de documentación, errores de configuración docker, etc.). La persona que cree la incidencia debe clasificar su alcance correctamente para que pueda ser procesada de manera ágil.

_Decide_ esta compuesto por pequeños módulos. Las incidencias que afectan al código pueden hacerlo en uno o varios de esos módulos:
* **Módulos huérfanos:** son aquellos módulos que no están directamente mantenidos por ninguno de los equipos: ![Orphan modules](https://github.com/decide-dialga/decide/blob/voting/resources/orphan_modules.png)
* **Módulos activos:** son aquellos módulos que sí están directamente mantenidos por alguno de los equipos: ![Active modules](https://github.com/decide-dialga/decide/blob/voting/resources/active_modules.png)

Las incidencias que no afectan al código directamente solo tienen una posible etiqueta: _other_. Esta aparece en color rosa claro.

# Procedimiento general

## 1. Una persona desea reportar una incidencia
Para ello será necesario crearla en el apartado de _issues_ del repositorio:
* Se debe seguir la plantilla que corresponda en cada caso.
* Debe añadirse al menos una etiqueta de alcance.
* Debe añadirse la etiqueta de prioridad que se considere oportuna.
* Debe añadirse la incidencia al proyecto en cuestión.
* Debe indicarse el milestone al que pertenece la incidencia (M2, M3 o M4).

![Assign project to the issue](https://github.com/decide-dialga/decide/blob/voting/resources/assign_project_issues.png)

Una vez creada la incidencia, se creará automáticamente una tarea asociada a ella en la herramienta _projects_ del repositorio.

## 2. Un desarrollador desea asignarse una nueva tarea
Esta persona debe irse a la herramienta _projects_ del repositorio y buscar una tarea cuyo alcance no corresponda con uno de los módulos ya mantenidos por otros equipos del proyecto. Por ejemplo, una persona del equipo de _voting_ solo puede trabajar en tareas relacionadas con:
* El módulo de voting
* Alguno de los módulos huérfanos
* Incidencia etiquetada con _other_.

Para la elección de la tarea, debe tenerse en cuenta también la propia etiqueta de prioridad, de forma que si hay una tarea con prioridad _HIGH_, no debe elegirse la tarea con prioridad _LOW_, a menos que exista algún impedimento.

Una vez elegida la tarea, el desarrollador debe:
* Autoasignarse a la incidencia correspondiente: ![Self assign issues](https://github.com/decide-dialga/decide/blob/voting/resources/assign_issues.png)
* Mover la tarea a la columna _In Progress_ dentro del tablero Kanban de la herramienta _projects_.
* Realizar un primer análisis de la incidencia y determinar su estado, añadiendole la etiqueta correspondiente.

## 3. Trabajar sobre la incidencia

La persona que creó la incidencia debe estar pendiente del estado de la misma, por si es necesario aclarar algo o aportar información extra. También es posible que la prioridad o el alcance pueda variar a lo largo del tiempo.

En caso de tratarse de una incidencia de errores de código con el estado _needs information_, una vez aclarada, debe actualizarse su estado correctamente a _accepted_, _rejected_ o _wontfix_ antes de cerrarla.

## 4. Solucionar una incidencia

Una vez solucionada una incidencia, hay que cerrarla. Siempre que sea posible, se recomienda cerrar las incidencias mediante los mensajes "Closes #id" en el pie de los commits, para mantener registrado cuál es el commit que soluciona una determinada issue.

Una vez cerrada, la tarea asociada dentro del tablero Kanban de _projects_ se mueve automáticamente a la columna _Done_, por lo que no es necesario ninguna intervención manual.

## 5. La incidencia persiste

Es posible que tras haberse cerrado una incidencia, no se haya solucionado correctamente o se hayan introducido errores. En este caso cualquier persona puede reabrir una incidencia cerrada, la cuál deberá ser resuelta por la misma persona que la cerró.

En este caso la tarea asociada dentro del tablero Kanban de _projects_ se mueve automáticamente desde la columna _Done_ hasta la columna _In Progress_, por lo que en este caso tampoco es necesario ninguna intervención manual.

***
***

## Gestión del código fuente

El repositorio se va a dividir en ramas, de forma que quedaría:

![Gráfica de cómo quedarían las ramas de todos los equipos](https://github.com/decide-dialga/decide/blob/master/resources/Branches.png)

- **master**: Nadie podrá realizar commits directamente en esta rama. Únicamente se permitirán *Pull Requests* desde la rama develop una vez que se estabilicen todos los cambios.
- **develop**: Rama para concentrar todos los cambios de los distintos equipos. Una vez se estabilicen pasaran a la rama master para posteriormente realizar una nueva versión.
- **auth**: Rama específica para el equipo de autorización. A partir de esta rama se realizarán los cambios pertenecientes al equipo creando ramas por cada nueva funcionalidad o cambio.
- **voting**: Rama específica para el equipo de votación. A partir de esta rama se realizarán los cambios pertenecientes al equipo creando ramas por cada nueva funcionalidad o cambio.
- **postproc**: Rama específica para el equipo de post procesado. A partir de esta rama se realizarán los cambios pertenecientes al equipo creando ramas por cada nueva funcionalidad o cambio.
- **vis**: Rama específica para el equipo de visualización. A partir de esta rama se realizarán los cambios pertenecientes al equipo creando ramas por cada nueva funcionalidad o cambio.

![Ejemplo del desarrollo centrado en el equipo de autorización habiendo realizado dos nuevas funcionalidades.](https://github.com/decide-dialga/decide/blob/master/resources/one%20branch%20sample.png)

La persona encargada de realizar la característica pertinente tendrá que hacer una solicitud mediante pull-request a su coordinador del subsistema. Una vez esta persona, o aquellas encargada de comprobar los pull-request, hayan verificado dicha petición, el coordinador realizará el merge a la rama correspondiente a su subsistema. Para ramas generales como develop y master, habrá consenso entre los distintos coordinadores para ver quien realiza dichas mezclas.

En caso de que se necesite cambiar código de otros equipos no mencionados en este documento se realizarán siguiendo los mismos patrones.

##  Plantilla para los commits, pull requests

```
[<tipo>](<equipo>) <Titulo>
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
- **Equipo:** Los valores permitidos serán:
  - **auth:** Para el equipo de autorización.
  - **voting:** Para el equipo de votación.
  - **postproc:** Para el equipo de post procesado.
  - **vis:** Para el equipo de visualización.
  - **all:**  Cuando se realice un pull request desde la rama develop a la rama master.
- **Titulo:** Breve y conciso. Expresa la idea general en una línea. Preferencia por participios, infinitivos y sustantivos.
- **Descripción:** *Campo opcional.* Debe contar con un nivel de detalle suficiente como para que los demás miembros puedan comprender los cambios realizados.
- **Pie:** *Campo opcional.* Indicar las incidencias que se cierran usando el prefijo ***Closes*** y el número de la incidencia precedido por la *#*. Como ejemplo `Closes #431`. Si hay más de una `Closes #231, #132`.

---

> 1. Esta plantilla contiene elementos adaptados de la guía [*Karma - Git Commit Msg*](http://karma-runner.github.io/0.10/dev/git-commit-msg.html)

## Gestión de la construcción e integración continua

## Gestión de liberaciones, despliegue y entregas





