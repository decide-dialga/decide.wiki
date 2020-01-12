| Índice |
|-------|
|[Gestión de dependencias](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-la-construcci%C3%B3n-e-integraci%C3%B3n-continua#gesti%C3%B3n-de-dependencias)|
|[Empaquetado](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-la-construcci%C3%B3n-e-integraci%C3%B3n-continua#empaquetado)|
|[Versionado](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-la-construcci%C3%B3n-e-integraci%C3%B3n-continua#versionado)|
|[Proceso de integración utilizado](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-la-construcci%C3%B3n-e-integraci%C3%B3n-continua#proceso-de-integraci%C3%B3n-utilizado)|
|[Herramientas utilizadas](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-la-construcci%C3%B3n-e-integraci%C3%B3n-continua#herramientas-utilizadas)|
|[Indicadores de calidad](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-la-construcci%C3%B3n-e-integraci%C3%B3n-continua#indicadores-de-calidad-de-los-builds-que-ha-utilizado-para-guiar-su-proceso)|

Para garantizar la adecuada gestión de las dependencias del [proyecto Decide](https://github.com/decide-dialga/decide) y evitar problemas en el empaquetamiento del software que se entrega, se deben seguir las recomendaciones que se incluyen en los siguientes apartados.

---
---

## Gestión de dependencias ##

La **gestión de las dependencias** y sus **versiones** es una de las problemáticas de la entrega del código fuente. 

Por este motivo, se hace necesario recoger las pautas a seguir para obtener y mantener los entregables de código fuente de las diferentes iteraciones funcionales que se van a realizar a lo largo de este proyecto. 

Se identifican dos tipos de dependencias, las propias del proyecto y las externas por uso de librerías externas.

#### **requirements.txt**

Como medida principal, las dependencias del proyecto se describirán en el fichero `requirements.txt`. 

#### **librerías externas**

Para hacer uso de librerías externas de `CSS` o `JS`, éstas se incluirán dentro de las carpetas '/decide/static/css' y '/decide/static/js', respectivamente.

---

Tanto para agregar recursos al archivo `requirements.txt` como para incluir librerías a las carpetas `css` y `js`, se procederá acorde a lo descrito en la [`Gestión de incidencias`](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-incidencias), solicitándose la mejora correspondiente al [**coordinador de su módulo**](https://github.com/decide-dialga/decide/wiki) y éste al gestor de la rama `master`.

---
---

## Empaquetado

El empaquetado del código fuente se automatizará con Travis y se configurarán las variables de entorno en la propia aplicación, mientras que las instrucciones de la automatización estarán en el fichero `travis.yml`, de uso común, permitiendo realizar **releases** a los coordinadores en la rama `master`.

De esta manera, un miembro de [decide-dialga](https://github.com/decide-dialga) se encargará de configurar Travis, que en cada push ejecutará el archivo `travis.yml` y servirá para evaluar los pull-requests, previos al merge de ramas.


---
---

## Versionado

Para el versionado se va seguir la siguiente nomenclatura:

`MX-build.Z-YYYY` _Ej. M2-build.84-2019_

- X : El número del milestone.
- Z : El número del build en Travis.
- YYYY : Denota el año cuando se realiza la build.

De esta manera, se consigue una denominación sucesiva y que evidencia el número de contribuciones al proyecto.

---
---

## Proceso de integración utilizado

### Uso de ramas

La descripción de las ramas del sistema se detalla [aquí](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-del-c%C3%B3digo). 

### Merge de ramas

Se desarrollarán **features** y se harán *pull-requests* sobre cada rama principal del submódulo. 

Ejemplo: 

- vis-feature/darkMode: es una feature del módulo visualizer

    Esta rama solicitará mediante *pull-request* su integración hacia la rama principal de su módulo, `vis`, correspondiente al módulo de visualización.

### Travis

Con la configuración descrita en el apartado anterior, en cada *push* se hará un *build* y se ejecutarán los tests, facilitando el análisis y el mantenimiento de los estándares de calidad de código fijados.

### Feat y Fix

Durante la semana, se permitirá desarrollo de nuevas funcionalidades (*feat*) y arreglo de errores (*fix*) de las ramas de los submódulos. Éstas se harán según lo descrito en la [Gestión del Código](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-del-c%C3%B3digo), creando nuevas ramas a partir de la principal del submódulo y generando los correspondientes *pull-requests* de cada rama.

### Ramas master y develop

Los viernes, se realizarán merge de cada feature y fix de los submódulos, a la rama principal del submódulo, dando por concluido el periodo de desarrollo de la iteración.

Posteriormente, se verificará el correcto funcionamiento de cada módulo previo al merge hacia `develop`.

Una vez juntado todo en `develop`, se verificará el correcto funcionamiento de la aplicación completa. Hay dos opciones:
 - si todo funciona correctamente, se procederá a realizar merge a `master`.
 - si se detectan fallos, se abrirán peticiones de cambio y arreglos.

#### **Pull-request de subsistema a develop**

Los coordinadores crearán los pull-request a develop y asignarán la revisión de éstos dos miembros del equipo del subsistema en cuestión.

En el pull-request del subsistema a `develop` se debe indicar de manera escueta, los pasos para probar la funcionalidad implementada.

El viernes, cada subsistema debe tener el pull-request de su rama principal a `develop`. Ese mismo día, los revisores #1 y #2 deben publicar (si ocurriese el caso) las issues correspondientes antes de las 00:00. En caso de que hubiese issues, el subsistema afectado debe solventarlas antes del sábado a las 00:00.

Si el domingo existiensen nuevas issues se comunicarían con alta prioridad al susbistema para arreglarlas antes de las 16:00. (Si hubiese algún tipo de problema no contemplado aquí, se prodecería a gestionar el problema de manera manual).

#### **Pull-request de develop a master**

El pull-request será creado por uno de los coordinadores y tendrá como revisor a otro de los coordinadores de los 
distintos subsistemas. El domingo por la tarde, se procederá a hacer el merge de la rama `develop` a `master` mediante un 
*pull-request* de uno de los coordinadores y deberá ser aceptado por otro coordinador.

#### **Borrar ramas**

Las ramas se eliminarán semanalmente cuando se haga el merge hacia develop (los encargados de eliminarlas serán los coordinadores) cuando todo esté integrado y funcionando. 
Si fuera necesario realizar arreglos sobre una *feature*, se creará una issue asociada y una rama nombrada como *fix*, con el nombre de la feature que arregla.
Ejemplo:
 - **feat**: vis-feature/darkMode
 - **fix**: vis-feature/fixDarkMode

#### **Actualizar ramas de los subistemas**

Una vez que se integra todo en `develop` y se solucionan los conflictos, se hace un merge a `master`. 

Posteriormente, se actualizarán las ramas principales de los módulos con la versión última de `develop`.

El merge de la rama `develop` hacia la rama de cada subsistema se hace el domingo entre las 21:00 y las 00:00, los encargados son los [**coordinadores**](https://github.com/decide-dialga/decide/wiki) de cada subsistema.

---
---

## Herramientas utilizadas

A continuación, se describen las herramientas utilizadas para la gestión de la integración.

### Travis 

Es una herramienta para controlar el servidor de integración continua, mediante el cual se verifica la correcta integración del código generado por los miembros de cada subsistema.

Esta herramienta se configura simultáneamente en los ficheros del proyecto y en la propia web.

La configuración del archivo `travis.yml` permite orquestar la instalación del entorno para ejecutar el software en desarrollo y verificar mediante tests funcionales y unitarios, la correcta ejecución de la aplicación. Al mismo tiempo, permite verificar si el nuevo código es integrable con el existente, en base a los parámetros de configuración de la calidad del código.

En el caso de [decide-dialga](https://github.com/decide-dialga/decide) se ha realizado una configuración de travis para que realice un *build* cada vez que se realice un *push* al repositorio de github.

![Configuración de los builds al realizar push](https://github.com/decide-dialga/decide/blob/master/resources/travis-push-and-branch-config.JPG)

En el caso de que el *push* sea sobre la rama `master`, se generará una release con un `tag` (según se ha indicado en la sección del [versionado](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-la-construcci%C3%B3n-e-integraci%C3%B3n-continua#versionado)) y se creará un `.zip` con el código fuente de la release (según se ha indicado en la sección [empaquetado](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-la-construcci%C3%B3n-e-integraci%C3%B3n-continua#empaquetado)).

Además, en el fichero `travis.yml` se configura un despliegue en heroku de la release generada.

Aquí se muestra una captura del archivo `travis.yml` donde se indican las variables de entorno registradas en la aplicación de travis (ver imagen).

![Variables de entorno](https://github.com/decide-dialga/decide/blob/master/resources/travis-environment-variables.JPG)

```
############################################################
## Variables:                                              #
##                                                         #
## DEPLOY_TRAVIS ------> 1 para activar releases           #
## USER_TRAVIS --------> usuario de github                 #
## EMAIL_TRAVIS -------> email de github                   #
## MILESTONE_TRAVIS ---> número de milestone               #
## NOMBRE_ZIP ---------> decide-dialga                     #
## RAMA_TRAVIS --------> master                            #
## TOKEN_TRAVIS -------> token github.com/settings/tokens  #
## HEROKU_APP_NAME ----> nombre de la app en heroku        #
## HEROKU_API_KEY -----> api key de heroku del usuario     #
############################################################
```

Dentro del fichero `travis.yml` también se configura la ejecución de tests de calidad del código. Para lo cual hemos usado codacy y flake8, seleccionando en cada plataforma, los indicadores de calidad que nos comprometimos a corregir.

### Codacy

Con [codacy](), el grupo se asegurará de que la calidad del código de cada *push* se encuentre dentro del marco de aceptación que ha decidido y especificado en este [documento](). 

Aquí se muestra la configuración de los indicadores de código:

![PyLint Python3](https://github.com/decide-dialga/decide/blob/master/resources/codacy-pylint-pattern-list.JPG)
![Bandit](https://github.com/decide-dialga/decide/blob/master/resources/codacy-bandit-pattern-list.JPG)

En el `README.md` hemos incorporado los badges que provee codacy para reflejar el nivel de calidad del código generado.

![Badges de calidad e integración continua](https://github.com/decide-dialga/decide/blob/master/resources/badges-decide-dialga.JPG)

### Flake8

Con [flake8](), el grupo se asegurará de que la calidad del código de cada *push* se encuentre dentro del marco de aceptación que ha decidido y especificado en este [documento](). 

Esta es la configuración de flake8 en el fichero `travis.yml`

- `flake8 --select E501,E265 . --exit-zero`

NOTA: Posteriormente se eliminará la notación `--exit-zero`, que permite hacer el `build`, ya que no se ha empezado el proceso de limpieza del código.

### Heroku

Es una plataforma para el despliegue de proyectos.

El milestone 3 del proyecto decide del subgrupo decide-dialga, está desplegado [aquí](https://decide-dialga-m3.herokuapp.com/).

Se ha optado por una configuración de despliegue en Heroku desde travis, aprovechando la posibilidad de configurar en **travis.yml** su despliegue. Para ello, cuando se realiacen *push* o *pull-request* en la rama **master**, se ejecutará un build de travis que realizará un *commit* en la rama **production** y posteriormente, empleando la estrategia de despliegue mediante git en heroku, se realizará un *push* hacia el repositorio de heroku, donde se desplegará la aplicación.

---
---

## Indicadores de calidad de los builds que ha utilizado para guiar su proceso

- **Variables no utilizadas:**

    Las variables no utilizadas deben ser eliminadas del código fuente.

- **Imports no utilizadas:**

    Las importaciones no utilizadas deben ser eliminadas del código fuente.

- **Métodos no utilizados:**

    Los métodos no utilizados deben ser eliminados del código fuente.

- **Líneas demasiado largas (<80):**

    Las líneas con una longitud mayor a 79 caracteres deben ser acortadas para estar dentro de este intervalo.

- **hardcoded-default password:**

    Las contraseñas por defecto escritas en el código fuente deben ser eliminadas.

- **Añadir espacio al block-comment (#_):**

    Añadir un espacio en blanco entre la almohadilla # y la primera letra del comentario.

- **Hacer pruebas de nuevas funcionalidades:**

    Los nuevos incrementos funcionales deben tener al menos una prueba creada para obtener una buena cobertura de tests.

---
---