CRUDS E INTERFACES POR AREA

Habilitación y de equipos para el alojamiento de los cruds e interfaces correspondientes.

EMPLEADOS:     INTERFAZ 01,02,03 <br>
OBRA:      INTERFAZ 04,05,06<br>
RECUROS HUMANOS:     CRUD 00,01,02,03,04,05,07<br>
PROVEEDORES:    CRUD 06, INTERFAZ 06<br>
CLIENTES:   INTERFAZ 07<br>




Para editar el sistema se requiere el siguiente software e instrucciones:

Netbeans 23 https://netbeans.apache.org/front/main/download/ Descarga y seguimiento de instrucciones dadas por el instalador.

JDK 23
https://www.oracle.com/cis/java/technologies/downloads/#jdk23-windows Descarga y seguimiento de instrucciones dadas por el instalador.

XAMPP
XAMPP Control Panel https://www.apachefriends.org/es/download.html Activación de solo servicios de Apache y Mysql Pulsar Actions Start e iniciar un navegador y colocar localhost después pulsar la sección de phpmyadmin e ingresar usuario y contraseña.

Apache tomcat 11 zip windows
https://tomcat.apache.org/download-90.cgi Descarga,Descompresión y guardado en un directorio conocido y fácil de recordar para uso posterior con la conexión con netbeans 23

MySQL JBDC Driver - mysql conector 5.1.23 bin.jar https://downloads.mysql.com/archives/c-j/ Descarga,Descompresión y guardado en un directorio conocido y fácil de recordar para uso posterior con la conexión con netbeans 23

bootstrap-theme.css bootstrap-theme.css.map bootstrap-theme.min.css bootstrap-theme.min.css.map bootstrap.css bootstrap.css.map bootstrap.min.css bootstrap.min.css.map https://getbootstrap.com/docs/5.3/getting-started/download/ Descarga,Descompresión y guardado en un directorio conocido y fácil de recordar para uso posterior con la conexión con netbeans 23

Creación de tablas en phpmyadmin con los archivos .sql

00 empleados.sql <br> 01 recolocacion.sql <br>02 permisos.sql <br>03 incidenciasem.sql <br>04 incidenciasob.sql <br>05 diadia.sql <br>06 requisicion.sql <br>07 vclientes.sql

Una vez ingresado en phpmyadmin dar click en el apartado importar y seleccionar los archivos sql uno por uno en caso de marcar error primero crear la base de datos con el nombre del archivo omitiendo el .sql una vez creada dar click en el enlace la base e ir a la sección de importar y seleccionar el archivo con el mismo nombre de la base de datos.

Los archivos sql contienen alguno datos registrados durante las pruebas sin embargo dentro de la tabla persona creada se debe hacer click en el subenlace debajo del nombre de la base datos y se visualizarán los datos registrados en cada fila de dato se encuentra un enlace que dice borrar, aparecerá una notificación, y se deberá presionar ok y el dato registrado se eliminará.


Para la modificación del código:
Se deberán descomprimir los archivos del crud o interfaz y luego cargar los proyectos dentro de netbeans para su posterior modificación. 