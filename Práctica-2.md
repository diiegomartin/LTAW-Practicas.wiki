## Índice de Contenido
- [Introducción](#introducción)
- [Base de Datos en Fichero JSON](#base-de-datos-en-fichero-json)
- [Página (Front-end)](#página-front-end)
- [Página del (Back-end)](#back-end)
- [Manual de Usuario](#manual-de-usuario)

# **Introducción**
Esta práctica expande una tienda on-line previa, añadiendo nuevas funcionalidades para mejorar la experiencia del usuario. La tienda permite a los usuarios navegar y comprar cámaras fotográficas a través de una interfaz web interactiva, con una base de datos en formato JSON para gestionar usuarios, productos y pedidos.

### Las principales características incluyen:

* Gestión de usuarios y productos.
* Páginas dinámicas para visualizar productos e interactuar con la tienda.
* Autenticación de usuarios.
* Carrito de compras para añadir y gestionar productos.
* Procesamiento de pedidos con recopilación de datos de envío y pago.
* El servidor atiende las peticiones en el puerto 9090, y la página principal incluye un buscador con autocompletado para facilitar la búsqueda de productos.

![](https://github.com/diiegomartin/LTAW-Practicas/blob/main/P2/videos/Screenshot_1.png)

***

# **Base de Datos en Fichero JSON**
El fichero tienda.json contiene la base de datos de la tienda. Incluye la siguiente información:

* Usuarios: Lista de usuarios registrados con sus datos: nombre de usuario, nombre real y correo electrónico. Ejemplo:
* Productos: Lista de productos disponibles, cada uno con nombre, descripción, precio y cantidad en stock.
* Pedidos: Registro de pedidos realizados, con nombre de usuario, dirección de envío, número de tarjeta y lista de productos comprados.


***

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


***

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


***

# **Manual de Usuario**
Introducción
Bienvenido a la tienda on-line de cámaras. Este manual le guiará a través de las diferentes funcionalidades de la tienda, incluyendo cómo navegar por la página, iniciar sesión, gestionar el carrito de compras y realizar un pedido.

1. Página Principal
> Al acceder a la tienda, se encontrará en la página principal. Aquí podrá ver una lista de productos disponibles con sus precios y opciones para ver más detalles o añadirlos al carrito.

_Navegación de productos:_
> Cada producto muestra una imagen, nombre, precio y stock disponible. Puede hacer clic en "Ver Detalles" para obtener más información sobre el producto.
> **Barra de búsqueda: **Utilice la barra de búsqueda en la parte superior para encontrar productos rápidamente. Al escribir 3 o más caracteres, aparecerán sugerencias automáticas.

![](https://github.com/diiegomartin/LTAW-Practicas/blob/main/P2/videos/Intro.gif)

2. Iniciar Sesión
Para realizar compras, es necesario iniciar sesión.
> **Acceder a la página de login:** Haga clic en "Log In" en la esquina superior izquierda.

> Ingresar credenciales: Introduzca su nombre de usuario y contraseña. Para esta práctica, los usuarios predefinidos son:
* Usuario: root, Contraseña: 1234
* Usuario: usuario, Contraseña: 1234
> **Inicio de sesión:** Si las credenciales son correctas, será redirigido a la página principal con su sesión iniciada.

![](https://github.com/diiegomartin/LTAW-Practicas/blob/main/P2/videos/InicioSesi%C3%B3n.gif)

3. Visualización de Productos
> Cada producto tiene su propia página con detalles específicos.

> Detalles del producto: Al hacer clic en "Ver Detalles" en la página principal, accederá a una página con información detallada del producto, incluyendo especificaciones y características. Además tienes la barra del buscador para encontrar uno en específico.

4. Añadir al Carrito
> **Botón "Añadir al Carrito":** En la página principal o en la página de detalles del producto, haga clic en el botón "Añadir al Carrito".

> **Gestión de stock:** El sistema verificará el stock disponible antes de añadir el producto al carrito.

> **Visualizar carrito:** Haga clic en el icono del carrito en la esquina superior derecha para acceder a su carrito.

> **Ajustar cantidades:** Puede cambiar la cantidad de cada producto directamente en la tabla del carrito.

> **Eliminar productos:** Haga clic en el icono de la papelera para eliminar un producto del carrito.

> Como dato importante, el stock podrá ser modíficado internamente unicamente si inicias sesión con el usuario de 'root'.

![](https://github.com/diiegomartin/LTAW-Practicas/blob/main/P2/videos/Carrito.gif)

5. Finalizar Compra
> Una vez que tenga todos los productos deseados en su carrito, puede proceder a finalizar la compra.

> **Acceder a la página de checkout:** Haga clic en el botón "Comprar" en la página del carrito.

> **Ingresar información de envío y pago:** Complete el formulario con su nombre, dirección, correo electrónico y número de tarjeta.

> **Confirmar compra:** Haga clic en "Confirmar Compra" para finalizar su pedido. Recibirá una confirmación y el pedido se registrará en la base de datos.

![](https://github.com/diiegomartin/LTAW-Practicas/blob/main/P2/videos/Compra.gif)