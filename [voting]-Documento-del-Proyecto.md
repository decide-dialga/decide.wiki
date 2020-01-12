# Decide-Dialga-Votación
* Grupo 2
* ID de opera: 168
* Curso escolar: 2019/2020
* Asignatura: Evolución y gestión de la configuración
* Milestone en el que se entrega la documentación: M3

## Miembros del equipo (en orden alfabético según apellido): escala de 1 al 10 con el esfuerzo hecho en el proyecto (10 mayor implicación, 1 menor implicación)
* [Albalat Heredia, Carlos](https://github.com/cramersito) 10
* [Nolé Anguita, Antonio](https://github.com/antnolang) 10
* [Ruiz Pliego, Fernando Manuel](https://github.com/ferruipli) 10

## Enlaces de interés:
* [Repositorio de código](https://github.com/decide-dialga/decide)
* [Sistema desplegado](https://decide-dialga-m3.herokuapp.com/)
* [Diario del equipo](https://github.com/decide-dialga/decide/wiki/%5Bvoting%5D-Diario-del-Equipo)

# Apartados del documento

## 1.- Resumen ejecutivo 
Los cambios del proyecto se han centrado en especializar el sistema para llevar a cabo las votaciones para el Senado. Empezamos el proyecto con un sistema muy genérico para hacer votaciones de diversos tipos. Sin embargo, esta generalidad hacía que hubiera casos de uso que fueran más trabajosos de lo que podrían ser o que existieran modelos de datos que permitían estados que no eran consistentes para el caso concreto de votaciones para el Senado.

Para este proyecto se presupone que se recibirá un listado con todos los candidatos de todos los partidos políticos para cada una de las provincias. Estos candidatos son los elegidos en base a unas elecciones primarias en cada uno de los partidos políticos. La principal funcionalidad implementada gira en torno a esto: crear las votaciones de forma automática a partir de un fichero de candidatos para el Senado.

Todos estos cambios se han llevado a cabo en consonancia con otros tres equipos en los que cada uno se ha centrado en un módulo concreto del sistema Decide. En nuestro caso, nos hemos centrado en el módulo de Voting.

Por otro lado, se han seguido una pautas comunes entre todos los equipos en cuanto a la gestión de incidencias (sección 3), de gestión del código (sección 4), y gestión de integración (sección 5) y despliegue continuo (sección 6).

### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Albalat Heredia, Carlos](https://github.com/cramersito) | 40 | [13](https://github.com/decide-dialga/decide/commits/voting?author=cramersito) | 187 | 1 | [3](https://github.com/decide-dialga/decide/issues?utf8=%E2%9C%93&q=is%3Aissue+author%3Acramersito+) | Eliminación de votos asociados a una votación
[Nolé Anguita, Antonio](https://github.com/antnolang) | 63.59 | [19](https://github.com/decide-dialga/decide/commits/voting?author=antnolang) | 224 | 0 | [9](https://github.com/decide-dialga/decide/issues?utf8=%E2%9C%93&q=is%3Aissue+author%3Aantnolang) | Procesamiento del fichero de candidatos para el senado
[Ruiz Pliego, Fernando Manuel](https://github.com/ferruipli) | 50 | [18](https://github.com/decide-dialga/decide/commits/voting?author=ferruipli) | 193 | 4 | [4](https://github.com/decide-dialga/decide/issues?utf8=%E2%9C%93&q=is%3Aissue+author%3Aferruipli+) |  Procesamiento del fichero de candidatos para el senado
**TOTAL** | 153.59  | 50| 604 | 4 | 16 | 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos
Se ha realizado una integración completa con todos los subsistemas que conforman el equipo Decide-Dialga. Estos subsistemas son: 

* [Auth](https://github.com/decide-dialga/decide) 
* [Visualización](https://github.com/decide-dialga/decide)

Esta integración conforma desde la compartición del repositorio de código así como de Documentos comúnes y guías que han servido como pasos para realizar el proceso de manera conjunta y similar, siguiendo por parte de todos una misma línea.

A continuación, se referencia a la Documentación común de todos los equipos las cuales se han seguido durante todo el proceso:

[Documentación común Decide-Dialga](https://github.com/decide-dialga/decide/wiki/%5BDialga%5D-Diario-de-trabajo-com%C3%BAn)

## 2.- Descripción del sistema 
se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 

El subsistema Voting se encarga de la administración de los votos, preguntas y respuestas.

Comentar que  Voting está relacionado con prácticamente todas los demás subsistemas de Decide, ya que al testear Voting se realiza prácticamente todo el proceso de la aplicación. Empezando por la creación de la propia votación hasta el recuento de los votos almacenados(posprocesado). 

Los cambios realizados son los siguientes:

1. Introducir las votaciones del senado mediante un fichero creado previamente, el cual es procesado y como resultado crea las votaciones necesarias. 

2. Método auxiliar para comprobar que efectivamente el fichero cumple con los requisitos comprendidos en el pliego de condiciones mencionado en el siguiente apartado de este documento.

3. Eliminación de votos asociados a una votación eliminada previamente.

4. Denegar la opción de poder crear un censo cuyo atributo voting_id no exista.

5. Corregir un bug que al asignarles el mismo id a dos questionoption, en cabina se comportaba de manera inusual sin saber que questionoption debe seleccionar.

6. Arreglar métricas de Codacy.

7. Al crear una votación te redirije a un formulario para introducir el fichero excel creado previamente.



## 3.- Visión global del proceso de desarrollo 
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. 


Para la recopilacion de requisitos hemos acudido a la wiki de la asignatura, de manera mas concretatamente en el pliego de condiciones del proyecto. Éste pliego se puede encontrar en el siguiente [link](https://1984.lsi.us.es/wiki-egc/index.php/Pliego_de_condiciones_del_proyecto_19-20).

Para la parte de implementación el entorno de desarrollo usado se explica en el siguiente apartado de este documento. Pero siendo más concisos el framework utilizado ha sido Django para realizar la implementación y las pruebas. En el caso de las pruebas se ha acompañado de las herramientas travis y codacy vistas en esta asignatura.

Para la documentación, se ha hecho uso de la wiki del repositorio decide-dialga.

Para el despliegue y el mantenimiento se ha hecho uso del software Heroku visto también en la asignatura y explicado con mayor certeza más abajo en este mismo documento.






## 4.- Entorno de desarrollo 
Los miembros del equipo han optado por usar sistemas operativos basados en GNU/Linux. La mayoría de los miembros han usado _Oracle Virtual Box 5.2.28_ donde se han instalado
_Ubuntu Server 18.04 LTS_ , uno de los integrantes al usar de manera local una distribución de Linux llamada _Manjaro 18.1.4_ ha optado por realizar los desarrollos en dicho sistema.

En todos estos sistemas operativos se han instalado las siguientes herramientas:

* Python 3

`sudo apt install python3`

* [Visual Studio Code IDE](https://code.visualstudio.com/)
* [Pycharm 2019.2](https://www.jetbrains.com/pycharm/download/#section=linux) y [Pycharm 2019.3.1](https://www.jetbrains.com/pycharm/download/#section=linux)
* [PostgreSQL](https://www.postgresql.org/)

Pasos para su instalación:
1. `sudo apt update`
2. `sudo apt install postgresql postgresql-contrib`

* [Git](https://git-scm.com/download/linux)

Pasos para su instalación:

1. `apt-get install git`

Configuramos nuestra cuenta:

1. `git config --global user.name "user_name"`
2. `git config --global user.email email@domain.com`
 
Tras instalar todas las anteriores herramientas, es momento para traernos el repositorio de código donde se almacena el proyecto a nuestra máquina de desarrollo. Para este caso, vamos
a hacer un `clone` del repositorio actual usando el comando:

`git clone https://github.com/decide-dialga/decide.git`

Una vez obtenidos todos los archivos del proyecto, pasamos a ejecutar nuestro proyecto, para esto,
podemos usar dos herramientas: [Docker](https://www.docker.com/) o [Entornos Virtuales](http://docs.python.org.ar/tutorial/3/venv.html).

### Docker
Si nos decantamos por usar Docker, debemos de seguir esta [guía](https://www.digitalocean.com/community/tutorials/como-instalar-y-usar-docker-en-ubuntu-16-04-es) 
donde nos explica como instalarlo. Una vez instalado, realizamos las siguientes acciones:

1. Nos movemos al directorio `docker` usando:
`cd docker' 
2. Levantamos el contenedor docker usando:
`docker-compose up -d`
3. Tras esto, podemos acceder al proyecto poniendo la url
`http://10.5.0.1:8000/admin`

### Entornos Virtuales
Para desplegar Decide en el entorno virtual lo primero que debemos hacer es:

1. Crear un espacio virtual

 `python3 -m venv <myenvname>`

2. Cambiar a un espacio virtual

`source bin/activate`

3. Creamos en el directorio decide/decide un archivo local_settings.py con estructura similar a esta:

![image](https://user-images.githubusercontent.com/36482719/72225284-f4aa2280-3583-11ea-9c77-b9fbcef4447f.png)

4. Tras esto, debemos de instalar las dependencias que están el fichero _requirements.txt_ existente en el directorio raíz del proyecto:

`pip install -r requirements.txt`

5. A continuación debemos crear la base de datos con postgres:

`sudo su - postgres`

`psql -c "create user decide with password 'decide'"

`psql -c "create database decide owner decide"

6. Tras esto realizaremos las migraciones:

`python ./manage.py makemigrations`

`python ./manage.py migrate`

7. Para terminar, creamos un super-usuario y ejecutamos el servidor:

`python ./manage.py createsuperuser`

`python ./manage.py runserver` 

## 5.- Gestión de incidencias 
se describirá el proceso de gestión de incidencias que ha seguido en el proyecto. También deberá enlazar partes de su proyectos donde se evidencie que ha seguido ese proceso. 

La gestión de incidencias debería contener explícitamente dos apartados. Uno de cómo se han gestionado la incidencias internas y otro el cómo se han gestionado y se ofrece protocolo para gestionar las incidencias externas tanto las recibidas como las que se reporten a otros subsistemas. Las internas son aquellas incidencias relacionadas con el propio equipo, las externas son aquellas que se gestionan con el resto de equipos del proyecto.

Cuando una incidencia esté relacionada con un _commit_, señalar el _commit_ dentro de la propia incidencia y viceversa. 

Céntrese en los aspectos particulares de su proyecto en concreto:
* Guía de cómo y cuándo crear incidencias: dé enlaces concretos a ejemplos que se puedan ver en su repositorio de cómo ha seguido esas guías.
* Plantilla(s) que ha usado para la gestión de incidencias
* Elementos de las incidencias: prioridad, estado, tipo, roles

En este apartado sería ideal que pudiera tener un ejemplo de una incidencia que haya gestionado y que haya dado lugar a un proceso de depuración y cómo, usando el proceso definido, pudo solventarla. 

## 6.- Gestión del código fuente
En todo proyecto de desarrollo informático existen diversas técnicas de gestión del código fuente que nos permite realizar un control y gestión de las distintas versiones que han tenido los ficheros existentes.

La gestión del código fuente es igual para todos los subsistemas que componen el proyecto Decide-Dialga ya que es un apartado que ha sido coordinado y que se le ha puesto especial enfasis para su correcto desarrollo por su nivel de importancia.

A continuación se va a realizar una explicación de cómo se ha llevado a cabo este apartado dentro del subsistema votación:

Para este proceso, se ha seguido con el habitual flujo de trabajo de Git. Dicho flujo establece que debe haber dos ramas principales: `master `y `develop`.

* Master: Contiene una versión estable del proyecto preparado para su puesta en producción. Nadie puede realizar ningún commit hacia dicha rama, sólo se podrá crear Pull Requests para su posterior revisión.
* Develop: Contiene una versión del código que debe ser comprobada antes de su puesta en producción. Al igual que ocurre con la rama master, ningún miembro del equipo podrá realizar un commit, sólo Pull Requests. 

Una vez tenemos estas dos ramas principales del proyecto, se crea un rama por cada subsistema del proyecto, en nuestro caso hemos creado un rama llamada `voting`que contendrá una versión estable de cada una de las nuevas funcionalidades o mejoras desarrolladas. A su vez por cada nueva funcionalidad o mejora que se quiera realizar sobre el código existente, se va a crear una rama que debe seguir el siguiente patrón: 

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
Un ejemplo real siguiendo la plantilla de commits sería el siguiente [38a95c9](https://github.com/decide-dialga/decide/commit/38a95c9e7e925e7c26b39e2e98c988cbebb35984):
![image](https://user-images.githubusercontent.com/36482719/72211404-11365400-34cb-11ea-9421-a5d0650b68ac.png)

Una vez desarrollada la nueva funcionalidad o mejora por parte del desarrollador, debe realizar un Pull Request a la rama del subsistema del que forma parte, dichos Pull Request deben seguir la misma plantilla que para los commits. Tras crearlo, los miembros del equipo encargados de la revisión comprobarán que cumplen con los estándares previstos y que pasen las comprobaciones de integración contínua y de calidad del código. Por último y tras aceptar los cambios, el coordinador del subsitema realizará el merge de la rama `feature `a la rama `voting`. 

Ejemplo de [pull request](https://github.com/decide-dialga/decide/pull/125) creado desde la rama voting:

![image](https://user-images.githubusercontent.com/36482719/72211530-3c21a780-34cd-11ea-818e-9bfc13e20f18.png)

El coordinador de la rama `voting `será el encargado de crear los _Pull Requests_ de dicha rama a `develop`, los revisores de estos se irán rotando entre los encargados de las revisiones de los _Pull Requests_ de los subsistemas. Tras el visto bueno, se volverá a crear un último _Pull Requests_ de `develop`a `master` siguiendo la misma línea de revisiones que en `develop`, este último paso se dará tras revisar por parte de los subsistemas el correcto funcionamiento de sus mejoras en la rama `develop`.

Para terminar, tras llevar los cambios a `master`, se eliminarán las ramas `features `para evitar que se almacenen ramas "muertas" en el repositorio.

Se deja una referencia a la gestión del código común a todos los subsistemas que componen el proyecto Decide-Dialga donde podrá encontrar el proceso detallado de las pautas que se deben adoptar para llevar unas buenas prácticas.

[Gestión del código del proyecto Decide-Dialga](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-del-c%C3%B3digo)

## 7.- Gestión de la construcción e integración continua 

En el siguiente [link](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-la-construcci%C3%B3n-e-integraci%C3%B3n-continua), aparece toda la información acerca de este apartado, en la que se han fijado todos los integrantes del repositorio decide-dialga. 

## 8.- Gestión de liberaciones, despliegue y entregas
Para el despliegue de nuestro proyecto se usará la herramienta Heroku, la cual es una empresa que ofrece "Plataformas como servicios" y nos permite despreocuparnos de tareas de mantenimiento de infraestructura (por ejemplo de aprovisionamiento y administración de servidores) de las soluciones que ofrecen "Infraestructura como Servicio" (Amazon EC2).

### Licencia de Software
Heroku tiene como base de su sistema operativo [Debian](https://es.wikipedia.org/wiki/Debian) o, en la nueva plataforma, el sistema basado en Debian [Ubuntu](https://es.wikipedia.org/wiki/Ubuntu). Es capaz de soportar diversos lenguajes de programación como PHP, Java, Python,etc. Para desplegar nuestro proyecto funcionando correctamente, esta herramienta nos proporciona "piezas fundamentales" para el modelo de arquitectura llamadas Dynos los cuales están basados en contenedores Linux. Cada dyno se aisla del resto por lo que los comandos que se ejecutan no afectan a otros. Todo esto se almacena en un archivo denominado _Procfile _ que veremos más adelante.

Por último, Heroku nos proporciona de manera gratuita una serie de productos que son de gran ayuda para el despligue, el que usamos para nuestro proyecto se denomina Heroku Postgres necesario para nuestra base de datos.

### Proceso definido de despliegue
El despliegue de nuestro proyecto en Heroku se realiza cuando se mergean todos los cambios de los distintos subsistemas que conforman Decide-Dialga en la rama master.

Lo primero que hay que realiza para desplegar nuestro proyecto en Heroku es registrarnos en su página web. Tras iniciar sesión en la plataforma, podemos ver un dashboard con los proyectos que tenemos desplegados.

![image](https://user-images.githubusercontent.com/36482719/72223961-fcae9600-3574-11ea-877e-c381e90615da.png)

La comunicación de nuestro proyecto con Herok puede hacerse a través de dos vías: desde su página web o desde la terminal.

Si optamos por la primera opción, debemos de crear una nueva app en Heroku:

![image](https://user-images.githubusercontent.com/36482719/72223970-0b954880-3575-11ea-93de-929746b1ab74.png)

A cotinuación asociamos nuestra cuenta de GitHub con la plataforma, seleccionando luego el proyecto que queremos desplegar junto con la rama que queremos coger. Cabe destacar que existe la opción Wait for CI to pass before deploy que nos permite esperar a que se hayan pasado todas las pruebas de integración continúa, en nuestro caso de Travis, con éxito antes de desplegar:

![image](https://user-images.githubusercontent.com/36482719/72223978-21a30900-3575-11ea-8250-3c00bd8dc273.png)

Tras esto ya tenemos desplegada nuestra aplicación.

Si por el contrario optamos conectar nuestra aplicación a través de la terminal, lo primero que debemos hacer es instalar [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli#download-and-install) en nuestro sistema operativo. A continuación, debemos de crear nuestra aplicación, para ello, ejecutaremos el comando:

`heroku create "app name"`

Añadiendo un nuevo remote para nuestra app:

`heroku git:remote -a "app name"`

Una vez hecho esto, se ha creado nuestra aplicación. Lo que nos queda es configurar una serie de archivos que nos permiten enviar nuestro proyecto a heroku. Para ello, debemos de crear un archivo llamado _Procfile _ en el directorio raíz de nuestro proyecto. En este archivo se define:

* El servidor web de tu aplicación
* Distintos procesos de "workers"
* Un proceso singleton (e.g. relog, semaforos, ...)
* Tareas a ejecutar antes de lanzar el despliegue.

Para nuestra aplicación Decide nos basta con que Heroku realice estos pasos para hacer release:

```
% prepara el repositorio para su despliegue. 
release: sh -c 'cd decide && python manage.py migrate'
% especifica el comando para lanzar Decide
web: sh -c 'cd decide && gunicorn decide.wsgi --log-file -'
```

El siguiente paso es dirigirnos al directorio decide/decide y modificar el archivo `settings.py` con los siguientes cambios:

```
BASEURL = 'https://<url de la aplicación en Heroku>'

APIS = {
    'authentication': BASEURL,
    'base': BASEURL,
    'booth': BASEURL,
    'census': BASEURL,
    'mixnet': BASEURL,
    'postproc': BASEURL,
    'store': BASEURL,
    'visualizer': BASEURL,
    'voting': BASEURL,
}

import django_heroku
django_heroku.settings(locals())
```

Por último, sólo queda añadir dos dependencias en el archivo _requirements.txt_:

```
django-heroku
gunicorn
```

Tras configurar nuestro archivo, podemos enviar nuestro despliegue usando el comando:

`git push heroku master`

Si queremos conectarnos a nuestra aplicación en Heroku ejecutamos:

`heroku run -a YOUR APP NAME "sh -c 'cd decide && python manage.py createsuperuser'"`

### Proceso definido de entregas e identificación de las mismas
Cada una de las entregas se corresponde con una versión estable del proyecto, como se ha comentado en el apartado **Gestión del código fuente** estas versiones estables se almacenarán en la rama `master`. Una vez se haya conseguido estabilizar, se realizará un empaquetado atomatizado del código utilizando la herramienta Travis y se configurarán las variables de entorno previamente en la propia aplicación, mientras que las instrucciones de la automatización estarán en el fichero `travis.yml` situado en el directorio raíz del proyecto, permitiendo realizar releases a los coordinadores en la rama `master`.

Con respecto al versionado, otro elemento común a todos los equipos que conforman Decide-Dialga, se realizará siguiendo la nomenclatura:

`MX-build.Z-YYYY` _Ej. M2-build.84-2019_

* X: Número del milestone.
* Z: El número del build en Travis
* YYYY: Año en el que se realiza el build.

## 10.- Ejercicio de propuesta de cambio

En este apartado se presenta un ejercicio como propuesta concreta de cambio en la que a partir de un cambio que se requiera, se explica paso por paso lo que hay que realizar para llevar a cabo dicho cambio.

Dicho esto, una propuesta de cambio suponiendo que el mismo usuario la va a realizar seguirá el siguiente proceso:

1. Un usuario realiza una issue especificando el cambio y una breve descripción del mismo. Se la autoasigna a él mismo, indica mediante las labels al subsistema que pertenece, la prioridad y el estado de ésta. Señalando también al proyecto y milestone que pertenece.

2. Una vez realizados los cambios, pushea los cambios a su rama en la que está trabajando para solventar esa issue. 

3. Realiza una pull-request de su rama donde está trabajando esta funcionalidad a la del subsistema para el que se está realizando este cambio.

4. Asigna como revisores a los consensuados por el equipo(en nuestro coso @ferruipli y @cramersito).

5. Estos comprueban que todo esté correcto. En caso afirmativo se realiza el mergeo a la rama del subsistema(voting), en otro caso, uno de los revisores creará una issue para resolver el problema del pull-request, asignando al usuario como responsable.

6. Repetir hasta que se pueda mergear.

## 11.- Conclusiones y trabajo futuro
Durante la realización de las mejoras correspondientes en el proyecto Decide durante el curso 2019-2020 se han desarrollado diversos retos a la hora de abordar la coordinación entre todos los subsistemas existentes en Decide-Dialga. Estos retos han servido como aprendizaje para futuros proyectos ya que se ha tenido que estar en constante comunicación con numerosos coordinadores que, a su vez, han tenido que trasladarles a sus equipos la información oportuna. 

Otro de los puntos de aprendizaje ha sido la visión global que se obtiene a la hora de realizar una modificación en el proyecto, teniendo que realizar todo el proceso desde la apertura de la incidencia en GitHub hasta su puesta en producción, así como todo lo relativo a gestión del código, esta última como punto importante al haber tanto subsistemas involucrados en el proyecto.

Para terminar, se detallan una serie de mejoras para trabajos futuros en el subsistema Votación.
1. Personalización de las URLs. El administrador podrá editar la URL de las votaciones que cree. Un ejemplo de esta mejora sería cambiar la url de votación existente (http://10.5.0.1:8000/booth/<id_votacion>/) por otra más intuitiva (http://10.5.0.1:8000/booth/VotaciónTest/)
2. Cambiar la vista de administración de votaciones para que sea más amigable.
3. Implementar la opción de respuesta booleana (Sí/No) en la vista de administración para así evitar tener que escribir en las respuestas dichas opciones.
4. Restringir que sólo pueda haber una pregunta por votación.
