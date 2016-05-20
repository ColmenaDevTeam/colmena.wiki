# Usuarios
Colmena es un sistema para la Gestión del Talento Humano, la organización que implemente este sistema debe registrar todo el personal como usuarios. Una anotación importante es que los usuarios no pueden auto-registrarse ni auto-gestionarse, es decir, solo los usuarios con la permisología necesaria pueden registrar usuarios, lo mismo pasa con la modificación de ellos. El usuario en si, una vez registrado, solo puede modificar su clave, teléfono o email; esto se debe a que en la vida real y en una organización, los datos que son requeridos para el registro de usuarios no cambian, y si el sistema permite que los usuarios con la permisología pueda modificar todos los datos es para la corrección de posibles errores.

---
## Ingreso al sistema
El formulario de ingreso al sistema es muy sencillo, consta de dos campos;
* **Cédula** donde el usuario, registrado con anticipación, debe ingresar su número de cédula.
* **Clave** allí se ingresa la clavede usuario. Si el usuario acaba de ser registrado y no sabe su clave de acceso, debe buscar el e-mail de registro que se ha enviado a su email al momento de regisrarlo; el mismo contiene un mensaje de bienvenida al sistema, la clave que generó el sistema para él y otros datos registrados.
* **Recordarme** si el usuario desea mantener su sesión iniciada aunque cierre el sistema, deberá marcar esta casilla.  

[Formulario de ingreso](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/usuarios/ingresar.png)  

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
![Listado de usuarios](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/usuarios/listar/.png)  
Una vez se accesa, puede verse el listado de usuarios, allí puede verificarse información referente a cada uno de los usuarios. Además, se encuentran los botones de modificación y eliminado de cada uno de ellos, asi como tambien para el registro y generado de reporte.

---
## Modificación de Usuarios
Para modificar un usuario, debe acceder primeramente al listado a través de la sección _USUARIOS_, sub-sección _Listar usuarios_. Una vez allí, presionar el botón de modificación perteneciente al usuario que se desea modificar.
A continuación se despliega en pantalla el formulario de modificación de usuarios.  
![Formulario de modificacion de Usuarios](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/usuarios/modificar/.png)  
El formulario es similar al de registro, sin embargo, viene con toda la información por defecto. Se deben modificar los campos deseados y dejar el resto sin modificar. A continuación se presiona el botón _Modificar usuarios_.  

---
## Eliminado de Usuarios
Si se desea eliminar usuarios, al igual que para modificar uno, se debe dirigir  al listado a través de la sección _USUARIOS_, sub-sección _Listar usuarios_. En el listado se encuentra el botón eliminar de cada usuario. Presione el botón, a continuación se confirma si se desea eliminar.
![Eliminado de Usuarios](https://raw.githubusercontent.com/ColmenaDevTeam/colmena-sgth/master/public/img/wiki/usuarios/modificar/.png)

---
## Generado de reportes
...
