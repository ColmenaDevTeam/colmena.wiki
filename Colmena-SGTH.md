# Usuarios
Colmena es un sistema para la Gestión del Talento Humano, la organización que implemente este sistema debe registrar todo el personal como usuarios. Una anotación importante es que los usuarios no pueden auto-registrarse ni auto-gestionarse, es decir, solo los usuarios con la permisología necesaria pueden registrar usuarios, lo mismo pasa con la modificación de ellos. El usuario en si, una vez registrado, solo puede modificar su clave, teléfono o email; esto se debe a que en la vida real y en una organización, los datos que son requeridos para el registro de usuarios no cambian, y si el sistema permite que los usuarios con la permisología pueda modificar todos los datos es para la corrección de posibles errores.

---
## Ingreso al sistema
El formulario de ingreso al sistema es muy sencillo, consta de dos campos;
* **Cédula** donde el usuario, registrado con anticipación, debe ingresar su número de cédula.
* **Clave** allí se ingresa la clavede usuario. Si el usuario acaba de ser registrado y no sabe su clave de acceso, debe buscar el e-mail de registro que se ha enviado a su email al momento de regisrarlo; el mismo contiene un mensaje de bienvenida al sistema, la clave que generó el sistema para él y otros datos registrados.
* **Recordarme** si el usuario desea mantener su sesión iniciada aunque cierre el sistema, deberá marcar esta casilla.  

![Formulario de ingreso](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/usuarios/ingresar.png)  

Además, a traves del menú puede acceder a la seccion _Acerca de_, donde puede ver un resumen de información referente a Colmena -SGTH, la comunidad u organización para la que fué desarrollado y sobre el equipo de desarrollo.

---
## Recuperacion de clave de acceso
Puede pasar que el usuario por algúna razon pierda su clave de acceso; en este caso puede recuperarla facilmente. En el formulario de ingreso existe un botón de recuperación de clave de acceso, al presionarlo lo llevará al siguiente formulario:  
![Recuperacion de clave de acceso](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/usuarios/recuperacion-clave-1.png)  
En este se ingresa el email asociado al usuario, a continuación se presiona el botón _Enviar link para restablecer clave_. Un email con un link de restablecimiento llegará al email del usuario.
>Nota: Si el sistema está trabajando sobre una red local(LAN) o red metropolitana(MAN), el link debe ser abierto en un dispositivo que esté conectado a la misma red.  

Al acceder al link generado por el sistema, se muestra en pantalla el siguiente formulario:  
![Recuperacion de clave de acceso](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/usuarios/recuperacion-clave-2.png)  
En este formulario se debe ingresar el email(que ya viene pre-definido), y a continuación la clave y la confirmación de la misma. Luego se presiona el botón _Restablecer clave_, si todo salió bien, el usuario habrá ingresado al sistema y su nueva clave habrá sido guardada.  

---
## Perfil de usuario
Cada usuario tiene un perfíl de usuario; este puede acceder a traves del menú de usuario, ubicado siempre a la derecha en el menú principal. Al hacer click sobre su nombre, se muestra el _menú de usuario_:  
![Menu de opciones de  usuario](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/usuarios/perfil-menu.png)  
El menú de usuario muestra un acceso a la vista y edición de su perfil, un botón para cerrar la sesión, y si existen notificaciones que no haya leido, se mostrarán allí tambien a manera de acceso rápido. Para ingresar al perfil de usuario se presiona el sub-menú _MI PERFIL_. A continuación se mostrará la pantalla de ajustes de perfil:  
![Perfil de usuario](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/usuarios/perfil.png)  
El formulario es muy intuitivo, muestra la información del usuario en un conjunto de campos no modificables, ya que el usuario en si solo puede modificar su email, telefono o clave.

---
> En las siguientes secciones, se describe cómo realizar las diferentes acciones disponibles para el módulo Usuarios, sin embargo, si su usuario no tiene la permisología necesaria, no podrá realizar algunas o ninguna de ellas.

---
## Registro de Usuarios
Pare registrar usuarios se debe accesar al formulario de registro de usuarios a traves del menú _USUARIOS_ sub menú _Rregistrar usuarios_. Al acceder se muestra el siguiente formulario:
![Formulario de registro de Usuarios](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/usuarios/registrar.png)  
A continuación se llenan los campos con la información del usuario que será registrado.
En el seleccionador de Roles de usuario se debe seleccionar el o los roles que tendrá el usuario dentro del sistema. Un usuario puede tener uno o multiples roles, de ellos dependerán las acciones que puede realizar el usuario dentro del sistema. Consulte la sección de _Roles de Usuario_ para saber más sobre esto.
Para completar el registro se debe presionar el botón _Registrar usuario_.
### Posibles errores en el registro de usuarios
Durante el registro de un usuario puede ocurrir el siguiente error:  
![Error de registro por email](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/usuarios/error-registro-email.png)  
Esto se debe a que, aunque el sistema no depende de internet, es necesaria una conexión para el envío de emails. Al registrar un usuario, el sistema genera automáticamente una clave para él; esta clave es enviada via email al usuario que está siendo registrado, y si el sistema no puede enviar el email de registro, no es registrado el usuario.
Si se tiene este problema al registrar usuarios más de una vez, debe contactarse el administrador del sistema o el administrador del servidor.  

---
## Listado de Usuarios
Para acceder al listado de Tareas, dirigirse en el menú a la sección _USUARIOS_ sub-sección _Listar usuarios_.  
![Listado de usuarios](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/usuarios/listar.png)  
Una vez se accesa, puede verse el listado de usuarios, allí puede verificarse información referente a cada uno de los usuarios. Además, se encuentran los botones de modificación y eliminado de cada uno de ellos, asi como tambien para el registro y generado de reporte.

---
## Modificación de Usuarios
Para modificar un usuario, debe acceder primeramente al listado a través de la sección _USUARIOS_, sub-sección _Listar usuarios_. Una vez allí, presionar el botón de modificación perteneciente al usuario que se desea modificar.
A continuación se despliega en pantalla el formulario de modificación de usuarios.  
![Formulario de modificacion de Usuarios](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/usuarios/modificar.png)  
El formulario es similar al de registro, sin embargo, viene con toda la información por defecto. Se deben modificar los campos deseados y dejar el resto sin modificar. A continuación se presiona el botón _Modificar usuarios_.  

---
## Eliminado de Usuarios
Si se desea eliminar usuarios, al igual que para modificar uno, se debe dirigir  al listado a través de la sección _USUARIOS_, sub-sección _Listar usuarios_. En el listado se encuentra el botón eliminar de cada usuario. Presione el botón, a continuación se confirma si se desea eliminar.  
![Eliminado de Usuarios](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/usuarios/eliminar.png)

---
---
# Roles de Usuario
Los roles de usuario permiten que, valga la redundancia, un usuario tenga determinados roles dentro del sistema. Estos roles definen la permisología que tendrá el usuario, es decir, las acciones que podrá realizar el mismo dentro del sistema.  

> En las siguientes secciones, se describe cómo realizar las diferentes acciones disponibles para el módulo Roles de Usuario, sin embargo, si su usuario no tiene la permisología necesaria, no podrá realizar algunas o ninguna de ellas.  

---
## Registro de Roles de Usuario
El sistema viene provisto con un conjunto de Roles de Usuario registrados que podrían o no utilizarse, sin embargo, pueden crearse nuevos roles de acuerdo a las necesidades de su organización.  

Para registrar Roles de Usuario, debe dirigirse en el menú a la sección _ROLES_ sub-sección _Registrar Roles_. Una vez allí, verá el formulario de registro de Roles de Usuario:  
![Formulario de registro de Roles de Usuario](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/roles/registrar.png)  
Ingrese en el campo _Nombre o título del Rol_ el nombre que tendrá el rol.
Las acciones disponibles, son el listado de acciones que se pueden realizar dentro del sistema. Seleccione solo las que desea que, aquellos usuarios que tengan este rol, puedan realizar.

---
## Listado de Roles de Usuario
Para acceder al listado de roles de usuario, dirigirse a la sección _ROLES_, sub-sección _Listar Roles_.  
![Listado de Roles de Usuario](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/roles/listar.png)  
Al acceder, puede ver el listado de roles de usuario registrados. Del lado izquierdo, está el nombre de cada uno, al centro la permisología concedida. Al lado derecho, se encuentran los botones de modificación y borrado de roles de usuario. Adicionalmente existe un botón de acceso directo al registro de nuevos Roles de Usuario

---
## Modificación de Roles de Usuario
Para modificar un rol de usuario, debe acceder primeramente al listado de roles a través de la sección _ROLES_, sub-sección _Listar Roles_. Una vez allí, presionar el botón de modificación perteneciente al rol que se desea modificar.  
A continuación se despliega en pantalla el formulario de edición de roles de usuario:  
![Modificación de Roles de Usuario](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/roles/modificar.png)  
El formulario de modificación de roles es tan sencillo como el de registro, con la diferencia de que los datos están pre-definidos. Puede cambiar los datos que deseé, cambiar el nombre o asignar/revocar permisos.

## Eliminado de Roles de Usuario
Si se desea eliminar un rol de usuario, al igual que para modificar uno, se debe dirigir  al listado de roles a través de la sección _ROLES_, sub-sección _Listar Roles_. En el listado de roles se encuentra el botón eliminar de cada rol. Presione el botón, a continuación confirme que desea eliminar el rol.  
![Borrado de Roles de Usuario](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/roles/eliminar.png)  

---
---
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

---
---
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

---
---
# Permisos y Reposos
El módulo de Permisos y Reposos, permite tener un control sobre los usuarios que están fuera por algúna de estas razones.

> En las siguientes secciones, se describe cómo realizar las diferentes acciones disponibles para el módulo Permisos y Reposos, sin embargo, si su usuario no tiene la permisología necesaria, no podrá realizar algunas o ninguna de ellas.  

---
## Registro de Permisos y Reposos
Para registrar permisos y reposos, debe dirigirse en el menú a la sección _PERMISOS Y REPOSOS_ sub-sección _Registrar Permisos y reposos_. Una vez allí, verá el formulario de registro:  
![Formulario de registro de permisos y reposos](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/permisos-y-reposos/registrar.png)  
El formulario contiene los siguientes campos:
* **Tipo de ausencia:** Debe seleccionarse si es un Permiso o Reposo.
* **Persona:** En este campo se selecciona la persona a la que se concederá el permiso o reposo.
* **Fecha de inicio:** Para ingresar la fecha en la que se dará inicio a este permiso o reposo.
* **Fecha fin:** Al igual que en el anterior, pero para ingresar la fecha en la que terminará el permiso o reposo.
* **Detalle:** En este campo se debe ingresar toda la información relevante en referencia a este permiso o reposo.

A continuación se presiona el botón registrar.

---
## Listado de Roles de Usuario
Para acceder al listado de permisos, dirigirse a la sección _PERMISOS Y REPOSOS_ sub-sección _Listar Permisos y reposos_.  
![Listado de permisos y reposos](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/permisos-y-reposos/listar.png)  
Al acceder, puede ver el listado. Del lado izquierdo y al centro, está la información referente a cada uno. Al lado derecho, se encuentran los botones de modificación y borrado de permisos y reposos, como tambien un botón de acceso directo al registro de nuevos permisos y reposos.

---
## Modificación de Permisos y reposos
Para modificar un permiso o reposo, debe acceder primeramente al listado a través de la sección _PERMISOS Y REPOSOS_ sub-sección _Listar Permisos y reposos_. Una vez allí, presionar el botón de modificación perteneciente al elemento que se desea modificar.  
A continuación se despliega en pantalla el formulario de edición de permisos y reposos:  
![Modificación de permisos y reposos](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/permisos-y-reposos/modificar.png)  
El formulario de modificación de permisos y reposos es tan sencillo como el de registro, con la diferencia de que los datos están pre-definidos. Puede cambiar los datos que deseé; los datos que no se desea modificar, deben dejarse en su estado original.

## Eliminado de Permisos y reposos
Si se desea eliminar un permisos o reposos, al igual que para modificar uno, se debe dirigir  al listado de permisos y reposos a través de la sección _PERMISOS Y REPOSOS_ sub-sección _Listar Permisos y reposos_. En el listado de permisos y reposos se encuentra el botón eliminar de cada elemento. Presione el botón, a continuación confirme que desea eliminar el permiso o reposo.  
![Borrado de permisos y reposos](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/permisos-y-reposos/eliminar.png)

---
---
# Cartelera
Colmnea -SGTH cuenta con una cartelera en la que se reúne la información referente a todos los módulos del sistema con ciertas restricciones; ejemplo, aquellas tareas que están no han sido entregadas, permisos o reposos vigentes, o usuarios que están de cumpleaños o de fecha cercana a ello.  
La cartelera se divide en dos partes, la _Agenda de tareas y elementos relevantes_ y la _Línea de tiempo de elementos de hoy_
## Agenda de tareas y elementos relevantes
La agenda de tareas muestra a forma de _galería_ el conjunto de todas las tareas, cumpleaños o permisos y reposos que cumplen con ciertas condiciones, se puede utilizar filtros de vista para visualizar únicamente los elementos de cierta _categoría_ o ver todo.  
Cáda elemento tiene información sobre sí mismo, además una **barra de estado** que señala el porcentaje de tiempo que falta para que llegue a su límite, que dependiendo del elemento podría ser la fecha de entrega de una tarea, el fín de un permiso o reposo o el día de cumpleaños de un usuario. La **barra de estado** se colorea de acuerdo al porcentaje de completación que tiene, cuando falta un porcentaje menor al 40%, es verde, en adelante es de color amarillo hasta que llega a un 80% de completación, cuando se ve de color rojo indicando que ya está a punto de cumplirse su fecha de entrega/fin.  
En el ejemplo de abajo, se puede observar tambien una tarea cuya fecha de entrega ya pasó, sin embargo, por aún tener el estado _Asignada_ sigue apareciendo, por supuesto, su **barra de estado** se presenta de color rojo y llena por completo indicando que ya se venció.  
![Agenda de tareas](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/cartelera/agenda.png)  
> Nota: si su usuario no cuenta con la permisología necesaria, en la agenda de tareas y elementos relevantes, y a lo largo de toda la cartelara, solo podrá ver:
* Los elementos que lo implican
* Los cumpleaños de todo el personal.

## Línea de tiempo de elementos de hoy
Además de la agenda de tareas y elementos relevantes, cuando hay elementos que cumplen con una fecha de _hoy_, aparece la linea de tiempo, que muestra el conjunto de elementos cuya fecha de entrega/fin es este día. Además muestra los usuarios que están de cumpleaños el día de _hoy_.  
![Línea de tiempo](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/cartelera/timeliner.png)    

---
---
# Calendario Académico
El módulo de calendario académico es un subsistema que concierne y es de suma utilidad al Departamento del PNF-Informática y a la otros departamentos en la Universidad Politécnica Territorial Andrés Eloy Blanco, que es la organización para la que fue desarrollado el sistema originalmente. Si su organización está fuera del marco universitario, probablemente no necesite de este módulo, por lo cual quizas quiera desactivarlo(para ello ponerse en contacto con el administrador del sistema o el equípo de desarrollo).  
Este módulo, permite tener un registro de los días laborables según el calendario académico de la Universidad. Esto repercute directamente en la asignación de tiempos de entrega u otros elementos que manejen, por ejemplo, fechas de finalización o entrega.

> En las siguientes secciones, se describe cómo realizar las diferentes acciones disponibles para el módulo Calendario Académico, sin embargo, si su usuario no tiene la permisología necesaria, no podrá realizar algunas o ninguna de ellas.  

---
## Actualización de Calendario Académico
Para actualizar el calendario, debe dirigirse en el menú a la sección _CALENDARIO_ sub-sección _Actualizar Calendario_. Una vez allí, verá el calendario académico:  
![Vista de calendario](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/calendario/actualizar-1.png)  
A continuación debe pulsar el botón _Cargar días_, lo que cargará el calendario académico previamente guardado.  
Seleccione/des-seleccione los días que desea marcar como laborales/no laborales. Puede usar los selectores de semana o de més completo.
> Nota: los días sabado o domingo no son seleccionables debido a que son no laborables.

![Vista de calendario](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/calendario/actualizar-2.png)  
Luego de desplazarse y actualizar los días en todos los meses del año, se debe presionar el botón _Actualizar calendario_.

------
Este manual está licenciado bajo licencia Creative Commons  
![[Creative Commons](http://creativecommons.org/licenses/by-nc/4.0/)](https://i.creativecommons.org/l/by-nc/4.0/88x31.png)  
Licencia Creative Commons Atribución-NoComercial 4.0 Internacional.
  [fd7cfbc1]: http://creativecommons.org/licenses/by-nc/4.0/ "Creative Commons 4.0"
