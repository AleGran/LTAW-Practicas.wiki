## Índice
* [Requisitos](https://github.com/AleGran/LTAW-Practicas/wiki/Práctica-3#Requisitos)
* [Documentación Técnica](https://github.com/AleGran/LTAW-Practicas/wiki/Práctica-3#Documentación-Técnica)
* [Manual de Usuario](https://github.com/AleGran/LTAW-Practicas/wiki/Práctica-3#Manual-de-Usuario)
## Requisitos
Para esta práctica se pedía la realización de una aplicación web de chat, utilizando websockets a través de la biblioteca Socket.io, para que múltiples usuarios pudieran comunicarse a través de dicho chat en el navegador.
## Documentación Técnica
Se ha procedido a realizar esta práctica mediante la creación de un archivo server.js, cuya función es la creación de la aplicación mediante el uso del módulo express de node, y del funcionamiento del servidor web. En este archivo se gestionan todas las conexiones y desconexiones al servidor, así como la captación y el envío de diferentes tipos de mensajes al chat, ya sean comandos o mensajes públicos. El servidor escucha en el puerto 8080, si ese puerto está en uso, se puede cambiar en la línea 7 del archivo server.js, la variable PUERTO.
El archivo client.js es el encargado del envío de mensajes al servidor, ya sean comandos o mensajes de texto para mostrar en el chat. El mismo hace distinción entre mensajes enviados por el cliente o por otros clientes o el servidor, con el fin de tener un diseño más claro.
El archivo chat.css es el encargado del diseño del chat, teniendo una distinción clara entre los mensajes enviados por el cliente usuario o por el resto, mostrando los primeros a la derecha del chat y en un color distinto al resto, los cuales se muestran a la izquierda.
Por último, el archivo index.html se encarga del display del chat en el navegador.
## Manual de Usuario
Para lanzar la aplicación web basta con tener todos los archivos necesarios en la misma carpeta y ejecutar el archivo server.js en la terminal mediante el comando "node server.js". En caso de no tener node instalado sería necesario hacerlo.
Una vez ejecutado el archivo, se tendrá que abrir una nueva ventana del navegador y acceder a la dirección: "localhost:8080/". Tras acceder, se mostrará el chat y se podrá escribir en él.
Algunos comandos especiales son: /list, el cual muestra el número de clientes conectados al chat; /help, el cual muestra todos los comandos especiales disponibles; /hello, el cual hace que el servidor te salude; y /date, el cual te muestra la fecha y hora actuales. Todos estos mensajes y sus respuestas sólo se muestran al cliente que los ejecuta.
