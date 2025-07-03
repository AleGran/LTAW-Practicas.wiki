## Índice
* [Requisitos](https://github.com/AleGran/LTAW-Practicas/wiki/Práctica-1#Requisitos)
* [Documentación Técnica](https://github.com/AleGran/LTAW-Practicas/wiki/Práctica-1#Documentación-Técnica)
* [Manual de Usuario](https://github.com/AleGran/LTAW-Practicas/wiki/Práctica-1#Manual-de-Usuario)
## Requisitos
### Para esta práctica se pedía la realización de una aplicación web de una tienda, tanto el front-end como el back-end de esta, con un mínimo de tres productos y sus respectivas páginas. 
## Documentación Técnica
### Se ha procedido a realizar esta práctica mediante la creación de un archivo index.html, en el cual se encuentra el front-end de la tienda, desde el que se puede acceder a los recursos producto1.html, producto2.html y producto3.html con sus respectivas imágenes, los tres productos requeridos para la correcta realización de la práctica.
### El correcto funcionamiento de la página va a cargo del archivo tienda.js, siendo este el back-end de la tienda, encargándose de procesar las peticiones de recursos y su correcto envío.
### El diseño de la página web se encuentra en el archivo tienda.css.
## Manual de Usuario
### Para acceder a la tienda basta con tener todos los archivos necesarios en la misma carpeta que el archivo tienda.js y ejecutarlo mediante el comando "node tienda.js" en la terminal. En caso de no tener instalado node, habría que instalarlo. Tras esto, abrir una ventana del navegador e introducir la dirección: "localhost:8001/". Si ese puerto está en uso, bastaría con cambiar la constante PUERTO en el archivo tienda.js, en la línea 7.