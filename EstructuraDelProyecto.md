# Estructura Detallada del Proyecto Backend de Mediart

La organización del código del backend de Mediart sigue una estructura modular y lógica, diseñada para reflejar su arquitectura por capas y facilitar el desarrollo, mantenimiento y escalabilidad. Cada directorio encapsula responsabilidades específicas, promoviendo la **separación de preocupaciones** y una clara división de la lógica de la aplicación.

---

## 1. Directorio Raíz del Backend (`server/`)

El directorio `server/` es el punto de partida del proyecto backend. Aloja los archivos de configuración esenciales y las subcarpetas principales que organizan el código fuente de la aplicación.

* **`server.js`**:
    * **Propósito**: Es el **punto de entrada** principal para la ejecución de la aplicación Node.js/Express.
    * **Función**: Su rol es inicializar el servidor Express, configurar middlewares globales fundamentales (como CORS para gestionar los orígenes permitidos, o body-parser para procesar los cuerpos de las solicitudes HTTP), establecer la conexión con la base de datos PostgreSQL, y "montar" todas las rutas de la API para que estén disponibles. También se encarga de iniciar el servidor para que escuche las solicitudes entrantes en un puerto específico. Aquí se integra la configuración de Swagger para la documentación interactiva de la API.

* **`.env`**:
    * **Propósito**: Un archivo crucial para la **gestión de variables de entorno**. Almacena configuraciones sensibles y específicas del entorno (como desarrollo, pruebas o producción).
    * **Contenido**: Incluye datos como credenciales de conexión a la base de datos (usuario, contraseña, host, puerto, URL de conexión), claves y secretos para diversas APIs externas (Spotify, TMDB, IGDB, Google Books, Gemini AI, DeepSeek AI, ImgBB), el secreto para la firma de JSON Web Tokens (JWT), y las URLs de origen permitidas tanto para el frontend como para el backend (`CLIENT_URL`, `BACKEND_URL`, `CORS_WHITELIST`).
    * **Importancia**: Mantiene la información confidencial fuera del control de versiones (Git) y permite una configuración flexible y segura del despliegue en diferentes entornos operativos.

* **`.env-example`**:
    * **Propósito**: Actúa como una plantilla o referencia.
    * **Función**: Muestra a los desarrolladores cuáles son las variables de entorno necesarias para que la aplicación funcione correctamente, facilitando la configuración inicial del entorno de desarrollo.

* **`package.json`**:
    * **Propósito**: Es el **manifiesto del proyecto Node.js**.
    * **Contenido**: Define los metadatos esenciales del proyecto (nombre, versión, descripción), lista todas las dependencias del proyecto (paquetes npm que la aplicación necesita para funcionar, bajo `dependencies`), las dependencias de desarrollo (`devDependencies`), y los scripts de ejecución personalizados (como `npm run dev` para iniciar el servidor en modo desarrollo, `npm run migrations:run` para aplicar migraciones de base de datos, etc.).

* **`package-lock.json`**:
    * **Propósito**: Asegurar la **consistencia en las instalaciones de dependencias**.
    * **Función**: Registra las versiones exactas y hash criptográficos de todas las dependencias instaladas, incluyendo sus dependencias anidadas. Esto garantiza que, no importa cuándo o dónde se ejecute `npm install`, todos los desarrolladores y entornos de despliegue usarán exactamente las mismas versiones de las librerías, previniendo posibles errores o comportamientos inconsistentes debido a actualizaciones automáticas de dependencias.

---

## 2. Directorios de Componentes por Capa Arquitectónica

La mayor parte del código lógico y funcional de la aplicación se organiza en subdirectorios que corresponden directamente a las capas arquitectónicas del backend.

### a) `routes/` (Capa de Presentación / API)

* **Propósito**: Contiene los **controladores de ruta** que definen los diversos endpoints de la API RESTful. Cada archivo en este directorio es responsable de agrupar rutas lógicamente relacionadas a una entidad o funcionalidad específica, lo que mejora la organización y la legibilidad.
* **Contenido Típico**:
    * `authRoutes.js`: Maneja las rutas relacionadas con la autenticación de usuarios (registro, inicio de sesión, recuperación de contraseña).
    * `userRoutes.js`: Gestiona las rutas para la administración de perfiles de usuario, relaciones de seguidores, etc.
    * `playlistRoutes.js`: Define las rutas para la creación, lectura, actualización, eliminación (CRUD) y colaboración en playlists.
    * `itemRoutes.js`: Rutas dedicadas a la gestión de ítems multimedia dentro de la plataforma.
    * `searchRoutes.js`: Implementa los endpoints para la funcionalidad de búsqueda avanzada.
    * `recommendationRoutes.js`: Define las rutas para solicitar y recibir recomendaciones personalizadas.
* **Interacciones Clave**:
    * Reciben directamente las solicitudes HTTP desde las aplicaciones cliente (ej., el frontend de Mediart).
    * Actúan como orquestadores, aplicando **middlewares** para preprocesar las solicitudes (como autenticación o validación) antes de pasarlas a la capa de lógica de negocio.
    * Delegar la ejecución de la lógica de negocio a los servicios correspondientes y formatear las respuestas HTTP para el cliente.

### b) `services/` (Capa de Lógica de Negocio)

* **Propósito**: Este es el **"cerebro" de la aplicación**, albergando toda la lógica de negocio central, las reglas del dominio y la coordinación entre la base de datos y los servicios externos.
* **Contenido Típico**:
    * `authService.js`: Lógica detallada para el proceso de autenticación, incluyendo la creación de usuarios, gestión de sesiones y generación de tokens JWT.
    * `userService.js`: Implementa las reglas de negocio para la gestión de usuarios, como la actualización de perfiles o la gestión de relaciones de seguimiento.
    * `playlistService.js`: Contiene la lógica compleja para la creación, edición, eliminación y colaboración en playlists.
    * `itemService.js`: Lógica para la manipulación y normalización de datos de ítems multimedia.
    * `searchService.js`: Centraliza la lógica para construir y ejecutar consultas a las diversas APIs externas de contenido (Spotify, TMDB, IGDB, Google Books) y procesar sus resultados.
    * `recommendationService.js`: Es la pieza clave que contiene los algoritmos propios de recomendación y, crucialmente, la interacción y el procesamiento de los resultados de los modelos de Inteligencia Artificial (Gemini AI, DeepSeek AI) para generar sugerencias personalizadas.
* **Interacciones Clave**:
    * Acceden a la **capa de base de datos** (`db/models/`) para realizar operaciones de persistencia (guardar, actualizar, eliminar) o recuperación de datos.
    * Realizan llamadas directas a las **APIs externas** (Google Books, IGDB, Spotify, TMDB) para obtener datos de contenido en tiempo real o para complementar la información existente.
    * Integran y orquestan las llamadas a los **modelos de Inteligencia Artificial** (DeepSeek AI, Gemini AI) para potenciar las funcionalidades de recomendación.
    * Pueden hacer uso de utilidades específicas para la subida de imágenes, como el "ImgBB Uploader".

### c) `db/` (Capa de Acceso a Datos)

* **Propósito**: Encapsula toda la lógica y configuración relacionadas con la interacción directa con la base de datos PostgreSQL. Esta separación garantiza que los cambios en la base de datos no afecten a otras partes de la aplicación.
* **Subdirectorios y Archivos Clave**:
    * **`db/models/`**:
        * **Propósito**: Define los **modelos de Sequelize**. Cada archivo JavaScript dentro de esta carpeta representa un modelo de datos que se mapea directamente a una tabla en la base de datos PostgreSQL.
        * **Contenido**: Incluye definiciones de esquemas de tablas (campos, tipos de datos), relaciones entre modelos (uno a uno, uno a muchos, muchos a muchos) y métodos de instancia o clase asociados.
        * **Importancia**: Proporciona una interfaz de programación orientada a objetos (ORM) para interactuar con la base de datos de manera intuitiva y segura, sin necesidad de escribir SQL directamente.
    * **`db/migrations/`**:
        * **Propósito**: Contiene los **archivos de migración de Sequelize**. Las migraciones son scripts que permiten modificar el esquema de la base de datos de manera programática y versionada.
        * **Función**: Cada archivo de migración describe cómo aplicar (crear tablas, añadir columnas) y cómo revertir (eliminar tablas, quitar columnas) cambios en la estructura de la base de datos.
        * **Importancia**: Facilita el control de versiones de la base de datos y asegura que todos los entornos (desarrollo, producción) tengan el mismo esquema de base de datos.
    * **`db/config/config.json` (o similar)**:
        * **Propósito**: Archivo de configuración para Sequelize.
        * **Contenido**: Define las credenciales de conexión a la base de datos y otras opciones específicas para diferentes entornos (desarrollo, prueba, producción).

* **Interacciones Clave**:
    * Es invocada y gestionada por la **capa de lógica de negocio (`services/`)** para todas las operaciones de persistencia y recuperación de datos.
    * Establece y mantiene la conexión directa con la **base de datos PostgreSQL**.

---

## 3. Directorios de Funcionalidades Transversales y Utilidades

Estos directorios contienen código que se utiliza en varias partes de la aplicación y que no se ajusta estrictamente a una de las capas principales, sino que proporciona servicios o herramientas de apoyo.

### a) `middlewares/`

* **Propósito**: Contiene las **funciones middleware personalizadas de Express**. Un middleware es una función que tiene acceso al objeto de solicitud (`req`), al objeto de respuesta (`res`) y a la siguiente función middleware en el ciclo de solicitud/respuesta de la aplicación.
* **Contenido Típico**:
    * `authMiddleware.js`: Contiene la lógica para la autenticación y autorización de usuarios, a menudo integrada con **Passport.js**. Aquí se verifica la validez de los JSON Web Tokens (JWT) para proteger las rutas.
    * `validationMiddleware.js`: Utiliza **Joi** para interceptar las solicitudes y validar que los datos de entrada (ej., cuerpo de una petición POST) cumplen con los esquemas definidos, previniendo datos malformados o maliciosos antes de que lleguen a la lógica de negocio.
    * `errorHandler.js`: Un middleware centralizado para capturar y manejar errores que ocurren en la aplicación. Asegura que las respuestas de error al cliente sean consistentes y que los errores se registren adecuadamente.
* **Interacciones Clave**:
    * Son aplicados a las **rutas de la API (`routes/`)** para preprocesar las solicitudes o post-procesar las respuestas.
    * Se apoyan en las **utilidades de autenticación** (Passport.js) y los **esquemas de validación** (Joi).

### b) `schemas/`

* **Propósito**: Almacena las **definiciones de esquemas de validación de datos utilizando la librería Joi**.
* **Contenido Típico**:
    * `userSchema.js`: Define la estructura y las reglas de validación para los datos de registro o actualización de un usuario (ej., formato de email, longitud de contraseña).
    * `playlistSchema.js`: Define el esquema esperado para la creación o modificación de playlists.
    * `itemSchema.js`: Contiene las reglas de validación para los datos de ítems multimedia.
* **Interacciones Clave**: Son consumidos directamente por los **middlewares de validación** en `middlewares/validationMiddleware.js`.

### c) `utils/`

* **Propósito**: Contiene **funciones de utilidad y módulos auxiliares** que son genéricos, reutilizables en múltiples partes del proyecto y no pertenecen estrictamente a una capa de negocio específica.
* **Contenido Típico**:
    * `authUtils.js`: Podría contener funciones para la generación, firma y verificación de JSON Web Tokens (JWT) o estrategias específicas de Passport.
    * `imageUploader.js`: Encapsula la lógica para interactuar con un servicio de almacenamiento de imágenes externo como ImgBB, incluyendo la subida, eliminación o gestión de URLs de imágenes.
    * `emailSender.js`: Módulo que configura y utiliza **Nodemailer** para enviar correos electrónicos transaccionales de manera programática.
    * `aiClient.js`: Clientes o wrappers para interactuar con las APIs de Google Gemini AI y DeepSeek AI.
* **Interacciones Clave**: Diversas capas (rutas, servicios) pueden importar y utilizar estas utilidades para realizar tareas comunes. Las utilidades de autenticación (Passport.js) y el uploader de ImgBB son ejemplos concretos de módulos dentro de esta categoría.

### d) `uploads/`

* **Propósito**: Es un **directorio del sistema de archivos** destinado al almacenamiento temporal o permanente de archivos que los usuarios suben a la aplicación.
* **Contenido**: Típicamente, contiene imágenes de perfil, portadas de playlists, u otros archivos multimedia cargados.
* **Importancia**: Aunque los archivos se guarden inicialmente aquí por **Multer**, a menudo se suben posteriormente a un servicio de almacenamiento en la nube (como ImgBB en este caso) para una mayor escalabilidad y gestión de recursos, manteniendo el servidor ligero. Se requiere especial atención a la seguridad para evitar el acceso no autorizado a estos archivos.
* **Interacciones Clave**: Los archivos se colocan aquí por el middleware de carga de archivos (Multer) y luego pueden ser procesados por una utilidad como el "ImgBB Uploader" para su destino final en el servicio externo ImgBB.

### e) `swagger/`

* **Propósito**: Contiene los **archivos de configuración y las definiciones de la especificación OpenAPI/Swagger** que describen la API de Mediart.
* **Contenido**: Generalmente archivos YAML o JSON que detallan los endpoints de la API, sus métodos HTTP, los parámetros esperados (de ruta, consulta, cuerpo), los modelos de datos de entrada y salida, los esquemas de autenticación y los códigos de respuesta.
* **Interacciones Clave**: Es consumido por librerías como `swagger-ui-express` en el archivo `server.js` para generar y servir la interfaz de usuario interactiva de Swagger, que documenta todas las **rutas de la API**.

### f) `templates/emails/`

* **Propósito**: Almacena las **plantillas (generalmente HTML o de texto plano)** utilizadas para generar los correos electrónicos enviados por la aplicación.
* **Contenido Típico**: Plantillas para correos de bienvenida, recuperación de contraseña, notificaciones, etc.
* **Interacciones Clave**: Son cargadas y procesadas por los módulos de envío de correo (como el configurado con Nodemailer en `utils/emailSender.js`) para personalizar los mensajes antes de enviarlos.

---