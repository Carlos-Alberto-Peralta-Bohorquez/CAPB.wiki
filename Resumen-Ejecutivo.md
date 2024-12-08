<h1>Introducción</h1>

El proyecto realizado para la constructora consta de 8 CRUDS y 
7 interfaces de alta para las bases de datos alojadas en phpmyadmin por medio del conector
de mysql

Se realizó así debido a mayor seguridad y adaptabilidad del sistema, debido a que cada área se le proporcionarán los crud o interfaces necesarios. Además se omitió el uso de login debido a que los dispositivos que se habilitarán para el alojamiento de los CRUDS e INTERFACES, ya cuentan con una configuración de login, para evitar contratiempos con cada usuarios realizando sus registros 
en las bases de datos


<h1>Esquema General</h1>

Crud 0     Alta, Baja y Modificación de Empleados                    
Crud 1     Alta, Baja y Modificación de Recolocaciones             
Crud 2     Alta, Baja y Modificación de Permisos y vacaciones     
Crud 3     Alta, Baja y Modificación de Incidencias empleado     
Crud 4     Alta, Baja y Modificación de Incidencias obra           
Crud 5     Alta, Baja y Modificación de Registro día x día           
Crud 6     Alta, Baja y Modificación de Requisiciones                
Crud 7     Alta, Baja y Modificación de Clientes                   

Interfaz 1     Alta de Recolocaciones                   
Interfaz 2     Alta de Permisos y vacaciones        
Interfaz 3     Alta de Incidencias empleado                               
Interfaz 4     Alta de Incidencias obra                  
Interfaz 5     Alta de Registros día x día              
Interfaz 6     Alta de Requisiciones                      
Interfaz 7     Alta de Clientes      

<h1>CRUDS</h1> 

El primer crud es de alta baja y modificacion de registros de empleados y esta conectado con la base de datos 01empleados, en este crud los datos analizar editar y eliminar son el id, dni, nombres, habilidades del empleado con los respectivos botones editar amarillo y rojo eliminar

El segundo crud es alta baja y modificación de recolocaciones, para que los empleados apliquen para solicitar un cambio ya sea de obra o area de la constructora y está conectado con la base de datos 02recolocaciones, en este crud los datos analizar editar y eliminar son el id, dni, nombres, habilidades y motivo de recolocación del empleado con los respectivos botones editar amarillo y rojo eliminar

El tercer crud es de alta baja y modificación de permisos y vacaciones, es para que los empleados puedan registrar con anterioridad la solicitud de días no laborados y está conectado con la base de datos 03permisos, en este crud los datos analizar editar y eliminar son el id, dni, nombres, fechas de inicio y termino y el motivo de la solicitud, con los respectivos botones editar amarillo y rojo eliminar

El cuarto crud es de alta baja y modificación de incidencias empleado, es utilizado
para que los empleados puedan solicitar análisis de incidencias que los incomodan en su area de trabajo, por lo cual será anonima.
Está conectado con la base de datos 04incidenciasem, en este crud los datos analizar editar y eliminar son el id, fecha de reporte, nombre de la obra, personas o áreas a reportar motivo de la solicitud, y los respectivos botones editar amarillo y rojo eliminar

El quinto crud es de alta baja y modificación de incidencias de obra
, es utilizada por los supervisores de obra para registrar incidencias en el dia a dia y está conectado con la base de datos 05incidenciasob, en este crud los datos analizar editar y eliminar son el id, fecha de reporte, nombre de la obra, personas o áreas o asunto a reportar motivo de la solicitud, y los respectivos botones editar amarillo y rojo eliminar

El sexto crud es de alta baja y modificación de registro día por día
empleados, es utilizada por los supervisores de obra para registrar actividades realizadas en el dia a dia y está conectado con la base de datos 06diadia, en este crud los datos analizar editar y eliminar son el id, fecha de reporte, nombre de la obra, personas responsables motivo de la solicitud, y los respectivos botones editar amarillo y rojo eliminar

El séptimo crud es de alta baja y modificación de requisiciones, es utilizado para el análisis de las lista de materiales solicitadas por los supervisores de obra
y está conectado con la base de datos 07requisicion, en este crud los datos analizar editar y eliminar son el id, fecha de reporte y de solicitud, nombre de la obra, personas responsablesl.elementos a solicitar a los proveedores, y los respectivos botones editar amarillo y rojo eliminar

El octavo crud es de alta baja y modificación de clientes
y está conectado con la base de datos 08vclientes, en este crud los datos analizar editar y eliminar son el id, fecha y hora de solicitud de visita, nombre de la obra a visitar , nombre de los visitantes, comentarios y los respetivos botones editar amarillo y rojo eliminar

<h1>INTERFACES</h1>

La primer interfaz es de alta de recolocaciones
y está conectado con la base de datos 02recolocaciones

La segunda interfaz es de alta de permisos y vacaciones
y está conectado con la base de datos 03permisos

La tercera interfaz es de alta incidencias empleado y
Está conectado con la base de datos 04incidenciasem

La cuarta interfaz es de alta de incidencias de obra
y está conectado con la base de datos 05incidenciasob

La quinta interfaz es de alta de registro día por día
y está conectado con la base de datos 06diadia

La sexta interfaz es de alta de requisiciones
y está conectado con la base de datos 07requisicion

La septima y ultima interfaz es de alta de clientes y 
está conectado con la base de datos 08vclientes                   
