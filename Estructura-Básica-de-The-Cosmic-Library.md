
El proyecto está estructurado a través de una serie de carpetas, todas almacenadas dentro de la carpeta llamada "src". A continuación, se describen las carpetas y archivos clave presentes en esta estructura:

![](https://media.discordapp.net/attachments/908798431064109098/1109569227502919740/image.png?width=146&height=385)

- Carpeta "config": Contiene las funciones necesarias para la configuración de módulos específicos, como en el caso de Passport, que se encarga de la autenticación de usuarios.

- Carpeta "helpers": Almacena funciones que permiten realizar diversas acciones relacionadas con la autenticación de que el administrador ha iniciado sesión. Estas funciones ayudan a gestionar el acceso y los permisos dentro de la plataforma.

- Carpeta "models": Contiene los modelos o esquemas que se utilizan para definir la estructura de la base de datos MongoDB. Cada modelo representa una colección y define los documentos que se almacenarán en ella.

- Carpeta "public": Almacena el archivo CSS que define la estructura básica y el estilo visual de la plataforma. Este archivo se utiliza para personalizar la apariencia de la aplicación.

- Carpeta "routes": Se encarga de administrar y manejar las diferentes rutas (URLs) de la plataforma. Cada archivo en esta carpeta define las rutas y especifica qué archivo se debe renderizar al acceder a cada una.

- Carpeta "views": Almacena los archivos del motor Handlebars, que se encarga de generar las vistas y la parte visual de la plataforma. Estos archivos contienen el HTML y las variables dinámicas necesarias para mostrar la información al usuario.

Además de las carpetas mencionadas, hay tres archivos clave:

- Archivo ".env example": Es un ejemplo para que el usuario cree un archivo donde se almacenen las variables de entorno utilizadas en el proyecto. En este caso, se incluye la ruta donde se encuentra alojada la base de datos MongoDB. Se recomienda al usuario crear un archivo propio siguiendo este ejemplo para configurar las variables de entorno necesarias.

- Archivo "database.js": Se encarga de administrar la conexión con la base de datos MongoDB. Este archivo establece la conexión y proporciona las funciones necesarias para interactuar con la base de datos.

- Archivo "index.js": Es el archivo principal del proyecto. Aquí se ejecuta la plataforma y se inicializan todas las configuraciones necesarias, como la conexión con la base de datos y la configuración de los módulos utilizados.

Esta estructura de carpetas y archivos proporciona una organización clara y facilita el desarrollo y mantenimiento del proyecto en Node.js.