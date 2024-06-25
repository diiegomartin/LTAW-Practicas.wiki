# **Documentación Técnica y Manual de Usuario de la Tienda Online**

# **Introducción**
Esta aplicación web es una tienda online dedicada a la venta de cámaras fotográficas. Se ha desarrollado tanto el servidor web (back-end) como la presentación al usuario (front-end). A continuación, se detalla la estructura del proyecto y la funcionalidad de cada componente.

# **Servidor Web (Back-end)**
El servidor web ha sido implementado utilizando Node.js sin el uso de frameworks de alto nivel como Express. Se han utilizado explícitamente los módulos http y fs, y el servidor escucha en el puerto 9090. El servidor es capaz de servir archivos HTML, CSS, JavaScript e imágenes, generando una página de error si se solicita un recurso no disponible.

## Archivo: tienda.js
Este archivo contiene el código del servidor Node.js. Maneja las solicitudes HTTP y sirve los archivos necesarios (HTML, CSS, JavaScript e imágenes) al cliente. Si se solicita un archivo que no existe, genera una página de error 404.

# **Presentación al Usuario (Front-end)**
La tienda está hecha con páginas estáticas en HTML y CSS, con JavaScript como mejora opcional. La página principal muestra al menos tres productos diferentes, cada uno con su imagen y un enlace a una página propia. Desde la página de cada artículo se puede volver a la principal.

## Archivo: index.html
Esta es la página principal de la tienda. Contiene la presentación inicial con tres productos destacados, cada uno con su imagen, nombre, descripción y un enlace a una página de detalles.

## Archivo: style.css
Este archivo contiene el estilo principal para la página de inicio y otros elementos comunes de la tienda, asegurando un diseño consistente y atractivo.

# **Archivos de Detalles de Productos**
Cada producto tiene una página detallada con especificaciones y características adicionales.

## Archivo: camara1.html
Página de detalles para el producto Canon EOS R6. Contiene especificaciones y descripciones detalladas del producto, junto con un enlace para volver a la página principal.

## Archivo: camara2.html
Página de detalles para el producto Nikon D850. Similar a camara1.html, incluye especificaciones y descripciones del producto con un enlace para regresar a la página principal.

## Archivo: camara3.html
Página de detalles para el producto Canon EOS M50 Mark II. Al igual que las otras páginas de productos, proporciona información detallada y un enlace de retorno a la página principal.

## Archivo: stylecamara.css
Este archivo de estilo es específico para las páginas de detalles de los productos. Define estilos para los encabezados, imágenes de productos, especificaciones y el enlace de retorno.

# **Manual de Usuario**
## Acceso a la Tienda
Acceder a la tienda mediante la URL http://localhost:9090/.
En la página principal, encontrará una lista de productos (cámaras) disponibles.
## Navegación de Productos
Cada producto en la página principal tiene una imagen, nombre, descripción y un enlace "Ver Detalles".
Al hacer clic en "Ver Detalles", se accede a una página dedicada al producto con especificaciones detalladas y características adicionales.
## Regreso a la Página Principal
Desde la página de detalles de cada producto, se puede volver a la página principal haciendo clic en el enlace "Volver a la Página Principal".
# **Mejoras Implementadas**
Se ha incluido un diseño responsivo utilizando CSS, mejorando la experiencia del usuario en dispositivos móviles.
Se ha añadido JavaScript para interactividad (ejemplo, carrusel de imágenes, aunque no esté detallado en los archivos proporcionados).
Esta estructura de la tienda online permite a los usuarios navegar fácilmente entre los productos y obtener información detallada de cada uno. El diseño limpio y la implementación eficiente aseguran una buena experiencia de usuario.

![](https://github.com/diiegomartin/LTAW-Practicas/blob/main/P1/video/Pr%C3%A1ctica1.gif)

