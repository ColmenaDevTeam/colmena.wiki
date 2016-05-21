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
