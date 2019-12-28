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