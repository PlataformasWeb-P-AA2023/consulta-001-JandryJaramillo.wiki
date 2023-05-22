MongoDB es una base de datos NoSQL de código abierto, altamente escalable y orientada a documentos. Es ampliamente utilizado en aplicaciones modernas que requieren almacenar grandes volúmenes de datos no estructurados. A continuación, se presenta un proceso de instalación de MongoDB.

Proceso de instalación de MongoDB

    Descarga del paquete de instalación: Accede al sitio web oficial de MongoDB (https://www.mongodb.com/es) y dirígete a la sección de descargas. Selecciona la versión adecuada para tu sistema operativo (Windows, macOS o Linux) y descarga el paquete de instalación correspondiente.

    Instalación en Windows:
    a. Ejecuta el archivo de instalación descargado (.msi) y sigue las instrucciones del asistente de instalación.
    b. Asegúrate de marcar la opción "Agregar MongoDB al PATH del sistema" para facilitar el acceso a las herramientas de línea de comandos.
    c. Selecciona la carpeta de destino y completa la instalación.
    
    ![imagen](https://github.com/PlataformasWeb-P-AA2023/consulta-001-JandryJaramillo/assets/72988667/f4640b08-4f24-402b-b32f-e16b81d0b9ea)

    Instalación en macOS:
    a. Abre el archivo de instalación descargado (.tgz) y extrae el contenido.
    b. Mueve el archivo extraído a la carpeta /usr/local/.
    c. Renombra la carpeta a "mongodb".
    d. Abre una terminal y establece la variable de entorno PATH para acceder a MongoDB desde cualquier ubicación.

    Instalación en Linux:
    a. Abre la terminal y navega hasta el directorio donde se encuentra el archivo de instalación descargado (.tgz).
    b. Ejecuta el siguiente comando para extraer el contenido: tar -zxvf nombre-del-archivo.tgz
    c. Mueve la carpeta extraída a /usr/local/ utilizando el siguiente comando: sudo mv mongodb-<versión> /usr/local/mongodb
    d. Establece la variable de entorno PATH para acceder a MongoDB desde cualquier ubicación.

    Configuración de MongoDB:
    a. Crea una carpeta para almacenar los datos de MongoDB. Por ejemplo, en Windows podría ser C:\data\db y en macOS o Linux /data/db.
    b. Abre una terminal o símbolo del sistema y ejecuta el comando mongod para iniciar el demonio de MongoDB. Asegurarse de que el directorio de datos creado anteriormente esté vacío.
    c. Si MongoDB se inicia correctamente, saldrá un mensaje indicando que está a la espera de conexiones en el puerto 27017.



Bibliografía:

    MongoDB. Sitio web oficial. Recuperado de: https://www.mongodb.com/es
    MongoDB Documentation. Recuperado de: https://docs.mongodb.com/
