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
