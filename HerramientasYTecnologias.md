# Herramientas y Tecnologías del Backend de Mediart

El backend de Mediart está construido con una selección de herramientas y tecnologías modernas y robustas, cada una elegida por su capacidad para ofrecer rendimiento, escalabilidad y facilidad de desarrollo. Este stack permite manejar desde la autenticación de usuarios hasta las complejas integraciones con inteligencia artificial y servicios externos.

---

## 1. Node.js y Express: El Corazón del Servidor

* **Node.js**: Es un **entorno de ejecución de JavaScript del lado del servidor** que permite construir aplicaciones de red escalables y de alto rendimiento. Su naturaleza asíncrona y basada en eventos lo hace ideal para APIs RESTful, donde se manejan múltiples conexiones concurrentes de manera eficiente sin bloquear el hilo principal.
    * **Ventajas en Mediart**: Permite construir un servidor API rápido y ligero. Su ecosistema de paquetes (npm) es vasto, lo que facilita la integración de librerías para casi cualquier funcionalidad que Mediart necesite.
    * **Aplicación en Mediart**: Ejecuta toda la lógica del backend, desde el manejo de solicitudes HTTP hasta la interacción con la base de datos y las APIs externas.

* **Express**: Un **framework de aplicación web minimalista y flexible para Node.js**. Proporciona un conjunto robusto de características para desarrollar aplicaciones web y APIs.
    * **Ventajas en Mediart**: Simplifica el manejo de rutas, la gestión de middlewares (como Passport o Joi), y la estructuración de la aplicación en módulos. Su flexibilidad permite adaptarse a las necesidades específicas de Mediart sin imponer demasiadas restricciones.
    * **Aplicación en Mediart**: Define los endpoints de la API, configura los middlewares globales y maneja el flujo de solicitudes y respuestas HTTP.

---

## 2. Sequelize: ORM para PostgreSQL

* **Sequelize**: Es un **Object-Relational Mapper (ORM)** para Node.js. Permite interactuar con bases de datos relacionales (como PostgreSQL, que usa Mediart) utilizando objetos JavaScript en lugar de escribir consultas SQL directamente.
    * **Ventajas en Mediart**:
        * **Abstracción de Base de Datos**: Reduce la necesidad de escribir SQL complejo, lo que acelera el desarrollo y disminuye la probabilidad de errores.
        * **Manejo de Migraciones**: Facilita la evolución del esquema de la base de datos de manera controlada y versionada.
        * **Seguridad**: Ayuda a prevenir ataques de inyección SQL al parametrizar automáticamente las consultas.
        * **Portabilidad**: Si en el futuro se necesitara cambiar a otra base de datos relacional compatible, Sequelize facilita la transición.
    * **Aplicación en Mediart**: Define los modelos de datos (usuarios, playlists, ítems multimedia), gestiona las relaciones entre ellos, y ejecuta todas las operaciones CRUD (Crear, Leer, Actualizar, Eliminar) en la base de datos PostgreSQL.
* **PostgreSQL**: Es un **sistema de gestión de bases de datos relacionales de código abierto (DBMS)** conocido por su robustez, extensibilidad y cumplimiento de estándares.
    * **Ventajas en Mediart**: Ofrece alta integridad de datos, soporta transacciones complejas y es muy fiable. Es una opción sólida para aplicaciones que requieren datos estructurados y relaciones complejas.
    * **Aplicación en Mediart**: Almacena toda la información persistente de la aplicación, como datos de usuarios, playlists, configuraciones y metadatos de los ítems multimedia.

---

## 3. Passport: Autenticación Robusta

* **Passport**: Es un **middleware de autenticación modular para Node.js**. Admite una amplia variedad de estrategias de autenticación (local, JWT, OAuth con terceros, etc.).
    * **Ventajas en Mediart**: Proporciona un sistema de autenticación seguro y flexible. Al ser modular, permite implementar fácilmente la autenticación local (con usuario y contraseña) y la autenticación basada en JSON Web Tokens (JWT), que es ideal para APIs RESTful sin estado.
    * **Aplicación en Mediart**: Gestiona el registro de usuarios, el inicio de sesión, la protección de rutas mediante tokens JWT y la recuperación de contraseña, asegurando que solo los usuarios autorizados accedan a recursos específicos.

---

## 4. Joi: Validación de Datos Esquemática

* **Joi**: Es un **validador de esquemas de datos para JavaScript**. Permite definir estructuras y tipos de datos esperados para la entrada de la API y validar los datos contra esos esquemas.
    * **Ventajas en Mediart**:
        * **Robustez de la API**: Garantiza que los datos recibidos por el backend son válidos y seguros antes de ser procesados por la lógica de negocio, evitando errores y posibles vulnerabilidades (ej., inyección de datos maliciosos).
        * **Claridad de la API**: Actúa como documentación implícita de los datos que espera cada endpoint.
        * **Experiencia del Desarrollador**: Simplifica la validación compleja con una sintaxis declarativa.
    * **Aplicación en Mediart**: Valida las cargas útiles (payloads) de las solicitudes (cuerpos, parámetros de consulta, encabezados), asegurando que los usuarios envíen datos con el formato y contenido correctos para operaciones como registro, creación de playlists, etc.

---

## 5. Swagger (OpenAPI): Documentación Interactiva de la API

* **Swagger (parte de la especificación OpenAPI)**: Es un conjunto de herramientas de código abierto para diseñar, construir, documentar y consumir APIs RESTful.
    * **Ventajas en Mediart**:
        * **Documentación Automatizada**: Genera documentación interactiva de la API directamente desde el código o una especificación YAML/JSON.
        * **Facilita el Consumo**: Permite a los desarrolladores frontend (o terceros) entender y probar los endpoints de la API sin necesidad de herramientas externas como Postman, lo que agiliza la integración.
        * **Control de Calidad**: Ayuda a mantener la coherencia y el estándar en el diseño de la API.
    * **Aplicación en Mediart**: Proporciona una interfaz web (`/api-docs`) donde se pueden ver todos los endpoints, sus métodos, parámetros esperados, modelos de respuesta y probarlos en tiempo real. Esto es invaluable para el desarrollo y mantenimiento del backend.

---

## 6. Multer: Manejo de Archivos

* **Multer**: Es un **middleware de Node.js para manejar `multipart/form-data`**, principalmente utilizado para la subida de archivos.
    * **Ventajas en Mediart**: Simplifica la recepción y procesamiento de archivos binarios enviados desde el cliente (ej., imágenes). Maneja la lectura del flujo de datos, la escritura en disco y la gestión de metadatos del archivo.
    * **Aplicación en Mediart**: Se utiliza para gestionar la carga de imágenes de perfil de usuario y las portadas de las playlists, guardándolas en el directorio `uploads/`.

---

## 7. Nodemailer: Envío de Emails

* **Nodemailer**: Es un **módulo para Node.js que permite el envío fácil de correos electrónicos**.
    * **Ventajas en Mediart**: Facilita la comunicación automatizada con los usuarios sin tener que lidiar directamente con los protocolos de correo electrónico (SMTP).
    * **Aplicación en Mediart**: Se utiliza para funcionalidades críticas como el envío de enlaces de recuperación de contraseña y, potencialmente, para notificaciones de registro o actividad en el futuro, utilizando plantillas de correo personalizadas desde `templates/emails/`.

---

## 8. Docker y Docker Compose: Contenerización para Consistencia

* **Docker**: Es una **plataforma para desarrollar, enviar y ejecutar aplicaciones dentro de contenedores**. Un contenedor es un paquete estandarizado de software que incluye todo lo necesario para que una aplicación se ejecute: código, tiempo de ejecución, bibliotecas del sistema, etc.
* **Docker Compose**: Es una **herramienta para definir y ejecutar aplicaciones Docker de varios contenedores**. Utiliza un archivo YAML para configurar los servicios de la aplicación.
    * **Ventajas en Mediart**:
        * **Entorno Consistente**: Garantiza que el backend (Node.js) y la base de datos (PostgreSQL) se ejecuten en el mismo entorno en cualquier máquina, eliminando problemas de "funciona en mi máquina".
        * **Aislamiento**: Cada servicio (backend, DB) se ejecuta en su propio contenedor aislado, lo que mejora la seguridad y la gestión de dependencias.
        * **Facilidad de Despliegue y Desarrollo**: Simplifica la configuración inicial del proyecto para nuevos desarrolladores y facilita el despliegue en entornos de producción.
        * **Escalabilidad Horizontal (Potencial)**: Prepara el terreno para escalar fácilmente añadiendo más instancias del contenedor del backend si la carga aumenta.
    * **Aplicación en Mediart**: El `docker-compose.yml` de Mediart define cómo levantar tanto el contenedor del backend (con Node.js y todas sus dependencias) como el contenedor de la base de datos PostgreSQL, interconectándolos para que funcionen como una sola aplicación.

---

## 9. Integraciones Externas: Potenciando el Contenido

Estas APIs son pilares para la riqueza de contenido de Mediart:

* **Spotify**: Permite acceder a una vasta base de datos de música, artistas, álbumes y podcasts.
* **TMDB (The Movie Database)**: Proporciona información detallada sobre películas y series de televisión, incluyendo sinopsis, elencos, géneros y pósters.
* **IGDB (Internet Game Database)**: Ofrece una base de datos comprensiva de videojuegos, con información sobre títulos, plataformas, géneros y reseñas.
* **Google Books**: Facilita el acceso a información sobre libros, incluyendo autores, sinopsis y portadas.
    * **Aplicación en Mediart**: Los servicios del backend (`services/`) interactúan con estas APIs para buscar contenido, obtener detalles específicos de ítems multimedia y usarlos como base para las recomendaciones o para mostrar información enriquecida en la plataforma.

---

## 10. Inteligencia Artificial: Recomendaciones Avanzadas

* **Google Gemini AI y DeepSeek AI**: Son modelos avanzados de inteligencia artificial. Gemini es conocido por su capacidad multimodal (texto, imágenes, código, etc.) y DeepSeek por su rendimiento en tareas de lenguaje natural.
    * **Ventajas en Mediart**: Permiten ir más allá de los algoritmos de recomendación basados en reglas o filtrado colaborativo simple. Pueden entender matices en las preferencias del usuario, analizar patrones complejos de contenido y generar recomendaciones altamente personalizadas y sorprendentes.
    * **Aplicación en Mediart**: Integrados en la **capa de servicios (`services/`)** de recomendación, se utilizan para procesar las entradas del usuario (gustos, historial), los metadatos de los ítems multimedia y generar listas de contenido sugerido que se ajusten de forma inteligente a los intereses del usuario.

---