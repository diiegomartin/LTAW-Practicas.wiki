# **ÍNDICE**
- [Descripción General](#descripción-general)
- [Estructura de Archivos](#estructura-de-archivos)
- [Funcionamiento](#funcionamiento)
- [Mejoras Implementadas](#mejoras-implementadas)

# **Descripción General**
La aplicación web de chat permite que múltiples usuarios se conecten y hablen entre sí a través del navegador. La aplicación consta de un servidor programado en Node.js que se comunica con los clientes utilizando la biblioteca socket.io. Los clientes acceden a la aplicación a través de un navegador web, interactuando con una interfaz desarrollada con HTML, CSS y JavaScript.
![](https://github.com/diiegomartin/LTAW-Practicas/blob/main/P3/videos/videop3.gif)

***

# **Estructura de Archivos**
1. index.html
El archivo index.html define la estructura de la interfaz de usuario de la aplicación web de chat. Incluye:

> Un modal para ingresar el nombre de usuario.
> Un contenedor de chat que muestra la lista de usuarios conectados y los mensajes del chat.
> La inclusión de los archivos style.css y chat.js, y la biblioteca de socket.io.

2. style.css
> El archivo style.css contiene las reglas de estilo para la aplicación. Define la apariencia de varios elementos como el modal de usuario, el contenedor de chat, la lista de usuarios y los mensajes de chat. También se encarga de la disposición visual de estos elementos para proporcionar una experiencia de usuario agradable.

3. chat.js
El archivo chat.js contiene la lógica del lado del cliente utilizando JavaScript. Se encarga de:

> Conectar con el servidor utilizando socket.io.
> Enviar y recibir mensajes del chat.
> Manejar la entrada del usuario y la visualización de mensajes.
> Actualizar la lista de usuarios conectados en tiempo real.

4. server.js
El archivo server.js es el servidor de la aplicación escrito en Node.js. Este archivo:

> Configura el servidor Express para servir los archivos estáticos y manejar las solicitudes de los clientes.
> Utiliza socket.io para manejar la comunicación en tiempo real entre el servidor y los clientes.
> Gestiona eventos de conexión y desconexión de usuarios.
> Maneja los mensajes de chat y comandos especiales como /help, /list, /hello y /date.


***

# **Funcionamiento**
## Servidor (server.js)
El servidor creado con Node.js y Express escucha en el puerto 9090 y sirve los archivos HTML, CSS y JS necesarios para la aplicación. Utiliza socket.io para gestionar la comunicación en tiempo real. Cuando un usuario se conecta:

* Se le pide un nombre de usuario.
* Se actualiza la lista de usuarios conectados y se envía un mensaje de bienvenida a los demás usuarios.
* Maneja la desconexión de usuarios y actualiza la lista en consecuencia.
* Los mensajes de chat se envían a todos los usuarios conectados.

## Cliente (index.html y chat.js)
* Al cargar la página, el usuario debe ingresar un nombre de usuario en un modal.
* Una vez ingresado, se muestra el contenedor de chat.
* Los mensajes se envían y reciben utilizando eventos de socket.io.
* La lista de usuarios conectados se actualiza en tiempo real.
* Los comandos especiales son procesados y se envían respuestas específicas.

***

# **Mejoras Implementadas**
1. Nicknames: Se solicita al usuario un nombre de usuario al iniciar la sesión.
2. Mostrar usuarios conectados: Se muestra una lista de usuarios conectados en la barra lateral.
