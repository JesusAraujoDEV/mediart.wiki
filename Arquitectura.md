# Arquitectura del Backend de Mediart

El backend de Mediart es el corazón de la plataforma, una robusta **API RESTful** diseñada para gestionar, recomendar y facilitar el descubrimiento de contenido multimedia. Construido sobre **Node.js y Express**, su arquitectura busca ser modular, escalable y fácil de mantener, integrando poderosas herramientas y servicios externos, incluyendo capacidades avanzadas de Inteligencia Artificial.

---

## 1. Visión General de la Arquitectura

La arquitectura de Mediart sigue predominantemente un **patrón monolítico por capas**, también conocido como **arquitectura de N-capas**. Esto significa que la aplicación está dividida en componentes lógicos, cada uno con una responsabilidad específica, que se comunican entre sí de forma estructurada.

En su esencia, Mediart funciona como un servidor de API centralizado que expone **endpoints RESTful** a los que el frontend (u otras aplicaciones) puede conectarse. La comunicación interna fluye de manera controlada, asegurando la separación de preocupaciones y la modularidad del código.

---

## 2. Capas y Componentes Principales

La estructura de carpetas del proyecto (`server/`) refleja directamente estas capas arquitectónicas:

### a) Capa de Presentación / API (Rutas)

* **Responsabilidad:** Es la "puerta de entrada" del backend. Se encarga de recibir las solicitudes HTTP, definir los endpoints de la API y orquestar la respuesta inicial. Su función principal es enrutar las solicitudes a la lógica de negocio correspondiente y devolver las respuestas HTTP formateadas (generalmente JSON).
* **Componentes Clave:**
    * **`routes/`**: Contiene la definición de todas las rutas de la API (`/api/auth`, `/api/users`, `/api/playlists`, etc.). Cada archivo dentro de esta carpeta probablemente agrupa rutas relacionadas con una entidad o funcionalidad específica. Aquí se definen los verbos HTTP (GET, POST, PUT, DELETE) y los controladores que manejarán la solicitud.
    * **`swagger/`**: Aunque no es una capa en sí misma, `swagger/` se integra estrechamente con la capa de presentación para documentar los endpoints y hacerlos accesibles de forma interactiva en `/api-docs`.

### b) Capa de Lógica de Negocio / Servicios

* **Responsabilidad:** El cerebro de la aplicación. Contiene toda la lógica de negocio, las reglas del dominio y las operaciones complejas. Es aquí donde se procesan los datos, se aplican las validaciones de negocio (más allá de la sintaxis), se coordina la interacción con la base de datos y se integran los servicios externos.
* **Componentes Clave:**
    * **`services/`**: Esta carpeta es fundamental. Cada archivo dentro de `services/` (ej., `userService.js`, `playlistService.js`) encapsula la lógica para una entidad o dominio específico. Aquí es donde se realizan las llamadas a las APIs externas (Spotify, TMDB, IGDB, Google Books) y a los modelos de IA (Gemini AI, DeepSeek AI) para generar recomendaciones o enriquecer datos. También interactúa con la capa de acceso a datos para obtener o persistir información.

### c) Capa de Acceso a Datos / Modelos

* **Responsabilidad:** Abstrae la lógica de interacción directa con la base de datos. Define la estructura de los datos, las relaciones entre ellos y proporciona métodos para realizar operaciones CRUD (Crear, Leer, Actualizar, Borrar).
* **Componentes Clave:**
    * **`db/models/`**: Contiene las definiciones de los modelos de datos (ej., `User.js`, `Playlist.js`, `Item.js`). Gracias a **Sequelize (ORM para PostgreSQL)**, estos modelos mapean las tablas de la base de datos a objetos JavaScript, simplificando las consultas y manipulaciones de datos.
    * **`db/migrations/`**: Gestiona los cambios en el esquema de la base de datos de manera controlada, asegurando que la estructura de la base de datos esté sincronizada con los modelos de la aplicación a medida que evoluciona.

### d) Capa de Middleware y Utilidades

* **Responsabilidad:** Contiene funcionalidades transversales que se aplican a múltiples partes de la aplicación antes o después de que la lógica principal se ejecute.
* **Componentes Clave:**
    * **`middlewares/`**: Incluye middlewares para:
        * **Autenticación (`Passport`):** Verifica la identidad del usuario (local, JWT).
        * **Validación (`Joi`):** Asegura que los datos de entrada cumplan con los esquemas definidos.
        * **Manejo de Errores:** Centraliza la gestión de errores para proporcionar respuestas consistentes al cliente.
    * **`schemas/`**: Define los esquemas de validación de datos utilizando **Joi**. Estos esquemas son utilizados por los middlewares para validar la entrada del usuario antes de que llegue a la lógica de negocio.
    * **`utils/`**: Contiene funciones auxiliares y estrategias de uso común que no pertenecen a una capa específica, como utilidades para la subida de imágenes (`Multer`), la gestión de tokens JWT, o configuraciones de **Nodemailer** para el envío de correos electrónicos.
    * **`uploads/`**: Directorio para almacenar archivos subidos por los usuarios (imágenes de perfil, portadas de playlists), gestionado por `Multer`.
    * **`templates/emails/`**: Contiene las plantillas HTML para los correos electrónicos enviados por la aplicación (ej., recuperación de contraseña), gestionados por `Nodemailer`.

---

## 3. Flujo de Datos y Solicitudes (Ejemplo Típico)

Imagina un usuario que quiere buscar recomendaciones:

1.  **Solicitud del Cliente:** El frontend envía una solicitud HTTP GET a `/api/recommendations` con parámetros de búsqueda (ej., `?genre=Fantasy`).
2.  **Capa de Presentación (`routes/`):**
    * La ruta correspondiente en `routes/recommendations.js` recibe la solicitud.
    * **Middlewares de Autenticación (`middlewares/auth.js` con Passport):** Primero, se verifica si el usuario está autenticado y autorizado para hacer la solicitud (si la ruta lo requiere).
    * **Middlewares de Validación (`middlewares/validation.js` con Joi y `schemas/`):** Los parámetros de la solicitud (`genre=Fantasy`) son validados contra un esquema definido en `schemas/recommendation.js` para asegurar que son correctos y seguros. Si hay un error, se envía una respuesta de error.
3.  **Capa de Lógica de Negocio (`services/`):**
    * Si la autenticación y validación son exitosas, la solicitud se pasa a un método en `services/recommendationService.js`.
    * Este servicio contiene la lógica para generar recomendaciones. Podría:
        * Consultar la base de datos (`db/models/`) para el historial de usuario o preferencias.
        * Hacer llamadas a **APIs externas** (ej., TMDB, Spotify) para obtener datos de contenido relevantes.
        * Interactuar con los **modelos de IA (Gemini AI, DeepSeek AI)** para generar recomendaciones avanzadas basadas en los parámetros y datos recopilados.
4.  **Capa de Acceso a Datos (`db/models/`):**
    * Si el servicio necesita interactuar con la base de datos (ej., guardar una nueva recomendación en una playlist del usuario), llama a los métodos definidos en los modelos de Sequelize.
5.  **Respuesta al Cliente:**
    * Una vez que el servicio de recomendación ha procesado la lógica y obtenido los datos, devuelve el resultado a la capa de rutas.
    * La ruta formatea estos datos como una respuesta JSON y los envía de vuelta al cliente.
    * Si ocurre un error en cualquier capa, los **middlewares de manejo de errores** lo capturan, lo registran y envían una respuesta de error adecuada al cliente.

---

## 4. Integraciones Externas y su Rol

Mediart se potencia significativamente con la integración de servicios externos:

* **APIs de Contenido (Spotify, TMDB, IGDB, Google Books):**
    * Son consumidas principalmente por la **capa de servicios (`services/`)**. Cuando un usuario busca o solicita recomendaciones, los servicios actúan como orquestadores, obteniendo datos en tiempo real de estas APIs para enriquecer la base de datos interna, proporcionar información detallada sobre ítems multimedia o usarlos como base para las recomendaciones.
    * Esto permite a Mediart ofrecer una vasta gama de contenido sin tener que almacenar y mantener toda esa información directamente.

* **Inteligencia Artificial (Gemini AI, DeepSeek AI):**
    * La IA es un componente clave para las **recomendaciones personalizadas**. Los modelos de IA son invocados por la **capa de servicios (`services/`)** cuando se solicitan recomendaciones.
    * Pueden utilizar los datos de la base de datos de Mediart (preferencias del usuario, historial) y la información de las APIs externas para generar sugerencias altamente relevantes y contextualizadas, yendo más allá de los algoritmos de filtrado colaborativo tradicionales.

---

## 5. Tecnologías Clave y su Aplicación

Cada tecnología juega un rol vital en la robustez de la arquitectura:

* **Node.js y Express:** Proveen el entorno de ejecución asíncrono y el framework minimalista para construir la API RESTful, facilitando el manejo de rutas, middlewares y la configuración del servidor.
* **Sequelize (ORM para PostgreSQL):** Abstrae las operaciones de base de datos, permitiendo trabajar con objetos JavaScript en lugar de SQL puro. Esto agiliza el desarrollo, reduce errores y facilita las migraciones.
* **Passport (Autenticación JWT y local):** Un middleware de autenticación flexible que maneja la lógica de inicio de sesión, registro y la verificación de tokens JWT, asegurando que solo los usuarios autorizados accedan a los recursos protegidos.
* **Joi (Validación de datos):** Utilizado para definir esquemas robustos y asegurar que los datos de entrada de las solicitudes cumplen con un formato y contenido esperados, previniendo errores y vulnerabilidades.
* **Swagger (Documentación interactiva de la API):** Facilita la documentación automática y la interacción con los endpoints de la API, crucial para el desarrollo frontend y para otros desarrolladores que consuman la API.
* **Multer (Manejo de archivos y uploads):** Un middleware para Node.js que simplifica la subida de archivos (como imágenes de perfil o portadas de playlists) al servidor.
* **Nodemailer (Envío de emails):** Permite enviar correos electrónicos transaccionales, como confirmaciones de registro o enlaces de recuperación de contraseña, integrándose en la capa de servicios o utilidades.
* **Docker y Docker Compose:** Proporcionan un entorno de desarrollo y despliegue consistente y aislado, empaquetando la aplicación y su base de datos en contenedores. Esto resuelve problemas de compatibilidad y facilita la puesta en marcha del proyecto.

---

## 6. Consideraciones de Escalabilidad y Mantenibilidad

La arquitectura de Mediart, aunque monolítica, ha sido diseñada con ciertos principios que favorecen su escalabilidad y mantenibilidad:

* **Separación de Responsabilidades:** Cada capa y componente tiene una función clara, lo que facilita el desarrollo paralelo, la comprensión del código y la depuración.
* **Modularidad:** El uso de módulos y carpetas específicas (`services/`, `routes/`, `db/models/`) permite que el código sea más organizado y reutilizable.
* **ORM (Sequelize):** Simplifica la gestión de la base de datos y permite una migración más sencilla a diferentes sistemas de bases de datos relacionales si fuera necesario en el futuro.
* **Dockerización:** Facilita el despliegue en diferentes entornos y la horizontalidad (añadir más instancias del servidor) si la demanda crece.
* **APIs Externas y IA:** Delegar el manejo de grandes volúmenes de datos de contenido y la lógica de recomendación compleja a servicios externos e IA reduce la carga en el servidor principal de Mediart, permitiéndole centrarse en la orquestación.

En resumen, la arquitectura de Mediart es un sistema bien estructurado que equilibra la simplicidad de un monolito con la modularidad necesaria para un desarrollo ágil y una futura expansión.

---