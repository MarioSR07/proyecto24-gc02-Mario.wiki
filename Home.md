# DOCUMENTACIÓN PRÁCTICA 4 SONAR CLOUD
Para esta práctica se trabaja sobre un nuevo repositorio, que se crea haciendo un fork al repositorio de la asignatura de gps. En mi caso el repositorio lo he llamado proyecto24-gc02-Mario.

Lo primero es añadir sonar cloud en el repositorio usando github actions, tal y como se explica en el tema 6 de la asignatura. Posteriormente, debemos vincular jira con este nuevo repositorio, lo cual nos permitirá crear las tareas en las que realizaremos la corrección de los fallos.

Una vez hecho todo esto, en jira procedemos a crear una tarea para cada error que tengamos asignado. Desde estas tareas, se crearán las ramas donde se trabajará para corregir cada uno de los errores (un error por rama). Las ramas que se crean en el repositorio están vinculadas con la tarea correspondiente de jira.

Una vez solucionado el error se realiza el commit correspondiente (como lo indica la tarea de jira), y después se va a la rama develop y se hace un merge con la última rama en la que hemos trabajado.

## ERRORES A CORREGUIR
### Rename function "dbGetActors" to match the regular expression ^[a-z_][a-z0-9_]*$.
Lo primero ha sido crear una tarea en jira para hacer la corrección del error. Esta tarea estará vinculada con la rama con el mismo nombre en el github. Sobre esta rama se solucionará el fallo que se encuentra en API_Contenidos/dbconnection_contenidos.py, la resolución de este problema consiste en cambiar el nombre de la función para que coincida con la expresión indicada. De este modo, el nuevo nombre es db_get_actors. Para que la aplicación no tenga fallos, las llamadas a dbGetActors deben ser sustituidas por su nuevo nombre.

### Define a constant instead of duplicating this literal "Total actores:" 3 times.
Este error se da porque “Total actores:” se ha repetido 3 veces en el código de API_Contenidos/dbconnection_contenidos.py. Esta línea solo se usa para mostar en la consola que datos son los que se muestran, como no es necesario para la funcionalidad del proyecto se ha optado por eliminar las líneas.

### Use the opposite operator ("!=") instead.
Este error se encuentra en API_Contenidos/swagger_server/models/base_model_.py, y surge porque en lugar de usar la expresión “!=” lo que se usa es “not self == other”. Por lo tanto para solucionar esto bastaría con cambiar esa línea a “self != other”.

### Provide a value for field "temporadaId".
El error se encuentra en API_Contenidos/swagger_server/test/test_capitulos_controller.py, en la línea:

'/series/{id}/temporadas/{temporadaId}/capitulos'.format(id='id_example', temporada_id='temporada_id_example')

Este error se da porque en el format no hay una asignación para “temporadaId”. Para solucionar este error se cambia “temporada_id” por “temporadaId”.
##
Finalmente, con todos los errores solucionados, vamos a la rama main y hacemos un merge con develop, para que se vuelva a ejecutar el análisis de sonar cloud y muestre si los problemas se han resuelto.

En la siguiente imagen se puede ver que se han resuelto 5 problemas con los cambios que se han realizado.

![image](https://github.com/user-attachments/assets/6063cdc2-7da2-46e0-b33f-ba02bc3fc538)

En el Activity puede verse lo siguiente:

![image](https://github.com/user-attachments/assets/0c2e2cc7-766a-45a1-b8c5-95baddc935b7)


