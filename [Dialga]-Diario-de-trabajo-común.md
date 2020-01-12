***
/// EL ACTA DE ARRIBA SE DEBE SIMPLIFICAR ///
***
# Acta de reunión: 29/12/2019

Basándonos en el Issue abierto por nuestro compañero antnolang, hemos llevado a cabo una reunión con el fin llegar a un acuerdo respecto a los distintos puntos listados en el Issue.

Los puntos a discutir son los siguientes:

* ## Definir cuándo deben hacerse los merge desde las ramas de equipo a develop y desde develop a master.

Cada pull-request debe tener una linea descriptiva de cada incremento o funcionalidad implementada. Vamos a examinar los dos tipos de pull-request que usaremos.
### 1. Pull-request de subsistema a develop: 
Los coordinadores crearán los pull-request a develop y asignarán a estos dos revisores del equipo del subsistema en cuestión.

En el pull-request del subsistema a develop se debe indicar que es lo que debe hacer el revisor (de manera escueta) para probar la funcionalidad implementada

El viernes de cada semana, cada subsistema debe tener el pull-request de su rama a develop. Ese mismo día, los encargados(revisores) #1 y #2 deben publicar (si ocurriese el caso) las issues correspondientes antes de las 00:00. En caso de que hubiese issues, el subsistema afectado debe solventarlas antes del sábado a las 00:00. 

Si el domingo existiensen nuevas issues se comunicarían con alta prioridad al susbistema para arreglarla antes de las 16:00. (Si hubiese algún tipo de problema no contemplado aquí, se prodecería a gestionar el problema de manera manual)

### 2. Pull-request de develop a master: 
El pull-request será creado por uno de los coordinadores y tendrá como revisor a otro de los coordinadores de los distintos subsistemas.

El domingo por la tarde, se procederá a hacer el merge de la rama develop a master mediante un pull-request de uno de los coordinadores y deberá ser aceptado por otro coordinador.

* ## Aclarar si deben eliminarse las ramas feature subidas en el repositorio y cuándo.

Las ramas se eliminarán  semanalmente cuando se haga el merge hacia develop (los encargados de eliminarlas serán los coordinadores) y todo esté correcto. En caso de que haya que arreglar o añadir alguna mejora, crear la issue con el mismo nombre de feature que la anterior pero en vez de indicar feature, indicar fix.

* ## Actualización de las ramas de cada subsistema.

Una vez que se integra todo en develop y se solucionan los conflictos, se hace un merge a master. Una vez tengamos una versión funcional en master, debe hacerse otro merge a las ramas de equipo para tener los últimos cambios añadidos antes de seguir trabajando.

El merge de la rama master hacia la rama de cada subsistema se hace el domingo entre   las 21:00 y las 00:00, los encargados son los coordinadores de cada subsistema.

* ## Utilización de etiquetas para los pull-request.

Las etiquetas en los pull-request serán obligatorias desde cada rama del subsistema a develop. Dentro de la rama del subsistema será opcional.

* ## Formato para las ramas feature.

> subsistema-feature/descripcionFeautre

> subsistema-fix/descripcionFeature

* ## Pull-request no pasa las revisiones.

En caso de que el pull-request no supere las pruebas, mediante comentarios en el mismo pull-request se indica el problema y se arregla, para que la comunicación sea rápida y fluida.

El pull-request se actualiza automáticamente al hacer un nuevo commit, por lo tanto no es necesario cerrarlo y volverlo a abrir.

* ## Documentación común y propia.

Tendremos unos documentos comunes a todos los equipos, que será vinculada a los documentos propios de cada subsistema.

A parte, cada subsistema tendrá documentación propia.

Las reuniones entre subsistemas deberán quedar reflejadas en el documento actual.

* ## Decisión sobre post-procesado.

Se ha contactado con ellos de todas las formas posibles y no han mostrado interés por su parte. Se les dará una fecha límite para ponerse en contacto y volver a trabajar en equipo. Dicha fecha será el domingo 29 de diciembre de 2019.

***
/// EL ACTA DE ARRIBA SE DEBE SIMPLIFICAR ///
***
# Resumen de total de reuniones comunes empleadas en Decide-Dialga
* Total de reuniones: 5
* Total de reuniones presenciales: 4
* Total de reuniones virtuales: 1
* Total de tiempo empleado en reuniones presenciales: 1.7 horas
* Total de tiempo empleado en reuniones virtuales: 2.5 horas

# Actas de acuerdos de las reuniones en las que se tomaron decisiones importantes
## ACTA 2019-10-23
* Asistentes: Los miembros de los equipos de Decide-Dialga que asistieron a la clase de teoría del día 23/10/2019, en el que se incluyen los cuatro coordiandores.
* Acuerdos tomados:
  * **Acuerdo 2019-10-23.A1:** Elección del tipo de votación en el que nos centraremos: Votaciones para el senado.
  * **Acuerdo 2019-10-23.A2:** Confirmar la intención de integración de todos los equipos de Decide-Dialga.

## ACTA 2019-10-30
* Asistentes: Los miembros de los equipos de Decide-Dialga que asistieron a la clase de teoría del día 30/10/2019, en el que se incluyen los cuatro coordiandores.
* Acuerdos tomados:
  * **Acuerdo 2019-10-30.A1:** Métricas de estilo seleccionadas para mantener en el proyecto.
  * **Acuerdo 2019-10-30.A2:** Se pretende configurar Codacy y Flake8 para que en el caso de que alguna de las métricas seleccionadas tenga lugar, el build de Travis sea cancelado.

## ACTA 2019-11-13
* Asistentes: Los miembros de los equipos de Decide-Dialga que asistieron a la clase de teoría del día 13/11/2019, en el que se incluyen los cuatro coordiandores.
* Acuerdos tomados:
  * **Acuerdo 2019-11-13.A1:** Se decide definitivamente que se mantendrá un único repositorio que contiene una rama por cada equipo (_voting_, _auth_, _postproc_ y _vis_) y las ramas _develop_ y _master_.
  * **Acuerdo 2019-11-13.A2:** Se decide definitivamente que se creará una rama _feature_ por cada funcionalidad implementada y debe integrarse en las ramas correspondientes (_feature_ &#8594; _rama-subsistema_ &#8594; _develop_ &#8594; _master_) a través de pull-requests que deben ser revisados por integrantes de todos los equipos de Decide-Dialga.

## ACTA 2019-11-20
* Asistentes: Los miembros de los equipos de Decide-Dialga que asistieron a la clase de teoría del día 20/11/2019, en el que se incluyen los cuatro coordiandores.
* Acuerdos tomados:
  * **Acuerdo 2019-11-20.A1:** Cada equipo será responsable de sus propios tests funcionales y de modelos.
  * **Acuerdo 2019-11-20.A2:** Las pruebas de carga y de vistas serán consensuadas cuando el proyecto esté en un estado más avanzado. Cuando llegue dicho momento, se acuerda realizar una reunión en la que se deciden cuáles son los tests que se harán y como se repartirán entre los distintos equipos de Decide-Dialga.

## ACTA 2019-12-31
* Duración: 2 horas y 30 minutos.
* Asistentes: Ortiz Aguilar, Sergio; Nolé Anguita, Antonio.
* Acuerdos tomados:
  * **Acuerdo 2019-12-31.A1:** Sacar release M2
  * **Acuerdo 2019-12-31.A2:** Repartir issues de indicadores de calidad (Codacy y Flake8) [Documento con reparto](https://shorturl.at/KNORW)
  * **Acuerdo 2019-12-31.A3:** Organizar distintas M3:
    - Release1 (3-5 de enero): Vis. 
    - Release2 (10-12 de enero): Voting. 
    - Release3 _Provisional_  (13-15 de enero): Auth.
* Empezar a realizar test comunes la semana del 6-12 de enero.

## ACTA 2020-01-05
* Duración: 1 horas y 30 minutos.
* Asistentes: Ortiz Aguilar, Sergio; Flores Cabra, Raimundo.
* Acuerdos tomados:
  * **Acuerdo 2020-01-05.A1:** Revisar y reparar conflictos del merge de develop a master
  * **Acuerdo 2020-01-05.A2:** Sacar release primera semana M3

## ACTA 2020-01-12
* Duración: 1 horas y 30 minutos.
* Asistentes: Ortiz Aguilar, Sergio; Flores Cabra, Raimundo; Nolé Anguita, Antonio.
* Acuerdos tomados:
  * **Acuerdo 2020-01-12.A1:** Revisar y reparar conflictos del merge de develop a master
  * **Acuerdo 2020-01-12.A2:** Sacar release segunda semana M3
