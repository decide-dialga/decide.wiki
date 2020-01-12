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

## Pull-request de subsistema a develop: 
Los coordinadores crearán los pull-request a develop y asignarán a estos dos revisores del equipo del subsistema en cuestión.

En el pull-request del subsistema a develop se debe indicar que es lo que debe hacer el revisor (de manera escueta) para probar la funcionalidad implementada

El viernes de cada semana, cada subsistema debe tener el pull-request de su rama a develop. Ese mismo día, los encargados(revisores) #1 y #2 deben publicar (si ocurriese el caso) las issues correspondientes antes de las 00:00. En caso de que hubiese issues, el subsistema afectado debe solventarlas antes del sábado a las 00:00. 

Si el domingo existiensen nuevas issues se comunicarían con alta prioridad al susbistema para arreglarla antes de las 16:00. (Si hubiese algún tipo de problema no contemplado aquí, se prodecería a gestionar el problema de manera manual)

## Pull-request de develop a master: 
El pull-request será creado por uno de los coordinadores y tendrá como revisor a otro de los coordinadores de los distintos subsistemas.

El domingo por la tarde, se procederá a hacer el merge de la rama develop a master mediante un pull-request de uno de los coordinadores y deberá ser aceptado por otro coordinador.

## Eliminación de ramas feature
Las ramas se eliminarán semanalmente cuando se haga el merge hacia develop (los encargados de eliminarlas serán los coordinadores) y todo esté correcto. En caso de que haya que arreglar o añadir alguna mejora, crear la issue con el mismo nombre de feature que la anterior pero en vez de indicar feature, indicar fix.

## Actualización de las ramas de cada subsistema.

Una vez que se integra todo en develop y se solucionan los conflictos, se hace un merge a master. Una vez tengamos una versión funcional en master, debe hacerse otro merge a las ramas de equipo para tener los últimos cambios añadidos antes de seguir trabajando.

El merge de la rama master hacia la rama de cada subsistema se hace el domingo entre las 21:00 y las 00:00, los encargados son los coordinadores de cada subsistema.

## Utilización de etiquetas para los pull-request.

Las etiquetas en los pull-request serán obligatorias desde cada rama del subsistema a develop. Dentro de la rama del subsistema será opcional.

## Formato para las ramas feature.

> subsistema-feature/descripcionFeautre

> subsistema-fix/descripcionFeature

## Pull-request no pasa las revisiones.

En caso de que el pull-request no supere las pruebas, mediante comentarios en el mismo pull-request se indica el problema y se arregla, para que la comunicación sea rápida y fluida.

El pull-request se actualiza automáticamente al hacer un nuevo commit, por lo tanto no es necesario cerrarlo y volverlo a abrir.

---


> 1. Esta plantilla contiene elementos adaptados de la guía [*Karma - Git Commit Msg*](http://karma-runner.github.io/0.10/dev/git-commit-msg.html)