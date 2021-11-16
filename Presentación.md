### ![](https://scontent.fcor10-3.fna.fbcdn.net/v/t39.30808-6/256821647_10226823992328882_6198726375029531403_n.jpg?_nc_cat=100&ccb=1-5&_nc_sid=730e14&_nc_eui2=AeFQpLMcIO7okuZTQzkWqUO5G9YWjnljLaUb1haOeWMtpZoqD6wevOXiWtO8TuwqlBY&_nc_ohc=l8LEQW62ebQAX-jGSKI&_nc_ht=scontent.fcor10-3.fna&oh=bb2e4b0081b578ccd2d08e9b60ea4d93&oe=61987B0C)
**### TECNICATURA SUPERIOR EN DESARROLLO WEB Y APLICACIONES MÓVILES
# DESARROLLO DE APLICACIÓN WEB 🖥

# Grupo 9 Aula 3 Control de Stock

# Sistema para control de stock de empresas pyme dedicadas a la producción de cervezas artesanales🍻

# Sitio web: https://friendsdelcms.000webhostapp.com/

1. Ir página web de Apache Friends y descargar XAMPP para Windows. Esperar a que finalice la descarga y abrirlo para comenzar a instalar XAMPP. Haz clic en el botón "Instalar" para comenzar la extracción del archivo. Cuando aparezca la pantalla con el símbolo del sistema, pulsa la tecla "Intro" en cada pregunta para aceptar la configuración predeterminada.


2. Iniciar el programa XAMPP. Cuando se inicia, XAMPP se carga en la bandeja de iconos. El icono es de color naranja. Haz clic en el icono para ampliar el panel de control. Haz clic en el botón "Iniciar" al lado de "Apache" para iniciar el servidor Web Apache. Cuando Apache se esté ejecutando, la palabra "En ejecución" aparecerá a su lado, resaltada en verde. También debes ejecutar "MySQL" si tus scripts PHP dependen de una base de datos MySQL para funcionar.


3. Colocar los archivos PHP en la carpeta "htdocs" que se encuentra dentro de la carpeta "XAMMP" en la unidad C:. La ruta del archivo es "C:\xampp\htdocs" para tu servidor Web. Asegúrate de que tus archivos PHP se guarden de esa forma. Deben tener la extensión ".php". Abre un navegador Web en el equipo de escritorio e introduce "localhost" en el espacio proporcionado. El navegador abrirá una lista de los archivos almacenados en la carpeta "htdocs" en tu computadora. Haz clic en el enlace de un archivo PHP y ábrelo para ejecutar un script.


4.  Crea las carpetas que necesites para poner a prueba los archivos PHP bajo la carpeta "htdocs". Si creas una carpeta llamada "scripts", usa la dirección "localhost/scripts" para abrirlos en tu navegador.

## **Especificación de requisitos de software**

## **Proyecto:**

## **Control de Stock de Cervecerías Artesanales**

# Contenido
 
## **_FICHA DEL DOCUMENTO_**

▫ CONTENIDO
▫ 1.INTRODUCCIÓN	
▫ 1.1	 Propósito	
▫ 1.2	 Alcance	
▫ 1.3	 Personal involucrado	
▫ 1.4	 Definiciones, acrónimos y abreviaturas	
▫ 1.5	 Referencias	
▫ 1.6	 Resumen	
▫ 2	 DESCRIPCIÓN GENERAL	
▫ 2.1	 Perspectiva del producto	
▫ 2.3	 Características de los usuarios	
▫ 2.4	 Restricciones	
▫ 3	 REQUISITOS ESPECÍFICOS
▫ 3.2	 Product Backlog	
▫ 3.2.1	 Product Backlog	
▫ 3.3	 Sprints	
▫ 3.3.1	 Sprint 1	
▫ 3.3.2	 Spint 2	


# 📝 **Introducción**

# 📝 `**1.1 Propósito**`

El presente documento tiene como propósito definir las especificaciones funcionales, para el desarrollo de un sistema de información web que permitirá mantener un control de stock de materias primas y de producción de pymes que se dediquen a la elaboración de cervezas artesanales.


# 📝  **1.2 Alcance**

Esta especificación de requisitos está dirigida al usuario del sistema, en el caso de nuestra aplicación web serán el Usuario Administrador, el Usuario Materias Primas,y el Usuario de Productos Elaborados. 
La Aplicacion tiene como objetivo principal cubrir los requerimientos de control de stock de empresas pyme dedicadas a la producción de cervezas artesanales. Gestionando los distintos procesos  de Control (Stock materias primas, stock de productos elaborados) y Pedidos (Control de existencias y elaboración de pedidos).

# 📝  **1.3 Personal Involucrado**

Nombre	         **Carolina Bima**
Rol	         **Analista, diseñador y programador back end.**
Categoría 
Profesional	 **Estudiante de Desarrollo Web y Aplicaciones Móviles**
Responsabilidad	 **Análisis de información y diseño y desarrollo back end.**
Información de 
contacto	 **Mail: carobima@gmail.com**

Nombre	 **María de los Ángeles Moyano**
Rol	 Analista y Documentadora
Categoría Profesional	 Estudiante de Desarrollo Web y Aplicaciones Móviles
Responsabilidad	 Toda la documentación y procesos del proyecto
Información de contacto	 Mail: angelesmoyano.am@gmail.com

Nombre	 Jesica Araya
Rol	 Programador y Tester
Categoría Profesional	 Estudiante de Desarrollo Web y Aplicaciones Móviles
Responsabilidad	 Analisis de información y testeo de software.
Información de contacto	 Mail: jesicaaraya@gmail.com
	
Nombre	 Alejandra Battistoni
Rol	 Diseñador front end 
Categoría Profesional	 Estudiante de Desarrollo Web y Aplicaciones Móviles.
Responsabilidad	 Diseño y desarrollo de la parte visual de la web.
Información de contacto	Mail: alebattistonii@gmail.com

Nombre	Domingo Gentilini
Rol	Diseñador back end.
Categoría Profesional	Estudiante de Desarrollo Web y Aplicaciones Móviles
Responsabilidad	Responsable de la programación del sitio en todos sus componentes.
Información de contacto	  Mail: gentilinidomingom@gmail.com 


# 📝 **Definiciones, acrónimos y abreviaturas**

🔹 Usuario       Persona que usará el sistema para gestionar procesos
🔹 SIS-I         Sistema de Información Web para la Gestión de Procesos Administrativos y Académicos
🔹 ERS	         Especificación de Requisitos Software
🔹 RF	         Requerimiento Funcional
🔹 RNF	         Requerimiento No Funcional
🔹 FTP	         Protocolo de Transferencia de Archivos
🔹 Moodle        Aula Virtual
🔹 BFSS	         Beer Friends Stock System.
🔹 TICs	         Tecnologías de la Información y Comunicación.
🔹 Tipo 
de cerveza       Refiere a si es cerveza rubia, roja, Apa, Ipa, Honey, etc.
🔹 ISPC	         Instituto Superior Politécnico Córdoba
🔹 Front-end     Es todo lo que se puede observar del lado del cliente, es decir, el apartado visual de la aplicación.
🔹 Back-end      Desarrollo de la funcionalidad del sistema y coneccion y administración de la base de datos.
🔹 Javascript    Lenguaje de desarrollo de aplicaciones enfocadas a la web
🔹 Aplicación 
   Web	         Herramientas que los usuarios pueden utilizar accediendo a un servidor web a través de internet o de una intranet mediante un navegador.
🔹 Java	         Lenguaje de programación utilizado para el back end.

# 📝 **Resumen**

En la primera sección se realiza una introducción al mismo y se proporciona una visión general de la especificación de recursos del sistema. En la segunda sección del documento se realiza una descripción general del sistema, con el fin de conocer las principales funciones que éste debe realizar, los datos asociados y los factores, restricciones, supuestos y dependencias que afectan al desarrollo, sin entrar en excesivos detalles. Por último, la tercera sección del documento es aquella en la que se definen detalladamente los requisitos que debe satisfacer el sistema.

