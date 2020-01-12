# Decide-Dialga-Autneticación
* Grupo 18
* ID de opera: [158](http://opera.eii.us.es/egc/public/trabajo/ver/id/158)
* Curso escolar: 2019/2020
* Asignatura: Evolución y gestión de la configuración
* Milestone en el que se entrega la documentación: M3

## Miembros del equipo
| Miembro del equipo                                           | Desempeño                            | Ponderación |
| ------------------------------------------------------------ | ------------------------------------ | ----------- |
| [Ramírez Villalba, Fernando](https://github.com/orgs/decide-dialga/people/fhera)       | Desarrollador                        | 10          |
| [Flores Cabra, Raimundo](https://github.com/orgs/decide-dialga/people/CavernaryBeast) | Desarrollador, revisor y coordinador | 10          |
| [Guerrero Suarez, Francisco Ramón](https://github.com/orgs/decide-dialga/people/fraguerrero) | Desarrollador                        | 8           |
| [Toro Ferreira, Francisco Javier](https://github.com/orgs/decide-dialga/people/JaviToro) | Desarrollador                        | 4           |
| [Rosado Bornes, Victor](https://github.com/orgs/decide-dialga/people/SiiNerGia) | Desarrollador                        | 0           |



* Toro Ferreira, Francisco Javier : 10
* Ramirez Villalba, Francisco José : 10
* Guerrero Suarez, Francisco Ramón : 10
* Rosado Bornes, Victor : 10
* Flores Cabra, Raimundo : 10

## Enlaces de interés:
* [Repositorio de código](https://github.com/decide-dialga/decide) 
* [Sistema desplegado](https://decide-dialga-m3.herokuapp.com/) 
* [Diario del equipo Dialga-Autenticación](https://github.com/decide-dialga/decide/wiki/[auth]-Diario-del-Equipo)

# Apartados del documento
## Índice
1. [Resumen ejecutivo](http://)
2. [Indicadores del proyecto](http)
3. [Integración con otros equipos](http)
4. [Descripción del sistema](http)
5. [Visión global del proceso de desarrollo](http)
6. [Entorno de desarrollo](http)
7. [Gestión de incidencias](http)
8. [Gestión del código fuente](http)
9. [Gestión de la construcción e integración continua](http)
10. [Gestión de liberaciones, despliegue y entregas](http)
11. [Ejercicio de propuesta de cambio](http)
12. [Conclusiones y trabajo futuro](http)

## 1.- Resumen ejecutivo (800 palabras aproximadamente)
Para que este apartado sea lo más explicativo posible, vamos a resumir lo hecho durante todo el proyecto en varios puntos:
1. Consolidación del equipo: Para empezar, lo primero que hicimos fue dedicar tiempo a conocernos entre nosotros. Sabemos que es mucho más fácil trabajar con alguien que conoces que con un desconocido. Por tanto ese fue nuestro primer paso durante el desarrollo del proyecto.

2. Creación de la organización y del repositorio de código: Después, ya que la asignatura le da importancia a la cooperación entre los distintos equipos de un mismo proyecto, nos pusimos en contacto con los demás equipos para ver si querrían cooperar con nosotros. Así fue. Tras esto creamos una organización para todo Decide-Dialga y un mismo repositorio para todos los equipos de trabajo.

3. Comienza el desarrollo: Una vez que todo el tema organizativo y los entornos de desarrollo estaban a punto, nos pusimos manos a la obra. Primero definimos que debía hacer cada equipo y más concretamente cada desarrollador. Una vez que las tareas estuvieron definidas, cada desarrollador se puso manos a la obra. Tambiñen se dejan claras unas pautas, que podemos ver en la Wiki. Algunas pautas son como debemos manejar el código fuente, la gestión de incidencias o como se desplegará el proyecto tras su finalización.

4. Finaliza el desarrollo: Tras la finalización del desarrollo, los coordinadores son los encargados de hacer que todo se acople correctamente y que no haya conflictos entre los trabajos de los diferentes equipos. Una vez se aseguran de esto, se ocupan de desplegar el proyecto y de ultimar los detalles que queden por terminar.

## 2.- Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento 
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- 
[Ramírez Villalba, Fernando](https://github.com/orgs/decide-dialga/people/fhera) | 51 | 09 | +339 | 04 | 06 | Crear el template base para la ruta por defecto, Nueva interfaz de login para adaptarla a la librería allauth, Integración de nuestro login con el módulo de booth. 
[Flores Cabra, Raimundo](https://github.com/orgs/decide-dialga/people/CavernaryBeast) | 50 | 08 | +161 -250 | 00 | 06 | Implementación del backend y de una interfaz de login y signup básica, Integración de GitHub con nuestro login. 
[Guerrero Suarez, Francisco Ramón](https://github.com/orgs/decide-dialga/people/fraguerrero) | 42 | 08 | +180 | 02 | 04 | Ampliación del modelo de User de Auth de Django para soportar emails usados para autenticación con redes sociales,  Adaptación del formulario de registro para incluir emails de redes sociales 
[Toro Ferreira, Francisco Javier](https://github.com/orgs/decide-dialga/people/JaviToro) | 10 | 08      | 40 | 00 | 00 | Implementación de inicio de sesión usando Facebook. 
[Rosado Bornes, Victor](https://github.com/orgs/decide-dialga/people/SiiNerGia) | HH | XX | YY | ZZ | II | Descripción breve 
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve 

### 2.1.- Evidencias de los indicadores

A continuación se muestran enlaces de las evidencias de estos indicadores o la forma de la que se han calculado.

#### 2.1.1.- Cálculo de LoC

Para el cálculo del LoC podemos presentar la siguiente evidencia gracias a comando `git-fame`

```
git-fame
Blame: 100%|#########################################################################################| 1863/1863 [00:26<00:00, 71.64file/s]
Total commits: 130
Total ctimes: 1881
Total files: 1854
Total loc: 153614
| Author           |   loc |   coms |   fils |  distribution   |
|:-----------------|------:|-------:|-------:|:----------------|
| Raimundo         | 71602 |     11 |   1651 | 46.6/ 8.5/89.1  |
| Fernando         | 58855 |     26 |     22 | 38.3/20.0/ 1.2  |
| Sergio           | 16158 |     18 |      3 | 10.5/13.8/ 0.2  |
| fernando         |  6738 |      1 |    141 | 4.4/ 0.8/ 7.6   |
| fraguesua        |    94 |      8 |     12 | 0.1/ 6.2/ 0.6   |
| antnolang        |    47 |      7 |      6 | 0.0/ 5.4/ 0.3   |
| Alberto Guerrero |    35 |      4 |      1 | 0.0/ 3.1/ 0.1   |
| cramersito       |    30 |     10 |      7 | 0.0/ 7.7/ 0.4   |
| carletes         |    30 |      3 |      4 | 0.0/ 2.3/ 0.2   |
| Pedro Gonzalez   |    14 |      1 |      1 | 0.0/ 0.8/ 0.1   |
| Sergio Ortiz     |     4 |      2 |      1 | 0.0/ 1.5/ 0.1   |
| Fernando Ruiz    |     3 |      4 |      1 | 0.0/ 3.1/ 0.1   |
| pedroswe         |     1 |      6 |      1 | 0.0/ 4.6/ 0.1   |
| SiiNerGia        |     1 |      1 |      1 | 0.0/ 0.8/ 0.1   |
| Antonio Nol?     |     1 |     14 |      1 | 0.0/10.8/ 0.1   |
| raimundo         |     1 |      1 |      1 | 0.0/ 0.8/ 0.1   |
| Francisco Javier |     0 |      1 |      0 | 0.0/ 0.8/ 0.0   |
| Javier Garcia    |     0 |      2 |      0 | 0.0/ 1.5/ 0.0   |
| Supremmaer       |     0 |      1 |      0 | 0.0/ 0.8/ 0.0   |
| ferruipli        |     0 |      1 |      0 | 0.0/ 0.8/ 0.0   |
| fraguerrero      |     0 |      2 |      0 | 0.0/ 1.5/ 0.0   |
| ivaperpin        |     0 |      1 |      0 | 0.0/ 0.8/ 0.0   |
| pabpazjim        |     0 |      1 |      0 | 0.0/ 0.8/ 0.0   |
| supremmaer       |     0 |      4 |      0 | 0.0/ 3.1/ 0.0   |
```
Y del comando `git log --author="username" --pretty=tformat: --numstat`, el cual muestra una lista que sigue el siguiente formato:

```
AA EE Archivo
```
- AA: Líneas de código añadidas
- EE: Líneas de códigos eliminadas
- Archivo: Archivo afectado por los cambios

De la tabla anterior se han quitado líneas debido a que hay miembros del equipo que se le han atribuido más líneas de código por haber añadido librerías de terceros, entre otros..., para que el número de líneas de código solo sean aquellas líneas válidas para este indicador.

#### 2.1.2.- Cálculo por miembro

Desglose por miembro y algunos enlaces que van a ayudar 

- **Miembro del equipo:** [Ramírez Villalba, Fernando](https://github.com/orgs/decide-dialga/people/fhera)
  - **Incremento:** Crear el template base para la ruta por defecto, Nueva interfaz de login para adaptarla a la librería allauth, Integración de nuestro login con el módulo de booth.  
  - **Horas**: 52 Horas
  - **Commits**: 12 - [Historial commits](https://github.com/decide-dialga/decide/commits?author=fhera)
  - **LoC**: +339
  - **Tests**: 04
  - **Issues**: 06 - [Issues resueltas](https://github.com/decide-dialga/decide/issues?utf8=✓&q=is%3Aissue+assignee%3Afhera+)
- **Miembro del equipo:** [Flores Cabra, Raimundo](https://github.com/orgs/decide-dialga/people/CavernaryBeast)
  - **Incremento:** Implementación del backend y de una interfaz de login y signup básica, Integración de GitHub con nuestro login.
  - **Horas**: 41 horas (23+1+11+6)
  - **Commits**: 17 [Historial commits](https://github.com/decide-dialga/decide/commits?author=CavernaryBeast)
  - **LoC**: 326++ 97--
  - **Tests:**
  - **Issues**: 8 - [Issues resueltas](https://github.com/decide-dialga/decide/issues?q=is%3Aissue+is%3Aclosed+assignee%3ACavernaryBeast)
- **Miembro del equipo:** [Guerrero Suarez, Francisco Ramón](https://github.com/orgs/decide-dialga/people/fraguerrero)
  - **Incremento:** Ampliación del modelo de User de Auth de Django para soportar emails usados para autenticación con redes sociales,  Adaptación del formulario de registro para incluir emails de redes sociales
  - **Horas**: 27 horas (20+0+3+4)
  - **Commits**: 8 [Historial commits](https://github.com/decide-dialga/decide/commits?author=fraguerrero)
  - **LoC**: +180
  - **Tests:** 02
  - **Issues:** 04 [Historial de issues](https://github.com/decide-dialga/decide/issues?utf8=✓&q=is%3Aissue+assignee%3Afraguerrero+)
- **Miembro del equipo:** [Toro Ferreira, Francisco Javier](https://github.com/orgs/decide-dialga/people/JaviToro)  
  - **Incremento:** Implementación de inicio de sesión usando Facebook.  
  - **Horas**: 60 horas
  - **Commits**: 3 [Historial commits](https://github.com/decide-dialga/decide/commits?author=JaviToro)
  - **LoC**: 240
  - **Tests:** 00
  - **Issues:** Resueltas 00, Asignadas 02 - [Historial de issues](https://github.com/decide-dialga/decide/issues?q=is%3Aissue+is%3Aclosed+assignee%3AJaviToro)
- **Miembro del equipo:** [Rosado Bornes, Victor](https://github.com/orgs/decide-dialga/people/SiiNerGia)
  - **Incremento:** –
  - **Horas**: –
  - **Commits**: –
  - **LoC**:  –
  - **Tests**: –
  - **Issues**: 03?? - [Historial de issues](https://github.com/decide-dialga/decide/issues?q=is%3Aissue+is%3Aclosed+assignee%3ASiiNerGia)



## 3.- Integración con otros equipos

Se ha decidido integrarnos conjuntamente con todos los equipos que conforman Decide-Dialga.

La integración entre los equipos se ha hecho mediante un repositorio común [enlace al repositorio](https://github.com/decide-dialga/decide). Esta integración se ha hecho posible gracias a los coordinadores de cada grupo que han tenido reuniones periódicas para establecer y coordinar correctamente el repositorio.

Dentro del repositorio cada equipo tiene su rama, cada miembro de los equipos tiene su propia rama para sus *feature*, se estableció semanalmente el *merge* hacia *develop* y a *master*. La gestión de está integración se encuentra definida paso a paso en el documento de [Gestión de la construcción e integración continua](https://github.com/decide-dialga/decide/wiki/Gestión-de-la-construcción-e-integración-continua).

Dentro del repositorio se encuentran:

- [decide-dialga-auth](https://github.com/orgs/decide-dialga/teams/decide-dialga-auth) - [Flores Cabra, Raimundo](https://github.com/cavernaryBeast) (coordinador)
- [decide-dialga-visualizer](https://github.com/orgs/decide-dialga/teams/decide-dialga-visualizer) - [Ortiz Aguilar, Sergio](https://github.com/serortagu) (coordinador)
- [decide-dialga-voting](https://github.com/orgs/decide-dialga/teams/decide-dialga-voting) - [Nolé Anguita, Antonio](https://github.com/antnolang) (coordinador)

## 4.- Descripción del sistema 
El proyecto Decide-Dialga es una aplicación de sistema de voto que responde a la necesidad de la toma de decisiones. Dicha aplicación está basada en el framework de Django. El proyecto está subdividido en distintos módulos independientes (ya que cada módulo no depende de un lenguaje especifico y esto facilita las tareas) que están conectados entre sí mediante una API.
En el siguiente esquema se puede ver los módulos que componen Decide.

![](https://i.imgur.com/PIKHBHp.png)

A continuación, describimos la función que realiza cada uno de los módulos:
-	**Auth:** Controla toda la autenticación del sistema y sus votantes, en la primera versión del sistema funcionaba con usuario/contraseña.
-	**Censo:** Controla quién puede votar y quién ha votado, está relacionado directamente con el módulo de Auth.
-	**Votación:** Controla todo lo relacionado a las votaciones: las preguntas, las opciones que puede tener estas mismas, y su tipo de voto (si puede ser simple, de elección múltiple o por peso). Además de controlar el inicio, el fin y el recuento de los resultados de cada votación.
-	**Cabina:** Controla en lugar donde entrará el votante para emitir su voto.
-	**Mixnet:** Módulo encargado de la parte criptográfica. Esté modulo seria una red de ordenadores (1 a n) que generan una clave compartida en la que sólo se podrán descifrar los votos una vez todos se pongan de acuerdo. 
-	**PostProc:** Módulo encargado del postprocesado de los votos, se encargan de desarrollar un resultado coherente al tipo de votación aplicando una serie de reglas necesarias dependiendo del tipo de votación que se ha realizado. Entre sus reglas podemos encontrar las siguientes: simple, ley de paridad o ley de d’Hont, entre otras.
-	**Visualización:** Módulo encargado principalmente del frontend de la aplicación, que se encargará de representar los resultados obtenidos mediante tablas o gráficas de manera visual. 
-	**Store:** Se encarga del almacenamiento de los datos en la base de datos.

Los cambios que hemos realizado son:
* Implementación de una interfaz de Login, SignUp, cambio de contraseña y gestión de emails
* Implementación de plantillas personalizadas para las funcionalidades arriba comentadas
* Modificación del modelo de usuario estandar. Se ha creado un modelo de usuario personalizado con varios emails.
* Integración del sistema con GitHub y con Facebook

## 5.- Visión global del proceso de desarrollo (1.500 palabras aproximadamente)

Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. 

## 6.- Entorno de desarrollo (800 palabras aproximadamente)

debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

## 7.- Gestión de incidencias 

### [Gestión de incidencias](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-incidencias)

## 8.- Gestión del código fuente 

### [Gestión del código](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-del-c%C3%B3digo)

## 9.- Gestión de la construcción e integración continua 

### [Gestión de la construcción e integración continua](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-la-construcci%C3%B3n-e-integraci%C3%B3n-continua)

## 10.- Gestión de liberaciones, despliegue y entregas 

### [Gestión de liberaciones, despliegue y entregas](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-liberaciones,-despliegue-y-entregas)

## 11.- Ejercicio de propuesta de cambio
se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

## 12.- Conclusiones y trabajo futuro
se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega