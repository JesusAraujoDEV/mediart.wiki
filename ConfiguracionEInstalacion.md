
# Configuración e Instalación del Backend de Mediart

Esta guía te proporcionará los pasos necesarios para configurar y ejecutar el backend de Mediart en tu entorno local. Recomendamos encarecidamente el uso de **Docker y Docker Compose** para asegurar un entorno de desarrollo consistente y simplificar la gestión de dependencias y la base de datos.

-----

## 1\. Requisitos Previos

Antes de empezar, asegúrate de tener instaladas las siguientes herramientas en tu sistema:

  * **Node.js 20+**: Es el entorno de ejecución de JavaScript sobre el que está construido el backend. Puedes descargarlo desde la [[web oficial de Node.js](https://nodejs.org/)](https://nodejs.org/).
  * **npm (Node Package Manager)**: Viene incluido con la instalación de Node.js. Se utiliza para gestionar las dependencias del proyecto.
  * **Git**: Un sistema de control de versiones esencial para clonar el repositorio de Mediart. Descárgalo desde la [[web oficial de Git](https://git-scm.com/downloads)](https://git-scm.com/downloads).
  * **Docker y Docker Compose (Recomendado)**: Estas herramientas permiten crear y gestionar contenedores, lo que simplifica enormemente la configuración del entorno, incluyendo la base de datos PostgreSQL. Puedes obtener Docker Desktop (que incluye Docker Compose) desde la [[web oficial de Docker](https://www.docker.com/products/docker-desktop/)](https://www.docker.com/products/docker-desktop/).
      * **Alternativa a Docker**: Si no deseas usar Docker, necesitarás instalar **PostgreSQL** de forma nativa en tu sistema (asegúrate de que la versión sea compatible) y configurarlo manualmente para que el backend pueda conectarse a una base de datos `mediart_db` con las credenciales especificadas en tu `.env`.

-----

## 2\. Clonar el Repositorio

El primer paso es obtener una copia local del código fuente del backend de Mediart.

Utiliza el siguiente comando para clonar el repositorio vía **SSH**:

```bash
git clone git@github.com:JesusAraujoDEV/mediart.git
```

### ¿Por qué SSH es mejor que HTTPS para clonar?

Para los desarrolladores, el uso de **SSH (Secure Shell)** para clonar y operar con repositorios Git ofrece varias ventajas significativas sobre HTTPS:

  * **Conveniencia (Autenticación sin Contraseña)**: Una vez que has configurado tu par de claves SSH (pública/privada) en tu máquina local y has añadido la clave pública a tu cuenta de GitHub, ya no necesitarás introducir tus credenciales (nombre de usuario y contraseña o token de acceso personal) para cada operación (`git pull`, `git push`, `git clone`). SSH utiliza un método de autenticación basado en criptografía que es mucho más rápido y menos propenso a errores.
  * **Seguridad Mejorada**: La autenticación SSH se basa en un intercambio de claves altamente seguro. Tu clave privada nunca abandona tu sistema, y el servidor GitHub solo necesita la clave pública correspondiente para verificar tu identidad. Esto es intrínsecamente más seguro que transmitir tus credenciales repetidamente por la red, incluso si es a través de HTTPS.
  * **Automatización y Scripts**: Para la automatización de flujos de trabajo (CI/CD) o la ejecución de scripts en servidores remotos, las claves SSH son el método preferido. Permiten que los procesos se autentiquen y operen con el repositorio sin requerir intervención manual, lo cual es esencial para pipelines automatizados.
  * **Eficiencia en Redes Restringidas**: Aunque menos pronunciado con las mejoras en HTTPS y los tokens de acceso personal, en algunas configuraciones de red o con proxys, SSH puede ofrecer un rendimiento más consistente y menos problemas de conectividad que HTTPS.

Si aún no tienes una clave SSH configurada, GitHub tiene excelentes guías para este proceso:

  * [[Cómo generar una nueva clave SSH y añadirla al agente ssh](https://docs.github.com/es/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)](https://docs.github.com/es/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
  * [[Cómo añadir tu clave SSH a GitHub](https://docs.github.com/es/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)](https://docs.github.com/es/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

-----

## 3\. Configuración de Variables de Entorno

El backend de Mediart utiliza **variables de entorno** para gestionar configuraciones sensibles y parámetros específicos del entorno.

1.  **Navega a la carpeta del proyecto**:

    ```bash
    cd mediart/server
    ```

2.  **Crea el archivo `.env`**:
    Copia el archivo de ejemplo proporcionado y nómbralo `.env`. Este comando creará una copia del archivo de plantilla.

    ```bash
    cp .env-example .env
    ```

3.  **Edita el archivo `.env`**:
    Abre el archivo `.env` recién creado con tu editor de texto favorito (ej., VS Code, Sublime Text, Nano). Deberás **completar cada variable** con tus propias claves, credenciales y configuraciones.

    ```dotenv
    # Puerto en el que el servidor Express escuchará las solicitudes.
    PORT=3000

    # ====================================
    # Configuración de la Base de Datos PostgreSQL
    # ====================================
    DB_HOST=localhost            # Host de tu instancia de PostgreSQL (si usas Docker, será el nombre del servicio 'db' del docker-compose)
    DB_PORT=5432                 # Puerto por defecto de PostgreSQL
    DB_USER=your_db_user         # Nombre de usuario para la conexión a la base de datos
    DB_PASSWORD=your_db_password # Contraseña para el usuario de la base de datos
    DB_NAME=mediart_db           # Nombre de la base de datos de Mediart
    DB_DIALECT=postgres          # Dialecto de la base de datos (siempre 'postgres' para este proyecto)
    DB_URL=postgresql://your_db_user:your_db_password@localhost:5432/mediart_db # URL de conexión completa (útil para algunas herramientas o despliegues)

    # ====================================
    # Configuración de Seguridad
    # ====================================
    JWT_SECRET=super_secret_jwt_key_very_long_and_random # Clave secreta fuerte y única para firmar y verificar JSON Web Tokens.
                                                          # ¡Genera una cadena larga y aleatoria!

    # URLs permitidas para solicitudes CORS (Cross-Origin Resource Sharing).
    # Asegúrate de incluir la URL de tu frontend y, si es necesario, la del propio backend para pruebas o desarrollo.
    CORS_WHITELIST=http://localhost:5173,http://localhost:3000

    # ====================================
    # Credenciales de APIs Externas (Servicios de Contenido)
    # Debes registrarte en cada plataforma para obtener tus propias claves/secretos.
    # ====================================
    SPOTIFY_CLIENT_ID=your_spotify_client_id       # ID de cliente de tu aplicación Spotify Developer
    SPOTIFY_CLIENT_SECRET=your_spotify_client_secret # Secreto de cliente de tu aplicación Spotify Developer

    TMDB_API_KEY=your_tmdb_api_key                 # Clave API de The Movie Database

    IGDB_CLIENT_ID=your_igdb_client_id             # ID de cliente de tu aplicación IGDB (a través de Twitch Developers)
    IGDB_CLIENT_SECRET=your_igdb_client_secret     # Secreto de cliente de tu aplicación IGDB

    GOOGLE_BOOKS_API_KEY=your_google_books_api_key # Clave API de Google Books (desde Google Cloud Console)

    # ====================================
    # Credenciales de Inteligencia Artificial
    # Debes obtenerlas de los proveedores de servicios de IA.
    # ====================================
    GEMINI_API_KEY=your_gemini_api_key             # Clave API para Google Gemini AI (desde Google AI Studio)
    DEEPSEEK_API_KEY=your_deepseek_api_key         # Clave API para DeepSeek AI

    # ====================================
    # Configuración de Servicios de Archivos y Correo
    # ====================================
    IMGBB_API_KEY=your_imgbb_api_key               # Clave API para ImgBB (servicio de alojamiento de imágenes)

    EMAIL_USER=your_email@example.com              # Tu dirección de correo para el envío de emails (ej., para recuperación de contraseña)
    EMAIL_PASS=your_email_password_or_app_password # Contraseña de tu correo electrónico, o una "contraseña de aplicación" generada si tu proveedor lo requiere (MUY RECOMENDADO para Gmail/Outlook).
    EMAIL_SERVICE=gmail                            # El servicio de correo electrónico que estás utilizando (ej., 'gmail', 'outlook', 'hotmail').
    ```

    **¡Importante\!** Reemplaza todos los valores `your_...` con tus propias credenciales y claves. No compartas este archivo `.env` ni lo subas a un repositorio de código. Cada desarrollador deberá tener su propia copia local configurada.

-----

## 4\. Instalación y Ejecución del Backend

Aquí tienes dos opciones principales para poner en marcha el backend: usando Docker (la opción **altamente recomendada**) o de forma local.

### Opción A: Usando Docker (Recomendado para un Entorno Consistente) 🐳

Esta es la forma más sencilla y consistente de ejecutar el backend, ya que Docker se encargará de configurar tanto la base de datos PostgreSQL como todas las dependencias de Node.js en un entorno aislado y preconfigurado.

1.  **Asegúrate de estar en el directorio `server/`**:

    ```bash
    cd mediart/server
    ```

2.  **Construye y levanta los contenedores**:
    Este comando construirá las imágenes Docker para el backend y la base de datos (si es la primera vez) y luego iniciará ambos servicios. El proceso de construcción incluye la instalación de las dependencias de Node.js dentro del contenedor del backend.

    ```bash
    docker-compose up --build
    ```

      * `--build`: Fuerza la reconstrucción de las imágenes. Esto es útil si has hecho cambios en el `Dockerfile` o en las dependencias de `package.json` y necesitas que esos cambios se reflejen en el contenedor.
      * La primera vez que ejecutes esto, puede tardar varios minutos, ya que Docker necesita descargar las imágenes base, instalar las dependencias de npm y construir los contenedores.

3.  **Ejecuta las migraciones de la base de datos (¡Crucial\!)**:
    Una vez que los contenedores estén levantados y el servicio `backend` esté corriendo, necesitas aplicar las migraciones para crear la estructura de la base de datos.
    Abre una **nueva terminal** (o una terminal separada, sin detener `docker-compose up` en la primera) y asegúrate de estar en el directorio `server/`. Luego, ejecuta el comando de migración **dentro del contenedor `backend`**:

    ```bash
    docker-compose exec backend npm run migrations:run
    ```

      * `docker-compose exec backend`: Ejecuta un comando dentro del contenedor llamado `backend` (el nombre de tu servicio Node.js en `docker-compose.yml`).
      * `npm run migrations:run`: El script definido en `package.json` que ejecuta las migraciones de Sequelize.

    #### **Nota Importante sobre Migraciones y Errores Históricos:** ⚠️

    Es posible que al ejecutar `npm run migrations:run`, especialmente en un proyecto con un historial de desarrollo extenso como Mediart, observes **errores o advertencias** para algunas migraciones antiguas. Esto ocurre porque el esquema de la base de datos y los modelos de Sequelize han evolucionado con el tiempo, y algunas migraciones iniciales podrían intentar crear tablas o columnas que ya existen, o realizar operaciones que ya no son válidas con el estado actual de los modelos.

    **¡No te preocupes si ves estos errores en migraciones antiguas\!** La clave es que la **primera migración exitosa** se ejecute correctamente y que la base de datos cree sus tablas principales. Las migraciones subsiguientes que fallan a menudo lo hacen porque su objetivo ya fue logrado por una migración posterior o por cambios directos en los modelos.

    **Lo importante es que la base de datos `mediart_db` esté creada y accesible, y que la migración más reciente relevante para los modelos actuales haya sido aplicada con éxito.** Sequelize guarda un registro de las migraciones ejecutadas en una tabla interna, por lo que no intentará ejecutarlas de nuevo si ya lo hizo.

4.  **Verifica que los servicios estén corriendo**:
    Una vez que el comando `docker-compose up` haya finalizado y las migraciones se hayan intentado ejecutar, verás los logs de ambos contenedores. El backend de Node.js debería estar escuchando en el puerto configurado (ej., `3000`), y PostgreSQL debería estar listo para conexiones.
    Puedes verificar el estado de tus contenedores en cualquier momento desde otra terminal con:

    ```bash
    docker-compose ps
    ```

    Para detener los contenedores y liberar los recursos, presiona `Ctrl+C` en la terminal donde se ejecuta `docker-compose up`, o desde otra terminal usa:

    ```bash
    docker-compose down
    ```

### Opción B: Instalación Local (Sin Docker) 💻

Si prefieres no usar Docker y ejecutar el backend directamente en tu máquina, ten en cuenta que necesitarás gestionar manualmente la instalación y ejecución de PostgreSQL.

1.  **Asegúrate de estar en el directorio `server/`**:

    ```bash
    cd mediart/server
    ```

2.  **Instala las dependencias de Node.js**:
    Este comando descargará e instalará todos los paquetes listados en el `package.json` de tu proyecto.

    ```bash
    npm install
    ```

3.  **Configura PostgreSQL Localmente**:

      * **Instala PostgreSQL**: Si no lo tienes, descarga e instala PostgreSQL en tu sistema operativo (puedes usar el instalador de EnterpriseDB o un gestor de paquetes como `brew` en macOS o `apt` en Linux).
      * **Crea la Base de Datos**: Accede a tu cliente de PostgreSQL (ej., `psql` en la terminal o pgAdmin) y crea una nueva base de datos con el nombre `mediart_db` (o el nombre que hayas configurado en tu `.env`) y asigna el usuario y contraseña que también configuraste en `.env`.
      * **Asegúrate de que PostgreSQL esté corriendo**: Confirma que el servicio de PostgreSQL esté activo y escuchando en el puerto (`5432` por defecto) que configuraste en `DB_PORT` en tu `.env`.

4.  **Ejecuta las migraciones de la base de datos (¡Crucial\!)**:
    Este paso es fundamental para crear las tablas y la estructura de datos necesaria en tu base de datos PostgreSQL local.

    ```bash
    npm run migrations:run
    ```

    #### **Nota Importante sobre Migraciones y Errores Históricos:** ⚠️

    Al igual que con Docker, es posible que encuentres **errores o advertencias** para algunas migraciones antiguas. Esto se debe a la evolución del esquema de la base de datos durante el desarrollo.

    **Lo crucial es que la base de datos `mediart_db` esté creada y accesible, y que la primera migración o las más relevantes para los modelos actuales se ejecuten con éxito.** Los fallos en migraciones más antiguas a menudo se pueden ignorar si las tablas o columnas en cuestión ya existen o han sido modificadas por migraciones posteriores. Sequelize rastrea las migraciones ya aplicadas, así que no intentará ejecutar las mismas dos veces.

5.  **Inicia el servidor backend**:

    ```bash
    npm run dev
    ```

    Esto iniciará el servidor de Express. Verás mensajes en tu consola indicando que el servidor ha arrancado exitosamente y está escuchando en el puerto configurado (ej., `http://localhost:3000`).

-----

## 5\. Acceso a la Documentación de la API (Swagger)

Una vez que el backend esté corriendo (ya sea con Docker o localmente), puedes acceder a la documentación interactiva de la API:

  * Abre tu navegador web y navega a: `http://localhost:3000/api-docs` (o el puerto que hayas configurado en tu `.env`).
  * Aquí podrás explorar todos los endpoints disponibles, ver los parámetros esperados, los modelos de datos de las respuestas y probar las solicitudes directamente desde la interfaz de usuario de Swagger. Esta herramienta es invaluable para entender y consumir la API.

-----

¡Felicidades\! 🎉 Ahora tienes el backend de Mediart en funcionamiento, listo para ser conectado con el frontend o para que explores su API con swagger.