# DESARROLLO DE APLICACIONES Y SERVICIOS
## Informe Proyecto Final

Ignacio Bayón Jiménez-Ugarte  
Adrián López-Lanchares Echezarreta  
Carlos Mazuecos Reíllo

## Contenido

1. Introducción  
2. Presentación stake holders casos de uso  
3. Explicación de la solución implementada  
   3.1 Películas  
   3.2 Usuario  
   3.3 Rating  
   3.4 Página Web  
       3.4.1 Funcionalidades usuario no registrado  
       3.4.2 Funcionalidades usuario registrado  
4. Diseño técnico  
   4.1 Arquitectura Backend  
   4.2 Arquitectura Frontend  
   4.3 Workflow en GitHub  
   4.4 Dependencias Utilizadas  
5. Repartición de tareas  
6. Manual de uso  
7. Resultado de cada iteración: demo (vídeo o pantallazo de lo conseguido)  

## Introducción

El objetivo de esta práctica final será el de crear una aplicación web completa que tratará sobre películas. Se ha creado un frontend y un backend para crear esta aplicación. En esta web el administrador de la página web se encargará de crear las películas para que los usuarios las puedan buscar y otorgar una calificación. Se han utilizado para desarrollar la aplicación React para el frontend y Django para el backend. Además se han implementado unos tests para comprobar el correcto funcionamiento de la página y se ha hecho uso de GitHub como flujo de trabajo basado en integración y despliegue continuo.

## Presentación stake holders casos de uso

Esta aplicación se puede utilizar para ver diferentes películas y poder tener información sobre ellas que pueda ser relevante antes de verla. Es posible que el cliente también quiera explorar películas de directores cuyo trabajo ya han disfrutado en el pasado. También filtrar por años o descripción que podría ser útil en caso de no acordarse exactamente del nombre de la película. Por último el hecho de poder puntuar películas y ver las puntuaciones que los usuarios le dan resulta también bastante útil para crear una comunidad de cinéfilos.

## Explicación de la solución implementada

### Películas

Las películas serán creadas por el usuario administrador en el backend con el uso de Django. Se le pasará un título de película, director, año de publicación, descripción y se le podrá pasar una imagen relacionada con la portada de la película. Cuando se cree cada película, a esta se le asociará automáticamente un id. Las películas podrán ser calificadas por los usuarios y se mostrará también la puntuación media que se le ha dado a la película.

### Usuario

El usuario se creará con un nombre, teléfono, email y contraseña. Cuando se cree también se le asociará automáticamente un id.

### Rating

Los usuarios desde la página web podrán darle una calificación a una película. Cuando se seleccione una película en caso de que haya un usuario registrado, aparecerán 5 estrellas con las que se podrá otorgar una nota a dicha película. Cada usuario podrá hacer un único rating a la película y esta calificación se guardará con un id asociado. Cada vez que dicho usuario entre en una película, le aparecerán 5 estrellas vacías (si no ha puntuado todavía dicha película) o con el número de estrellas rellenas con la última calificación que le haya otorgado anteriormente. Cada vez que el usuario haga click en el número de estrellas, el rating se cambiará.

### Página Web

#### Funcionalidades usuario no registrado

Los usuarios invitados podrán observar la lista completa de películas y buscar películas por título, descripción y género. Una vez seleccionada una película, se podrá entrar a su página para obtener toda la información que tiene la página sobre la película: título, género, descripción, director, año de lanzamiento, una imagen de la portada y la puntuación media que le han dado los usuarios a la película. Los usuarios invitados podrán registrarse para ser usuarios de la página web creando un usuario y tener acceso a otras funcionalidades.

#### Funcionalidades usuario registrado

Además de todas las funcionalidades mencionadas, los usuarios una vez registrados tendrán acceso a nuevas funcionalidades. En primer lugar, existirá una página que tendrá toda la información del usuario y permitirá que se modifique esta en caso de que se desee. Por otro lado, se permitirá cuando se visite la página de una película calificarla. Por último, se podrá cerrar y eliminar sesión si se quiere.

## Diseño técnico

### Arquitectura Backend

Para realizar el servidor backend que atenderá a las consultas realizadas por el frontend utilizamos una arquitectura Django MTV (Modelo-Vista-Template). Mediante Django creamos los modelos necesarios para los Usuarios, Películas y Ratings. Estos modelos se almacenan en la base de datos del servidor como tablas y se usarán para posteriormente realizar consultas CRUD sobre esos datos.

El modelo relacional de la base de datos es el siguiente:
![foto1](https://github.com/IgnacioBayon/MovieCatalog/assets/96118921/1ec4b0bf-b6b7-4350-a06f-2e03444412d1)


#### Esquema de los modelos Django

Las películas y usuarios se almacenan de manera normal en la base de datos. Sin embargo, el modelo de los Ratings tiene como claves foráneas los IDs del usuario que puso el rating y de la película que está valorando. De esta manera, guardamos de forma ordenada todos los datos necesarios en la base de datos. Cabe destacar que a la hora de crear un nuevo rating (dados un usuario y una película) se actualiza automáticamente el valor 'global_rating' de esa película. De esta manera, las puntuaciones de las películas se muestran dinámicamente según se añaden nuevos ratings a esa película. Además, en caso de borrar una película o un usuario, se borrarán automáticamente de la base de datos todos los ratings de esa película o ese usuario específico.

Para interactuar con estos modelos se han creado todas las Views de Django necesarias para realizar operaciones CRUD sobre ellas, además de consultas más avanzadas como filtrado por título, género, descripción o rating en películas. En cuanto al modelo Usuario, se definen 4 views diferentes: Registro, Login, Get/Edit y Logout. La view Get/Edit sirve para poder obtener los datos de un usuario así como editarlos e incluso borrarlos si así se desea.

Las views para interactuar con el modelo Film son similares ya que existen views para Crear, Editar y Obtener datos y otra para obtener una lista de todas las películas. Esta última se utiliza en la página principal del proyecto donde se muestran todas las películas. Además, esta view tiene la funcionalidad de poder filtrar películas por título, género, descripción y rating mínimo.

Finalmente, se definen Vistas para interactuar con los ratings. Se implementan 3: Creación de ratings, Obtención de todos los ratings y obtención de un rating específico. La razón de implementación de esta última vista fue puramente para motivos de depuración para comprobar la correcta creación de ratings. Además, se pueden añadir parámetros de búsqueda a la hora de buscar todas las películas para que nos devuelva solamente ratings de una película o un usuario en específico.

Se implementan tests para comprobar la correcta funcionalidad de todas estas vistas y modelos. Estos tests se encuentran en los archivos tests.py de cada una de las aplicaciones del servidor backend (users y films). Se han tenido en cuenta todas las posibilidades a la hora de crear los tests para comprobar que el servidor funciona como se espera bajo cualquier circunstancia.

### Arquitectura Frontend

El frontend ha sido desarrollado utilizando React, que permite crear una página web dinámica que trabaje con el servidor backend para traer al usuario las funcionalidades que desee. Este frontend de React tiene varios endpoints que dividen el esquema de la página para facilitar la navegación por esta. A continuación, se muestra un diagrama con el esquema de navegación de la página web:
![foto2](https://github.com/IgnacioBayon/MovieCatalog/assets/96118921/06902e58-fea2-4cb3-b016-d3a6a7d569dd)

#### Esquema de navegación del frontend

Como se puede observar, la página Movie List es la raíz del proyecto de donde se pueden acceder a los demás endpoints. La funcionalidad de esta página web raíz con ruta "/" cambia dependiendo de si hay un usuario con la sesión iniciada o no. En caso de haber una sesión iniciada, se mostrará un enlace para visitar la página del perfil. Si no, se mostrará un enlace para iniciar sesión. A su vez, desde la página de inicio de sesión se puede visitar la página de registro y en caso de iniciar sesión, se redirigirá al usuario a su perfil.

Desde el perfil se pueden hacer varias acciones como editar los datos del usuario, hacer logout o borrar el usuario de la base de datos. Además, se puede llegar a la página principal desde cualquier endpoint.

Finalmente, se puede hacer click en las películas de la página principal que redirigirán al usuario a la página de esa película en específico donde se mostrará toda la información de la película así como su rating. También dará la oportunidad de crear un rating o ver el rating puesto anteriormente solamente para usuarios que estén logueados en la página.

## Workflow en GitHub

Para el desarrollo del proyecto se ha hecho uso de GitHub como herramienta de integración continua. El repo de GitHub está organizado por ramas siendo la rama “main” la rama principal. A partir de ahí sale la rama “develop” donde se pushea todo el código que esté listo para el funcionamiento. Finalmente de esta rama develop salen dos ramas más "frontend" y "backend" donde se trabajaba el código de las respectivas partes del proyecto.

A medida que se iban añadiendo funcionalidades tanto al frontend como al backend, se actualizaba la rama develop para que tuviese las actualizaciones más recientes del proyecto. Utilizando esta metodología conseguimos organizar el trabajo de una mejor manera. Cabe destacar que el GitHub fue utilizado por prácticamente un usuario desde el cual se hacían todos los commits. Esto se debe a que utilizábamos una metodología de trabajo conjunta en la que todos participamos en todas las áreas del proyecto. Por esta razón, nos encontramos trabajando los 3 integrantes siempre en el mismo ordenador por lo que los cambios al repositorio fueron mayormente realizados por un único usuario.

### Dependencias Utilizadas

Para la realización del proyecto no se han utilizado prácticamente librerías externas. Comenzamos utilizando la librería de React "Material UI". Sin embargo, después de encontrarnos con varios errores, decidimos no usar ninguna librería externa para definir el estilo de la página. Aun así, sí que hicimos uso de una librería para definir los botones con los cuales crear los ratings. Mediante el comando `npm install react-simple-star-rating` instalamos una librería para utilizar botones con forma de estrella que se irán rellenando o vaciando dependiendo de la posición del cursor respecto a las estrellas.

Aparte de esta dependencia en el frontend, no hay ninguna dependencia más en el proyecto. El backend solamente utiliza librerías nativas de django por lo que no es necesaria ninguna instalación externa.

## Repartición de tareas

Debido a que el proyecto abarcaba todo el contenido de la asignatura, decidimos trabajar todos juntos a la vez para ser conscientes de todos los fallos que se iban realizando a medida que se desarrollaba el proyecto. Nos encargamos todos de todas las funcionalidades para tener claros todos los conceptos de la asignatura. Se optó por programar a través de video llamadas o presencialmente los tres siempre conectados.

## Manual de instalación

Clonarse el repositorio con github: `git clone https://github.com/IgnacioBayon/MovieCatalog.git`

Abrir dos terminales, una para frontend y otra para backend. 

### Frontend
Acceder a la carpeta movies-react que se encuentra en la carpeta del frontend.
Ejecutar el comando `npm install` y `npm install react-simple-star-rating`.
Lanzar `npm run dev`

### Backend
Desde la carpeta backend ejecutar los comando `python manage.py migrate`, `python manage.py createsuperuser` para crear un usuario administrador y por último `python manage.py runserver`



## Manual de uso

Para crear películas habrá que hacerlo desde el backend con django. Para empezar a navegar por la página web hay que acceder a `http://localhost:5173/`. Ahí se tendrá acceso a todas las funcionalidades descritas. Para cualquier duda consultar la demo.

## Resultado de cada iteración: demo (vídeo)

https://upcomillas-my.sharepoint.com/:v:/g/personal/202105547_alu_comillas_edu/EQUxsEb6vp5NtvbuYDaM7noBsirnrk_wig3UBM2GioseuQ?e=GqJQPt

