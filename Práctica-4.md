# **Introducción**

La aplicación de chat desarrollada es una aplicación nativa de Electron que integra un servidor de chat con una interfaz gráfica que proporciona información detallada sobre el entorno y la funcionalidad del chat. A continuación se describe el propósito y funcionamiento de cada archivo de código involucrado en la aplicación.

![](https://github.com/diiegomartin/LTAW-Practicas/blob/main/P4/video/p4.gif)


***

# **Archivos de la Aplicación**
**package.json** 
> Este archivo define los metadatos del proyecto, incluyendo el nombre, la versión y las dependencias necesarias para ejecutar la aplicación. Las dependencias principales son Electron, Express, QRCode y Socket.IO. También define los scripts para iniciar la aplicación y el servidor.

**package-lock.json**
> Este archivo asegura que las versiones específicas de cada paquete se instalen, garantizando un entorno consistente.

**main.js**
> Este archivo es el punto de entrada de la aplicación Electron. Configura y crea una ventana del navegador que carga el archivo index.html, configurando las preferencias del navegador para permitir la integración de Node.js en la interfaz.

**server.js**
> Este archivo configura el servidor Express que maneja la lógica del chat. Utiliza Socket.IO para gestionar las conexiones en tiempo real entre el servidor y los clientes. El servidor emite eventos para la conexión de nuevos usuarios, la desconexión y la recepción de mensajes, asegurándose de que todos los mensajes sean visibles tanto en la interfaz de chat como en la pantalla principal de mensajes.

**chat.html**
> Este archivo define la estructura HTML de la interfaz de chat. Incluye un modal para ingresar el nombre de usuario, una lista de usuarios conectados y el área principal de chat donde se muestran los mensajes. También se incluye un script para manejar la lógica del chat en el cliente.

**chat.js**
>  Este archivo maneja la lógica del chat en el lado del cliente. Gestiona eventos de conexión, mensajes enviados y recibidos, y actualiza la interfaz de usuario en consecuencia. Los mensajes se envían al servidor y se reciben desde él, actualizando la interfaz de chat en tiempo real.

**index.html**
> Este archivo define la estructura HTML de la pantalla principal de la aplicación. Muestra la versión de Node.js, Chrome, Electron, la dirección IP del servidor y la URL del chat. También incluye un área para mostrar mensajes recibidos y un código QR que facilita la conexión desde dispositivos móviles.

**style.css**
> Este archivo contiene los estilos CSS para ambas interfaces (index.html y chat.html), asegurando una apariencia coherente y atractiva.


***

# **Funcionalidades**
Versión de Node, Electron y Chrome:La aplicación muestra las versiones actuales de Node.js, Electron y Chrome que se están utilizando, lo cual es importante para asegurar la compatibilidad y funcionamiento correcto de la aplicación.

* URL del Chat: 

La aplicación muestra la URL a la que los clientes deben conectarse para acceder al chat. Esta URL se genera dinámicamente utilizando la dirección IP de la máquina anfitriona, lo que asegura que siempre sea correcta independientemente de la configuración de red.

* Mostrar Mensajes de Otros Usuarios: 

Todos los mensajes enviados por los usuarios conectados se muestran en tiempo real tanto en la interfaz de chat como en la pantalla principal de mensajes. Esto proporciona una visión global de la actividad en el chat.

***


# **Mejoras**
* Código QR: 

Se ha implementado la funcionalidad de mostrar la URL de conexión como un código QR, lo que mejora la accesibilidad y facilita la conexión de nuevos usuarios desde dispositivos móviles.


Resumen
La combinación de estos archivos crea una aplicación de chat robusta y fácil de usar, que se ejecuta de manera nativa en Electron y proporciona una experiencia de usuario fluida con información en tiempo real y funcionalidades mejoradas para facilitar la conexión y el uso del chat.