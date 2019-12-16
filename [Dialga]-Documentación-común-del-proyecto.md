Dialga es la organización que se va a encargar de evolucionar el software de decide. Ésta organización estará compuesta por cuatro equipos:

- Autorización
- Votación
- Post-procesado
- Visualización

Cada equipo tendrá un representante para realizar las tareas comunes que se describen en este documento. Con el fin de garantizar una mejor colaboración  entre los distintos equipos de trabajo de la organización Dialga, se ha decidido que se seguirá las siguientes indicaciones.

## Gestión de incidencias

Para gestionar las incidencias se utilizará el mecanismo de issues de GitHub. A continuación se describe en un diagrama el procedimiento estándar para tratar dichas incidencias:

![Issues management diagram](https://github.com/decide-dialga/decide/blob/voting/resources/issues_management.png)

### Abrir nueva incidencia

Al abrir una nueva incidencia puede seguirse la siguiente plantilla para asegurar una buena calidad de la información proporcionada:

```
Breve descripción de la incidencia que se quiere notificar.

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
Una vez escrito el texto, es necesario marcarla con la etiqueta correspondiente para indicar a qué modulo afecta. Existe una etiqueta por módulo (voting, booth, auth, etc.) y una etiqueta extra llamada **other**, pensada para abrir incidencias que no afectan directamente a ningún módulo (incidencias de documentación, errores de despliegue, etc.).

### Asignación de las incidencias

Para agilizar el proceso, las asignaciones se hará de manera autónoma. Los desarrolladores podrán buscar las incidencias que afectan al módulo al que están encargado gracias a las etiquetas y podrán ver si corresponde a alguna de las funcionalidades que él ha desarrollado.

Para mejorar la búsqueda, las etiquetas correspondiente a los módulos huérfanos tienen el color gris, para que los encargados de mantener dichos módulos puedan buscar las incidencias más fácilmente. Asímismo, la etiqueta **other** tiene un color distinto a todas las demás etiquetas, ya que todos los integrantes de decide-dialga deben estar atentos a este tipo de incidencias.

### Estados de las incidencias

Tal y como se puede intuir en el diagrama anterior, las incidencias pueden tener cuatro estados diferentes:
- **Accepted:** Se ha confirmado la incidencia y se va a proceder a solucionarla.
- **Rejected:** La incidencia notificada por el usuario no es una incidencia real. Un ejemplo de esto podría ser un mal uso del sistema por parte del usuario.
- **Needs information:** No se puede reproducir la incidencia y es necesario información adicional como por ejemplo el sistema operativo, la versión del navegador, etc.
- **Wontfix:** Se ha confirmado la incidencia pero el impacto es muy bajo o se sale del alcance del proyecto, de forma que no se trabajará sobre ella.

Existe una etiqueta por cada uno de estos estados, de forma que el desarrollador que tenga asignada la incidencia es el responsable de mantener el estado correcto en cada momento.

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





