# Contribución a Mediart: Construyendo Juntos el Futuro del Entretenimiento

Mediart es un proyecto impulsado por la comunidad, y su éxito y evolución dependen directamente de las contribuciones de desarrolladores, diseñadores, testers y entusiastas. ¡Tu participación es invaluable\! Si estás interesado en unirte a este emocionante viaje, esta guía detalla cómo puedes contribuir y qué esperar del proceso.

-----

## 1\. Filosofía de Contribución: Abierto, Colaborativo y Respetuoso

Nuestra filosofía de contribución se basa en los siguientes principios:

  * **Apertura**: Todas las ideas, sugerencias, informes de errores y propuestas de código son bienvenidas. Valoramos la diversidad de pensamiento y enfoques.
  * **Colaboración**: Fomentamos un entorno donde los colaboradores pueden aprender unos de otros, discutir soluciones y trabajar juntos para mejorar el proyecto.
  * **Respeto**: Mantenemos un ambiente inclusivo y respetuoso. Todas las interacciones deben ser profesionales y constructivas. Nos adherimos a un **Código de Conducta** (que se establecerá en el repositorio) para asegurar que la comunidad sea segura y acogedora para todos.
  * **Calidad**: Nos esforzamos por mantener un alto estándar de calidad en el código, la documentación y la experiencia del usuario.

-----

## 2\. Formas de Contribuir: Más Allá del Código

Hay muchas maneras de contribuir a Mediart, no solo escribiendo código:

### a) **Informes de Errores (Bug Reports)** 🐛

Encontrar y reportar errores es una contribución crítica. Un buen informe de error ahorra tiempo a los desarrolladores y ayuda a mejorar la estabilidad del sistema.

  * **Cómo Hacerlo**: Si encuentras un error, por favor, abre un **"Issue"** en el repositorio de GitHub de Mediart ([[https://github.com/JesusAraujoDEV/mediart/issues](https://www.google.com/search?q=https://github.com/JesusAraujoDEV/mediart/issues&authuser=2)](https://www.google.com/search?q=https://github.com/JesusAraujoDEV/mediart/issues)).
  * **Qué Incluir**:
      * **Pasos para Reproducir**: Describe clara y concisamente los pasos exactos para que otros puedan replicar el error.
      * **Comportamiento Esperado**: Qué esperabas que sucediera.
      * **Comportamiento Actual**: Qué sucedió realmente.
      * **Capturas de Pantalla/Videos**: Si aplica, adjunta imágenes o grabaciones.
      * **Versión**: La versión del backend/frontend de Mediart y tu entorno (sistema operativo, navegador, versión de Node.js/Docker).
      * **Mensajes de Error**: Copia y pega cualquier mensaje de error de la consola o de la respuesta de la API.

### b) **Sugerencias de Características (Feature Suggestions)** ✨

¿Tienes una idea para mejorar Mediart o añadir una nueva funcionalidad? ¡Nos encantaría escucharla\!

  * **Cómo Hacerlo**: Abre un "Issue" en GitHub.
  * **Qué Incluir**:
      * **Descripción Clara**: Explica la característica en detalle.
      * **Caso de Uso**: ¿Quién se beneficiaría de esta característica y cómo? ¿Qué problema resuelve?
      * **Soluciones Potenciales**: Si tienes alguna idea técnica sobre cómo podría implementarse, siéntete libre de compartirla.

### c) **Mejoras de Documentación** 📚

Una buena documentación es tan importante como un buen código. Ayuda a otros desarrolladores a entender el proyecto y a usar la API.

  * **Cómo Hacerlo**: Puedes enviar un Pull Request directamente para corregir errores tipográficos, aclarar secciones, añadir ejemplos o mejorar la estructura. Si es un cambio grande, discútelo en un "Issue" primero.
  * **Áreas de Documentación**: La wiki, los comentarios en el código, los ejemplos de uso de la API (en Swagger), y cualquier guía de instalación.

### d) **Contribuciones de Código** 💻

Si eres desarrollador, puedes contribuir directamente al código fuente de Mediart.

  * **Backend (Node.js/Express/Sequelize)**: Mejoras en los endpoints, optimización de consultas a la base de datos, adición de nuevas integraciones con APIs externas, refactorización, mejora de pruebas unitarias/integración.
  * **Frontend (React/Vite)**: Desarrollo de nuevas interfaces de usuario, mejoras de UX/UI, optimización de rendimiento, corrección de errores visuales.
  * **IA/Algoritmos de Recomendación**: Refinamiento de los prompts de IA, mejora de la lógica de los servicios de recomendación, experimentación con nuevos modelos o técnicas.

### e) **Pruebas y Control de Calidad** 🧪

Ayuda a asegurar que las nuevas características funcionan como se espera y que no se introducen regresiones.

  * **Cómo Hacerlo**: Puedes clonar el repositorio, configurar el entorno y probar las últimas características o los Pull Requests abiertos. Proporciona feedback detallado en los "Issues" o en los propios "Pull Requests".

-----

## 3\. Proceso de Contribución de Código: Tu Primer Pull Request

Para aquellos que deseen contribuir con código, sigue estos pasos para asegurar un flujo de trabajo fluido:

1.  **Fork el Repositorio**:

      * Visita el repositorio principal de Mediart en GitHub: `https://github.com/JesusAraujoDEV/mediart.git`
      * Haz clic en el botón "Fork" en la esquina superior derecha. Esto creará una copia del repositorio en tu cuenta de GitHub.

2.  **Clona tu Fork Localmente**:

      * Abre tu terminal y clona tu copia del repositorio. Recuerda usar tu propio username de GitHub en la URL.
        ```bash
        git clone git@github.com:TuUsername/mediart.git
        cd mediart
        ```

3.  **Configura el Origen Remoto (upstream)**:

      * Añade el repositorio original de Mediart como un "upstream" remoto. Esto te permitirá sincronizar tu fork con los últimos cambios del proyecto principal.
        ```bash
        git remote add upstream git@github.com:JesusAraujoDEV/mediart.git
        ```
      * Verifica tus remotos:
        ```bash
        git remote -v
        ```
        Deberías ver `origin` (tu fork) y `upstream` (el repo principal).

4.  **Crea una Nueva Rama (Branch)**:

      * Antes de hacer cualquier cambio, asegúrate de estar en la rama `main` y sincronízala con `upstream`.
        ```bash
        git checkout main
        git pull upstream main
        ```
      * Crea una nueva rama para tu característica o corrección de error. Usa nombres descriptivos (ej., `feature/nombre-de-la-feature`, `bugfix/descripcion-del-bug`).
        ```bash
        git checkout -b feature/mi-nueva-caracteristica
        ```

5.  **Desarrolla tus Cambios**:

      * Realiza tus modificaciones en el código.
      * **Asegúrate de seguir las directrices de estilo de código** (se usarán linters, así que tenlo en cuenta).
      * **Escribe Pruebas**: Si es posible, añade o actualiza pruebas unitarias/de integración que validen tus cambios y prevengan futuras regresiones.
      * **Actualiza la Documentación**: Si tu cambio afecta la API o añade nuevas funcionalidades, actualiza la documentación relevante (incluyendo los JSDoc para Swagger si estás en el backend).

6.  **Prueba tus Cambios**:

      * Antes de enviar tus cambios, asegúrate de que el proyecto sigue funcionando correctamente.
      * En el directorio `server/`:
        ```bash
        # Si usas Docker (recomendado)
        docker-compose up --build
        docker-compose exec backend npm run migrations:run # Si hiciste cambios en la DB
        # O si lo ejecutas localmente
        npm install
        npm run migrations:run # Si hiciste cambios en la DB
        npm run dev
        ```
      * Realiza pruebas manuales para verificar tu característica/corrección.

7.  **Haz un Commit de tus Cambios**:

      * Añade los archivos modificados al "staging area":
        ```bash
        git add .
        ```
      * Haz un commit con un mensaje claro y conciso que describa tus cambios. Los mensajes de commit deben ser informativos y seguir un formato estándar (ej., "feat: Añadir endpoint para X", "fix: Corregir error en Y").
        ```bash
        git commit -m "feat: Añadir funcionalidad de recomendación por tipo de contenido"
        ```

8.  **Sube tus Cambios a tu Fork**:

    ```bash
    git push origin feature/mi-nueva-caracteristica
    ```

9.  **Crea un Pull Request (PR)**:

      * Ve a tu repositorio en GitHub. Verás un banner que sugiere crear un Pull Request desde tu rama recién subida.
      * Abre el Pull Request.
      * **Proporciona una Descripción Clara**: En el PR, describe tus cambios en detalle. Referencia cualquier "Issue" relacionado (ej., "Closes \#123" o "Fixes \#456").
      * **Estado de la Implementación**: Indica si la característica está completa, si tiene dependencias, o si es un trabajo en progreso.
      * **Capturas de Pantalla/Videos**: Si tus cambios son visuales, adjunta capturas de pantalla o un GIF.

10. **Revisión y Colaboración**:

      * El equipo de Mediart revisará tu Pull Request. Es posible que te pidan hacer cambios o aclaraciones. Responde a los comentarios de manera constructiva.
      * Una vez que el PR sea aprobado y cumpla con los estándares de calidad, se fusionará con la rama `main` del repositorio principal de Mediart.

-----

## 4\. Estándares y Convenciones

Para mantener la coherencia y la calidad del código, por favor, adhiérete a los siguientes estándares:

  * **Estilo de Código**: Utilizamos **ESLint** y **Prettier** para formatear y lintar el código. Asegúrate de que tu código pase los checks de linting antes de enviar un PR. Puedes correr los linters localmente.
  * **Convenciones de Nomenclatura**: Sigue las convenciones de nomenclatura existentes para variables, funciones, clases y archivos.
  * **Comentarios y JSDoc**: Comenta tu código cuando sea necesario para explicar la lógica compleja. Para los endpoints de la API, usa comentarios **JSDoc** para que Swagger pueda generar la documentación automáticamente.
  * **Atomicidad de Commits**: Intenta que cada commit resuelva un problema o añada una característica específica. Evita commits "gigantes" que hagan muchas cosas a la vez.

-----

¡Gracias por considerar contribuir a Mediart\! Tu esfuerzo ayuda a construir una plataforma mejor para toda la comunidad. ¡Esperamos con ansias tus contribuciones\!