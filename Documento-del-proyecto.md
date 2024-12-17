El documento del proyecto debe ser un documento que sintetice los aspectos del proyecto elegido para su desarrollo con respecto a los temas vistos en clases. 

Debe tener claramente identificados los nombres y apellidos de cada componente, grupo al que pertenecen (1, 2, o 3 mañana o tarde), curso académico, nombre del proyecto (seguir la política de nombres). Use este [[modelo de portada]] para el documento del proyecto y alójelo en su repositorio o en una página del [wiki](https://1984.lsi.us.es/wiki-egc/) de la asignatura.  

Debe ser un documento presentado de manera profesional guardando la forma en los estilos y contenidos y con el máximo nivel de rigor académico y profesional.

Este curso se recomienda que el documento se aloje o bien en el [wiki de la asignatura](https://1984.lsi.us.es/wiki-egc/) o bien en el repositorio del proyecto usando para ello el lenguaje de [markdown](https://guides.github.com/features/mastering-markdown/) que ofrece github. En todo caso, debe ser un documento elaborado en formato [wiki]. 

Tenga en cuenta los siguientes comentarios generales: 

* Siempre diferencie claramente las secciones y subsecciones y para ello use etiquetas de encabezado como las que se disponen en los lenguajes tipo _markdown_

# Apartados del documento 
# Índice
1. [Indicadores del proyecto](#indicadores-del-proyecto)
2. [Resumen ejecutivo](#resumen-ejecutivo-800-palabras-aproximadamente)
3. [Descripción del sistema](#descripción-del-sistema-1500-palabras-aproximadamente)
4. [Entorno de desarrollo](#entorno-de-desarrollo-800-palabras-aproximadamente)
4. [Ejercicio de propuesta de cambio](#ejercicio-de-propuesta-de-cambio)
5. [Conclusiones y trabajo futuro](#conclusiones-y-trabajo-futuro)

El documento del proyecto tendrá (al menos) que sintetizar los siguientes apartados:

# 1 Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item|
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Encina Martínez, Miguel](https://github.com/MiguelEncina) | 35 | 30 | 11131 | ZZ | 9, 10, 11, 12, 35, 43 | Advance filtering
[Castellanos Campaña, Pablo Jesús](https://github.com/Pablo-J-Castellanos) | 25 | 31 | 686 | 8 | 3, 56, 49, 52, 60, 70 | Donwload all datasets, Register developer (Edit profile)
[De Celis Hurtado, Fernando José](https://github.com/ferdehur) | 19 | 16 | 304 | 10 | 6, 51, 53, 54, 55, 65 | Register developer
[Noguera Gonzalez, Héctor](https://github.com/HectorNG480) | 36 | 63 | 2263 | 7 | 4, 24, 38, 47, 57, 58 | Download in different formats, Fakenodo
[Godoy Fernandez, David](https://github.com/Davgodfer) | 21 | 17 | 288 | 6 | 5, 63 | Sign up validation 
[Tortorici Bartús, Daniel](https://github.com/DanTorBar) | 42 | 56 | 3886 | 12 | 1, 26, 27, 31, 40, 44 | Bot integration
**TOTAL** | 178  | 213 | 18.558 | tZZ | 32 | Descripción breve 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Work Item: principal WI del que se ha hecho cargo el miembro del proyecto

# 2 Resumen ejecutivo (800 palabras aproximadamente)
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información: 

## 2.1 Descripción del sistema (1.500 palabras aproximadamente)
Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 

UvlHub es un repositorio de modelos de características en formato UVL siguiendo principios de la ciencia abierta, integrado con Zenodo para un almacenamiento robusto de los datos y para un analisis avanzado de los modelos.

Durante la realización del proyecto de potaje-hub, se han implementado las siguientes propuestas de cambio, recogidas en *work items* (WI):

- **Advance filtering:** en este WI se ha modificado el módulo de explore, ya existente en el proyecto original, que se encargaba de obtener los *datasets* de la base de datos implementando *queries* que soportaban la posibilidad de filtrar dichos *datasets* según autor, título, descripción, afiliación, etc. a través de una entrada de texto; así como por tipos u ordenados de más recientes a más antiguos y viceversa.
A estas opciones de filtrado, se han añadido dos adicionales: por un lado, tenemos el filtrado por número de modelos; y, por otro lado, tenemos el filtrado por número de *features*.  Ambos filtrados están implementados mediante la entrada de un valor númerico implementada en el html de la vista, que se pasa en la petición del método hacia el controlador del archivo routes.js, que a su vez lo pasa al servicio, que lo hace llegar hasta el repositorio donde se combina con el resto de filtrados ya existentes mediante la operación lógica **and**. El método comprueba el valor introducido por el usuario en la entrada, con los valores de las métricas de cada dataset almacenadas en la base de datos.

- **Download all datasets:** Este WI tiene como objetivo facilitar la descarga del contenido de todos los datasets disponibles en uvlhub. Para lograr esto, se implementó un botón denominado "Download All Datasets", el cual permite a los usuarios descargar un archivo comprimido en formato ZIP que contiene todos los archivos de cada dataset disponible.

Al hacer clic en el botón, el sistema recopila y empaqueta automáticamente la información de los datasets en un único archivo ZIP, optimizando así el proceso de descarga y asegurando la disponibilidad de los datos en un formato accesible y portable. Esta funcionalidad resulta especialmente útil para los usuarios que necesitan acceder a grandes volúmenes de información sin tener que descargar cada dataset individualmente, ahorrando tiempo y mejorando la experiencia de usuario.

Además, el archivo ZIP generado mantiene la estructura organizada de los datasets, lo que facilita su posterior manipulación y análisis.

- **Register developer:** gracias a este WI los usuarios pueden ser developer o no. Para empezar se añadieron dos atributos al usuario que son "developer" y "github_user", se decidió junto al profesor que los usuarios que sean developer, puedan poner su nombre de usuario de Github. En la pestaña de sign up se añadió un botón donde se pregunta si quiere ser un usuario developer o no, en caso de marcar la casilla se abre otro recuadro donde se puede poner el nombre de usuario de Github. Tras registrarte, en la pestaña del perfil se indica si eres un usuario developer o no, y en caso afirmativo se muestra el nombre del usuario Github. También se puede editar en la pestaña de edición del perfil ser developer o no, si se desea convertirse en developer se exigirá un nombre de Github y en caso de querer dejar de ser developer, se quitará el usuario de Github.

- **Download in different formats:** Este WI funciona de manera en la que dentro de un especifico dataset, en la parte de archivos nos encontramos un botón adicional que pone Download All y al desplegarlo salen tres opciones para exportar los archivos del dataset a otro formato. Estos formatos son Glencoe, Splot y DIMACS, al pulsar cualquiera de estos botones se nos descargar un zip con los archivos del dataset en el correspondiente formato. El WI se ha hecho mediante el uso de las funciones de exportar a estos formatos en el modulo flamapy.

- **Fakenodo:** El WI de fakenodo hace que al subir un dataset simule que se ha subido a fakenodo y en la parte de uvlhub salga como sincronizado con zenodo. Esto se ha hecho creando primero un deposition.json en Zenodo de manera que sirva como mockup para las funciones dentro del proyecto, se ha modificado las rutas que se hace uso en el services de zenodo para que haga uso de las rutas de fakenodo en vez de las de zenodo. El depositions.json se encuentra a su vez en el proyecto dentro del módulo fakenodo.

- **Sign up validation:**

- **Bot integration:** se vio positiva la implementación de algún tipo de bot externo a la aplicación que de alguna manera aportara alguna ventaja para el uso de uvlhub. Para ello, se decidió valorar la opción de crear un bot en la plataforma de mensajería **Telegram**, debido a su amplia distribución y supuesta baja complejidad.
Después de horas de investigación y desarrollo, se implementó con éxito el bot de Telegram, identificado como @uvlhub_potaje_hub_bot. Este bot permite:
  * Iniciar sesión en el portal de uvlhub.
  * Mostrar la lista de _datasets_ del usuario.
  * Subir _datasets_ y conjuntos de ellos a la plataforma de manera cómoda y práctica.

  La implementación prioriza la accesibilidad y la sencillez de uso, facilitando que los usuarios puedan interactuar con Uvlhub desde cualquier lugar y en cualquier momento. Gracias a esta solución, se mejora notablemente la portabilidad de la plataforma, permitiendo su uso tanto desde smartphones como desde PCs con un mínimo intercambio de mensajes.


## 2.2 Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

### 1. **Política de ramas**
Con respecto a la política de ramas:

- Se dispondrá de una rama ***main*** siempre estable y funcional que contenga la versión de la última *release* del sistema. 
- Por cada tarea que se vaya a realizar agregando nuevas funcionalidades al proyecto se creará una rama ***feature*** a partir de la última versión de la rama ***main.*** Una vez que se haya terminado la funcionalidad, se *mergeará* la *feature* con la *main* mediante una ***pull request*** que tendrá que ser revisada por, al menos, un miembro del grupo que no haya participado en la feature en cuestión. Una vez se complete la ***pull request***, la rama de la *feature* se eliminará automáticamente.
- Para corregir errores o bugs se creará una rama aparte llamada ***hotfix*** a partir de la rama donde se quiera arreglar el error encontrado.

### 2. **Política de *commits***
Con respecto a la política de *commits* se respetará la estructura de ***conventional commits**,* de la forma:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

Donde *type* puede ser:

- **fix**: si se trata de un error o bugs 
- **feat**: en caso de que se añada una nueva funcionalidad.
- **docs**: si es necesario añadir documentación.
- **refactor**: si se realiza alguna tarea de refactorización de código.

Por otro lado, y según el enunciado del proyecto:

- Los *commits* deben hacerse con el mismo nombre de usuario para cada componente del equipo. Si hay N componentes, debe haber N nombres de usuarios. 
- Debe tener un repositorio de código en el que se haya guardado toda la historia del proyecto.
- Debe tener al menos los *commits* que se indican en el enunciado (0,2 *commits* por miembro del equipo y hora) y una participación homogénea de *commits* por parte de todos los componentes del equipo.


### 3. **Política de versionado**
Con respecto al versionado de las etapas del proyecto se va a utilizar un código numérico del tipo X.Y.Z:

- X: Representa que se han incluido cambios de forma que el sistema puede ser incompatible con versiones anteriores del mismo. Es decir, cambios que afecten en gran medida al funcionamiento y uso de la aplicación.
- Y: Debe cambiarse cuando se han incluido funcionalidades nuevas pero que siguen siendo compatibles con versiones anteriores de la aplicación.
- Z: Representa que se han arreglado errores y la nueva versión del sistema sigue siendo compatible con versiones anteriores.

### 4. **Integración continua**
Con respecto a la integración continua, siguiendo el concepto popularizado por Martin Fowler, nos vamos a centrar en 10 principios:

  1. Mantener un único repositorio de código.

  2. Automatizar los build.

  3. Hacer que los build sean auto-testeables.

  4. Todo el mundo hace commit a la línea principal una vez al día. 

  5. Todos los commits deben lanzar un trabajo de integración en una máquina de integración.

  6. Hacer los build rápidos y cortos.

  7. Hacer las pruebas en un clone del entorno de producción.

  8. Hacer que sea fácil para todo el mundo acceder al último ejecutable.

  9. Todo el mundo puede ver lo que está pasando.

   10. Automatizar los despliegues.

Con esto, se pretende conseguir que se produzcan avances diarios y que todos los avances se pongan en común cada cierto tiempo para que se reduzcan los conflictos de merge y se eviten los problemas de integración. Así también conseguimos que todos los días se lance una versión funcional del sistema, lo que incrementa la moral de los trabajadores.

En el proceso, se deben realizar de forma periódica análisis y revisiones de código para detectar bugs o posibles errores que puedan suponer un retraso mayor en un futuro, y poder solucionarlos antes de que se conviertan en problemas críticos para la aplicación.

### 5. **Gestión de conflictos**
Con respecto a la gestión de conflictos, podemos encontrar tres tipos:

- **De organización:** estos se solucionarán con reuniones en las que están presente todos los miembros del equipo en la medida que sea posible. En dichas reuniones se intentará buscar una solución en la que todo el mundo esté de acuerdo. Si aun así esto no es posible, se optará por una solución democrática en la que ganará la decisión votada por la mayoría. Como último recurso, y si se trata de un problema grave, se comunicará el conflicto al profesor que impondrá una solución. El acta de la reunión quedará recogida en el documento de ***Diario del equipo***.

- **De participación:** en caso de que un miembro del grupo deje de trabajar, se le dará una última oportunidad para incorporarse al proyecto mediante un *ultimátum*. Si esto no cambia la situación, se comunicará el hecho con el tutor y el miembro será expulsado del equipo.


- **Técnicos:** si se producen errores que no estamos capacitados para solucionar o para los que no poseemos conocimiento suficiente, estos se comunicarán directamente al tutor especificando cómo se ha llegado al error, en qué modulo de la aplicación, el entorno en el que se ha producido, así como los pasos previos a que se produzca el mismo y los intentos ya realizados para intentar solucionar el error.

### 6. **Gestión de incidencias**
Con respecto a las incidencias, siempre que un miembro del grupo se encuentre con algún bug durante el desarrollo de alguna funcionalidad, este deberá crear una issue haciendo uso de la plantilla implementada en GitHub, indicando claramente el error producido, y los pasos previos realizados, así como la prioridad y la urgencia de la incidencia en cuestión.

### 7. **Ejemplo de cambio**
Pongamos el ejemplo de que queremos añadir una nueva fucionalidad al proyecto que nos ha llegado mediante una solicitud de cambio a través de una issue en GitHub de un usuario como, por ejemplo, añadir una funcionalidad para intercambiar mensajes con los autores de los modelos. El equipo de desarrollo procedería de la siguiente forma:
1. Evaluaría y analizaría el impacto del cambio, etiquetando la issue según la prioridad, la dificultad y rol. La issue permanecería en el repositorio hasta que el equipo considere oportuno abordarla dependiendo del resto de issues y la prioridad de cada una.
2. Una vez que es momento de abordar la issue, se asignaría esta a uno o varios miembros del equipo de desarrollo y se repartiría el trabajo.
3. Los encargados de la issue crearían una nueva rama, a partir de la rama main, que está siempre actualizada y con una versión estable, con el nombre feat-messagebox, por ejemplo.
4. En esa nueva rama, se implementaría toda la funcionalidad y/o mejoras con sus correspondientes tests para asegurarse de que todo funciona correctamente.
5. Una vez que se ha terminado por completo la funcionalidad, se actualiza la rama con el contenido de la rama **main** mediante un pull, en caso de que la rama **main** haya sufrido modificaciones en el proceso, para resolver los posibles conflictos de *merge* en la nueva rama y no en **main** directamente.
6. Una vez que está la rama estable y sin conflictos con todo funcionando, se crea una *pull request* para introducir los cambios en la rama **main**. 
7. Tras comprobar que la *pull request* pasa todos los checks de los *workflows*, la revisión de esta se le asigna a una o varias personas del equipo que **no** hayan trabajado en la implementación de la funcionalidad, comprobando de manera activa que los distintos cambios e implementaciones sean correctos y exento de errores.
8. Si se encuentran errores, el revisor agrega un comentario en la *pull request* solicitando la revisión y arreglo de ese error. Si se trata de un error importante, se crearía, además, una issue con los detalles del fallo.
9. Si todo está en orden, el revisor aprueba la *pull request* y se añadiría el contenido de la funcionalidad definitivamente en la rama **main**. 
10. Posteriormente, y si no se ha realizado antes de manera automática mediante el mensaje de los commits, se cerraría la issue correspondiente agregando un comentario para informar al usuario inicial de la adición de esta nueva funcionalidad.


# 3 Entorno de desarrollo (800 palabras aproximadamente)
Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

Para el entorno de desarrollo se ha utilizado una imagen de Ubuntu obtenida del [repositorio oficial](https://ubuntu.com/download) y las librerías utilizadas y sus respectivas versiones se encuentran contenidas en el documento _requirements.txt_. A continuación, se explican los pasos necesarios para la instalación y puesta en marcha de la aplicación:

## Prerequisites

Antes de ejecutar la aplicación, asegúrate de tener instalado las siguientes librerías:

- [Python 3.12+](https://www.python.org/downloads/)
- [MySQL](https://dev.mysql.com/downloads/)
- [Flask](https://flask.palletsprojects.com/)
- [pip](https://pip.pypa.io/en/stable/)

## Configurando el entorno

1. Clona el repositorio:

   ```bash
   git clone https://github.com/potaje-hub/potaje-hub.git
   
   cd potaje-hub
   ```

2. Crea y activa un entorno virtual:

   ```bash
   python3 -m venv venv

   source venv/bin/activate  # On Windows, use venv\Scripts\activate
   ```

3. Instala las dependencias requeridas:

   ```bash
   pip install -r requirements.txt
   ```

4. Copia el fichero `.env` a partir del ejemplo propuesto:

   ```bash
   rm .env # Si ya tienes un fichero '.env' creado
   cp .env.local.example .env
   ```

   Nota: El fichero '.env' contiene información sensible como credenciales de la base de datos o claves de API. Asegúrate de actualizarlo con los valores apropiados si es necesario.

5. Configura la base de datos:

   - Instala y configura MariaDB:
      ```sudo apt install mariadb-server -y
      sudo systemctl start mariadb
      sudo mysql_secure_installation
      ```

   - Log in en MySQL:
     ```bash
     mysql -u root -p
     ```

   - Crea una nueva base de datos:
     ```sql
     CREATE DATABASE uvlhub;
     ```

   - Crea un usuario y concédele privilegios:
     ```sql
     CREATE USER 'uvlhub_user'@'localhost' IDENTIFIED BY 'uvlhub_password';
     GRANT ALL PRIVILEGES ON uvlhub.* TO 'uvlhub_user'@'localhost';
     FLUSH PRIVILEGES;
     ```

   - Verifica el usuario y la base de datos:
     ```sql
     SHOW DATABASES;
     SHOW GRANTS FOR 'uvlhub_user'@'localhost';
     ```

6. Configura la conexión con la base de datos en el fichero '.env'

   Abre el fichero `.env` y establece las siguientes variables:
   ```env
   MARIADB_HOSTNAME=127.0.0.1
   MARIADB_PORT=3306
   MARIADB_DATABASE=uvlhub
   MARIADB_USER=uvlhub_user
   MARIADB_PASSWORD=uvlhub_password
   ```

7. Aplica las migraciones en la base de datos:

   ```bash
   flask db upgrade
   ```

8. Puebla la base de datos con los datos iniciales:

   ```bash
   rosemary db:seed
   ```

## Ejecuta la aplicación

Una vez que se ha configurado el entorno, ejecuta la aplicación utilizando el comando:

   ```bash
   flask run --host=0.0.0.0
   ```

Esto iniciará el servidor web accesible en el navegador a través de `http://localhost:5000`.

# 4 Ejercicio de propuesta de cambio
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

El ejercicio propuesto será modificar el botón de "Download all" del Work Item "Download all datasets". Se propone simplemente cambiar el color del botón ya que este ejercicio se enfoca más en la gestión de la configuración y como trataremos dicho cambio.

# 5 Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega

Como conclusión, el trabajo realizado en este proyecto, ha sido muy lucrativo para aprendizaje de todos los miembros del equipo de desarrollo. En este proyecto hemos aprendido la importancia del cómo se deben hacer las cosas y la necesidad de establecer unas pautas a seguir para que todos los integrantes del equipo funcionen siguiendo el mismo flujo de trabajo de modo que se facilite la coordinación y la compenetración, reduciendo eficazmente el número de conflictos que pueden llegar a aparecer a lo largo del proyecto. 

Durante el desarrollo del proyecto el equipo ha ido mejorando en estas competencias y se ha visto el progreso con el paso de las semanas en la implementación de tareas de integración continua, automatización o elaboración de plantillas. También hemos experimentado el proceso de madurez dentro del equipo de desarrollo y de como, a través de la comunicacion y el respeto, se ha conseguido que todos trabajemos para alcanzar un objetivo común y podamos finalizar con las tareas propuestas por la asignatura.

De cara a implementaciones futuras para este proyecto, hemos pensado en algunas propuestas de mejora que podrían resultar interesantes y útiles de cara al producto final:
- Implementación de un buzón de intercambio de mensajes entre usuarios, o añadir comentarios directamente a los autores de los modelos.
- Mejora del aspecto visual de la plataforma, pues es bastante básico y podría ser bastante más atractivo a la vista.
 