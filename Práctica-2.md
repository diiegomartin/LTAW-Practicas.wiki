# **Introducción**
Esta práctica expande una tienda on-line previa, añadiendo nuevas funcionalidades para mejorar la experiencia del usuario. La tienda permite a los usuarios navegar y comprar cámaras fotográficas a través de una interfaz web interactiva, con una base de datos en formato JSON para gestionar usuarios, productos y pedidos.

### Las principales características incluyen:

* Gestión de usuarios y productos.
* Páginas dinámicas para visualizar productos e interactuar con la tienda.
* Autenticación de usuarios.
* Carrito de compras para añadir y gestionar productos.
* Procesamiento de pedidos con recopilación de datos de envío y pago.
* El servidor atiende las peticiones en el puerto 9090, y la página principal incluye un buscador con autocompletado para facilitar la búsqueda de productos.


# **Base de Datos en Fichero JSON**
El fichero tienda.json contiene la base de datos de la tienda. Incluye la siguiente información:

* Usuarios: Lista de usuarios registrados con sus datos: nombre de usuario, nombre real y correo electrónico. Ejemplo:
* Productos: Lista de productos disponibles, cada uno con nombre, descripción, precio y cantidad en stock.
* Pedidos: Registro de pedidos realizados, con nombre de usuario, dirección de envío, número de tarjeta y lista de productos comprados.


# **Páginas del Front-End**
1. Página Principal (index.html):
> Muestra todos los productos disponibles.
> Incluye una barra de búsqueda con autocompletado.
> Opciones de login y visualización del carrito.

2. Páginas de Producto (camara1.html, camara2.html, camara3.html):
> Detallan la información de cada producto, con especificaciones y características.

3. Página de Login (login.html):
> Formulario para que los usuarios inicien sesión.
> Valida los datos con la base de datos JSON.

4. Carrito de Compras (carrito.html):
> Muestra los productos añadidos al carrito.
> Permite ajustar cantidades y ver el total.

5. Procesamiento del Pedido (checkout.html):
> Formulario para finalizar la compra.
> Solicita datos de envío y pago.
> Confirma y registra el pedido.

# **Back-end**
El back-end de la tienda on-line se encarga de gestionar las peticiones del cliente, acceder a la base de datos en formato JSON y servir las páginas y datos necesarios. La implementación se realiza con Node.js, utilizando el módulo http para crear el servidor y el módulo fs para manejar el sistema de archivos. El servidor está configurado para atender las peticiones en el puerto 9090.

## Configuración del Servidor
> El servidor escucha en el puerto 9090 y maneja diferentes tipos de peticiones HTTP. Dependiendo del tipo de petición (GET o POST) y la URL solicitada, el servidor responde con los archivos correspondientes o realiza acciones específicas, como la autenticación de usuarios.

## Gestión de Archivos Estáticos
> El servidor sirve archivos estáticos como HTML, CSS, JavaScript e imágenes. Utiliza el módulo fs para leer los archivos del sistema y enviarlos al cliente con el tipo MIME correspondiente.

## Autenticación de Usuarios
> Para el proceso de login, el servidor maneja peticiones POST en la ruta /login. Al recibir una solicitud de login, el servidor lee el fichero tienda.json para verificar las credenciales del usuario. Si el usuario existe y las credenciales son correctas, se responde con un mensaje de éxito; de lo contrario, se devuelve un error.

## Base de Datos en JSON
> La base de datos de la tienda se almacena en un archivo JSON (tienda.json). Este archivo contiene datos de usuarios, productos y pedidos. El servidor lee y escribe en este archivo para gestionar los datos de la tienda, asegurando que toda la información esté centralizada y sea fácilmente accesible.


En resumen, el back-end de la tienda on-line proporciona un entorno robusto para manejar las peticiones del cliente, gestionar la autenticación de usuarios y servir los archivos necesarios, todo mientras interactúa con una base de datos en formato JSON para mantener la información de la tienda actualizada.