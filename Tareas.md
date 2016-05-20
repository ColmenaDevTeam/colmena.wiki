# Tareas

A lo largo de todo el sistema Colmena -SGTH se habla de **tareas**, pues es la essencia del mismo. Al referirse a tareas, se engloba cualquier tipo de actividad que se realice en el marco de la administración del talento humano en el departamento del PNF-I de la UPTAEB o cualquier organización que implemente este sistema.


> En las siguientes secciones, se describe cómo realizar las diferentes acciones disponibles para el módulo Tareas, sin embargo, si su usuario no tiene la permisología necesaria, no podrá realizar algunas o ninguna de ellas.  

---  

## Registro de Tareas
Para registrar Tareas, debe dirigirse en el menú a la sección _TAREAS_ sub-sección _Registrar Tareas_. Una vez allí, verá el formulario de registro:  
![Formulario de registro de Tareas](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/tareas/registrar.png)  

El formulario contiene los siguientes campos:
* **Título:** El título o nombre que recibe.
* **Prioridad:** La prioridad de la tarea que se está registrando; esta puede ser _alta_, _media_ o _baja_.
* **Complejidad:** La Complejidad de la tarea que se está registrando. Al igual que la prioridad, puede ser _alta_, _media_ o _baja_.
* **Fecha de entrega:** Se ingresa como `fecha estimada de entrega` de las tarea, es decir, la tarea debería ser finalizada y consignada(o notificada) antes de esa fecha, mas sin embargo, no tiene insidencia **dentro del sistema** el hecho de que sea entregada despues de esta fecha.
* **Tipo de tarea:** Las tareas o asignaciones manejadas en el sistema se dividen en ciertas categorías, este campo hace referencia al típo o categoría de la tarea que se está registrando.
* **Detalle:** En este campo se ingresan los detalles de la tarea, cualquier típo de información relevante debe ser ingresada allí.
* **Listado de usuarios:** Cáda tarea debe tener un único usuario responsable, no obstante, existen tareas que son comúnes a multiples usuarios; en el listado de usuarios, se selecciona el o los usuarios que serán registrados como responsables de la tarea. Si se selecciona más de uno, la tarea se registra _N_ veces, una para cada usuario seleccionado. Esto se debe a que cada usuario, aunque tenga una tarea igual a la de otro, tiene sus propios registros, insidencias y/o conceciones. Además, en el listado de usuario se resalta un número, este número es la ocupación que tiene este usuario. La mísma se calcula de acuerdo al número de tareas, la complejidad y prioridad de estas.

---
## Listado de Tareas
Para acceder al listado de Tareas, dirigirse a la sección _TAREAS_ sub-sección _Listar tareas_.  
![Listado de tareas](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/tareas/listar.png)

Una vez se accesa, puede verse el listado de tareas, allí puede verificarse información referente a cada una de ellas, tales como el título, detalle, fecha de entrega, entre otros. Además, se encuentran los botones de modificación y eliminado de cada una de ellas, asi como tambien para el registro. Puede ver toda la información de la tarea haciendo click sobre su título.

---
## Vista de Tareas
Se puede acceder a la vista de una tarea haciendo click sobre su título en el listado de tareas. Al acceder, se verá la pantalla siguiente:  
![Vista de tareas](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/tareas/ver.png)

La vista contiene toda la información referente a la tarea, así como la bitácora que se ha generado de ella. En la vista tambien se pueden ver los botones de acceso directo a eliminar o modificar, y el de _tramitar_ o generar una insidencia.

---
## Tramite de tareas
Cáda tarea tiene su propia bitácora, allí se almacena un conjunto de insidencias referentes a esta tarea. Para generar una insidencia se debe ingresar a la vista de la tarea y presionar el botón _tramitar_. A continuación se verá la pantalla siguiente:  
![Tramite de tareas](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/tareas/tramitar.png)  
En el campo _Tarea_ se muestra el título de la tarea y no es modificable.  
En el campo _Insidencia_ debe ingresarse el detalle de la insidencia.  
Si se cuenta con los permisos necesarios, puede actualizarse el estado de la tarea en el campo _Actualizar Estado_. De no ser así, al generarse una incidencia el estado de la tarea pasa automáticamente a `"En revision"`.

---
## Modificación de Tareas
Para modificar una tarea, debe acceder primeramente al listado a través de la sección _TAREAS_, sub-sección _Listar Tareas_. Una vez allí, presionar el botón de modificación perteneciente a la tarea que se desea modificar. Una forma diferente es mediante los botones de acceso directo en la vista de tareas.
A continuación se despliega en pantalla el formulario de edición de tareas.  
![Modificación de tareas](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/tareas/modificar.png)  
El formulario es similar al de registro de tareas, sin embargo, viene con toda la información por defecto. Se deben modificar los campos deseados y dejar el resto sin modificar. A continuación se presiona el botón _Aplicar cambios_.

---
## Eliminado de Tareas
Si se desea eliminar tareas, al igual que para modificar una, se debe dirigir  al listado a través de la sección _TAREAS_, sub-sección _Listar Tareas_. En el listado se encuentra el botón eliminar de cada tarea. Presione el botón, a continuación se confirma si se desea eliminar. Otra forma de eliminar una tarea es a traves de la vista de la misma, haciendo click en el botón de acceso directo _Eliminar_.
![Eliminado de tareas](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/tareas/eliminar.png)
