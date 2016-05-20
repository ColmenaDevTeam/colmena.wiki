# Actividades recurrentes

Las actividades recurrentes son actividades que deben realizarse con cierta concurrencia predefinida. Un ejemplo de ello sería que todos los usuarioss deben consignar el documento X semanalmente, todas las semanas. En este orden de ideas, y en base a la terminología de este proyecto, se estaría definiendo la consigna de este documento como una tarea, sin embargo, ¿debería registrarse dicha tarea cada vez que se cumpla su recurrencia? Para ello existe el modulo de **Actividades Recurrentes**  
Cuando las tareas a realizar tienen una recurrencia fija, debe registrarse en su lugar una actividad recurrente. Al crear dicha actividad, el sistema se encargará de _lanzar_ o crear automaticamente la tarea según su fecha de inicio y su concurrencia, librando así a los usuarios gestores de tener que realizar el registro de la tarea más de una vez.  

> En las siguientes secciones, se describe cómo realizar las diferentes acciones disponibles para el módulo Actividades Recurrentes, sin embargo, si su usuario no tiene la permisología necesaria, no podrá realizar algunas o ninguna de ellas.  

---  

## Registro de Actividades recurrentes
Para registrar Actividades Recurrentes, debe dirigirse en el menú a la sección _ACTIVIDADES RECURRENTES_ sub-sección _Registrar Actividades recurrentes_. Una vez allí, verá el formulario de registro de Actividades recurrentes:
![Formulario de registro de Actividades Recurrentes](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/actividades-recurrentes/registrar.png)  

El formulario contiene los siguientes campos:
* **Título:** El título o nombre que recibe. Este será el mismo título de las tareas que se generen de esta actividad recurrente.
* **Prioridad:** La prioridad que tendrán las tareas generadas de esta actividad recurrente; puede ser _alta_, _media_ o _baja_.
* **Complejidad:** La Complejidad que tendrán las tareas que se generen. Al igual que la prioridad, puede ser _alta_, _media_ o _baja_.
* **Típo de Actividad:** Hace referencia al tipo de tarea que será generado.
* **Típo de frecuencia:** El típo de frecuencia es la _frecuencia_ con la que es _lanzada_ la actividad recurrente. La misma se toma en cuenta a partir del primer _lanzamiento_.
* **Tiempo de entrega:** El tiempo de entrega es el tiempo expresado en días que tendrán los usuarios asignados a las tareas creadas para la finalización. Esto se convierte en la `fecha estimada de entrega` de las tarea.
* **Fecha del primer lanzamiento:** En este campo debe ingresarse la fecha en la que será _lanzada_ por primera vez la actividad recurrente. Es decir, la fecha en la que por primera vez generará tareas automáticamente. A partir de allí, se toma en cuenta la recurrencia o tipo de frecuencia para los siguientes _lanzamientos_.
* **Detalle:** En este campo se ingresan los detalles de las tareas que serán generadas, cualquier típo de información relevante debe ser ingresada allí.
* **Listado de usuarios:** El o los usuarios que serán responsables en las tareas generadas. Vea más en la seccion _Tareas_ de este manual.

---
## Listado de Actividades recurrentes
Para acceder al listado de Actividades recurrentes, dirigirse a la sección _ACTIVIDADES RECURRENTES_ sub-sección _Listar actividades recurrentes_.
![Listado de Actividades recurrentes](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/actividades-recurrentes/listar.png)

Una vez se accesa, puede verse el listado de actividades recurrentes, allí puede verificarse información referente a cada una de ellas, tales como el título, detalle, tiempo de entrega, etc. Además, se encuentran los botones de modificación y eliminado de cada una de ellas; como tambien para el registro. Puede ver toda la información de la actividad recurrente haciendo click sobre su título.

---
## Vista de Actividades recurrentes
Se puede acceder a la vista de una actividad recurrente haciendo click sobre su título en el listado de actividades recurrentes. Al acceder, se verá la pantalla siguiente:
![Vista de actividades recurrentes](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/actividades-recurrentes/ver.png)

La vista contiene toda la información referente a la actividad recurrente; así como tambien los botones de acceso directo a eliminar o modificar.

---
## Modificación de Actividades recurrentes
Para modificar una actividad recurrente, debe acceder primeramente al listado a través de la sección _ACTIVIDADES RECURRENTES_, sub-sección _Listar Actividades Recurrentes_. Una vez allí, presionar el botón de modificación perteneciente a la actividad recurrente que se desea modificar. Una forma diferente es mediante los botones de acceso directo en la vista de actividades recurrentes.
A continuación se despliega en pantalla el formulario de edición de actividades recurrentes.
![Modificación de Actividades recurrentes](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/actividades-recurrentes/modificar.png)
El formulario es similar al de registro de actividades recurrentes, sin embargo, viene con toda la información por defecto. Se deben modificar los campos deseados y dejar el resto sin modificar. A continuación se presiona el botón _Aplicar cambios_.
> Nota: Si la actividad recurrente ya fue _lanzada_ por primera vez, no se permite editar la fecha del primer lanzamiento, si se desea realizar cambios en este campo para cambiar la cronología de la recurrencia, debe registrarse una nueva actividad recurrente y eliminarse esta.

---
## Eliminado de Actividades recurrentes
Si se desea eliminar actividades recurrentes, al igual que para modificar una, se debe dirigir  al listado a través de la sección _ACTIVIDADES RECURRENTES_, sub-sección _Listar Actividades Recurrentes_. En el listado se encuentra el botón eliminar de cada actividad recurrente. Presione el botón, a continuación se confirma si se desea eliminar. Otra forma de eliminar una actividad recurrente es a traves de la vista de la misma, haciendo click en el botón de acceso directo _Eliminar_.
![Eliminado de actividades recurrentes](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/actividades-recurrentes/eliminar.png)
