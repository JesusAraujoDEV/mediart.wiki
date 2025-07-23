# Base de Datos y Migraciones en Mediart: El Corazón Persistente del Sistema

La base de datos es el pilar fundamental del backend de Mediart, donde reside toda la información estructurada que da vida a la plataforma. La gestión de esta información se realiza a través de **PostgreSQL** y se orquesta mediante **Sequelize**, con un enfoque meticuloso en las **migraciones** para asegurar la evolución controlada del esquema de datos.

-----

## 1\. PostgreSQL: La Elección para la Persistencia de Datos

Mediart utiliza **PostgreSQL** como su sistema de gestión de bases de datos relacionales (RDBMS). PostgreSQL es una opción de código abierto muy respetada, conocida por su:

  * **Robustez y Fiabilidad**: Es altamente estable y soporta cargas de trabajo complejas y volúmenes de datos significativos, lo que lo hace ideal para una aplicación en crecimiento como Mediart.
  * **Cumplimiento de Estándares**: Sigue rigurosamente los estándares SQL, lo que facilita la portabilidad y reduce la curva de aprendizaje para desarrolladores familiarizados con SQL.
  * **Extensibilidad**: Permite la adición de funciones personalizadas, tipos de datos y operadores, lo que proporciona una gran flexibilidad para necesidades futuras.
  * **Integridad de Datos**: Ofrece características avanzadas como transacciones ACID (Atomicidad, Consistencia, Aislamiento, Durabilidad), restricciones de integridad referencial, claves primarias y foráneas, que aseguran la validez y la coherencia de los datos.
  * **Comunidad y Soporte**: Cuenta con una gran comunidad activa y un amplio soporte, lo que facilita encontrar recursos y soluciones a posibles problemas.

### Cómo se integra PostgreSQL en Mediart:

En Mediart, PostgreSQL es el repositorio central para:

  * **Información de Usuarios**: Datos de perfiles, credenciales (hash de contraseñas), seguidores, etc.
  * **Metadatos de Playlists**: Nombres, descripciones, propiedades de colaboración.
  * **Relaciones de Ítems en Playlists**: La asociación entre los ítems multimedia y las playlists a las que pertenecen.
  * **Datos Relacionados con Recomendaciones**: Historiales de interacción de usuarios (si se persisten internamente), preferencias explícitas, y cualquier información generada por los algoritmos de IA que necesite ser almacenada.
  * **Logs y Auditoría**: Potencialmente, registros de actividad de usuarios y eventos importantes del sistema.

La conexión entre el backend de Node.js y la base de datos PostgreSQL se gestiona a través de **Sequelize**, utilizando las variables de entorno definidas en el archivo `.env` (como `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`).

-----

## 2\. Sequelize: El ORM para la Interacción con la Base de Datos

**Sequelize** es el **Object-Relational Mapper (ORM)** elegido para Mediart. Actúa como un puente entre la aplicación Node.js y la base de datos PostgreSQL.

### ¿Qué hace un ORM y por qué es crucial?

Un ORM permite a los desarrolladores interactuar con la base de datos utilizando **objetos y métodos JavaScript** en lugar de escribir consultas SQL directas. Por ejemplo, en lugar de escribir:

```sql
SELECT * FROM users WHERE id = 1;
```

Con Sequelize, se podría hacer algo como:

```javascript
const user = await User.findByPk(1);
```

Esto ofrece varias ventajas significativas:

  * **Abstracción y Simplificación**: Reduce la complejidad de las interacciones con la base de datos al abstraer el SQL subyacente. Los desarrolladores trabajan con modelos que representan tablas y con instancias que representan filas.
  * **Mayor Productividad**: Acelera el desarrollo al reducir la cantidad de código repetitivo de SQL.
  * **Menos Errores**: Al escribir menos SQL manual, se disminuye la probabilidad de errores de sintaxis o lógica en las consultas.
  * **Seguridad Mejorada**: Sequelize ayuda automáticamente a prevenir ataques comunes como la **inyección SQL** al parametrizar las consultas de forma segura.
  * **Mantenibilidad y Legibilidad**: El código es más legible y fácil de mantener, ya que las operaciones de base de datos se expresan en un lenguaje más cercano al dominio de la aplicación.
  * **Portabilidad Potencial**: Aunque Mediart está anclado a PostgreSQL, un ORM teóricamente facilita la migración a otro sistema de base de datos relacional compatible con Sequelize si fuera necesario en el futuro.

### Modelos de Sequelize (`db/models/`)

Dentro del directorio `server/db/models/`, cada archivo representa un **modelo de Sequelize**. Un modelo es una clase que representa una tabla en la base de datos. Define:

  * **Atributos**: Las columnas de la tabla (ej., `username`, `email`, `password` para un modelo `User`).
  * **Tipos de Datos**: El tipo de cada atributo (ej., `DataTypes.STRING`, `DataTypes.INTEGER`, `DataTypes.BOOLEAN`).
  * **Restricciones**: Validaciones a nivel de base de datos (ej., `NOT NULL`, `UNIQUE`).
  * **Relaciones**: Cómo se conecta este modelo con otros (ej., un `User` tiene muchas `Playlists`, una `Playlist` tiene muchos `Items`). Sequelize facilita la definición de relaciones `hasMany`, `belongsTo`, `belongsToMany`.
  * **Hooks y Métodos Personalizados**: Lógica que se ejecuta antes o después de ciertas operaciones (ej., hashear una contraseña antes de guardar un usuario).

-----

## 3\. Las Migraciones: Evolución Controlada del Esquema de la Base de Datos

Las **migraciones** son scripts versionados que permiten modificar el esquema (estructura) de la base de datos de manera programática y controlada. En Mediart, se gestionan también con Sequelize.

### ¿Por qué son INDISPENSABLES las Migraciones?

En el desarrollo de software, la base de datos no es estática; su esquema evoluciona a medida que se añaden nuevas características, se refactorizan modelos o se corrigen errores. Las migraciones son indispensables por varias razones:

  * **Control de Versiones del Esquema**: Permiten tratar los cambios en la estructura de la base de datos de la misma manera que se versiona el código fuente. Cada cambio (añadir una tabla, modificar una columna, etc.) es una migración separada y rastreable.
  * **Consistencia entre Entornos**: Aseguran que todos los entornos (desarrollo local, staging, producción) tengan exactamente el mismo esquema de base de datos en un momento dado. Esto elimina el famoso "funciona en mi máquina" en relación con la base de datos.
  * **Desarrollo Colaborativo**: Varios desarrolladores pueden trabajar en paralelo en diferentes características que requieren cambios en la base de datos. Las migraciones permiten fusionar estos cambios sin conflictos y aplicarlos de forma secuencial.
  * **Rollbacks Sencillos**: Si una actualización a la base de datos causa problemas, las migraciones permiten "revertir" (rollback) el esquema a un estado anterior conocido.
  * **Despliegues Automatizados**: Son un componente clave en los pipelines de CI/CD (Integración Continua/Despliegue Continuo), ya que permiten aplicar automáticamente los cambios de base de datos durante el proceso de despliegue.

### Estructura y Funcionamiento de las Migraciones (`db/migrations/`)

Dentro del directorio `server/db/migrations/`, cada archivo de migración es un script de JavaScript que contiene dos métodos principales:

  * **`up`**: Define los cambios que deben aplicarse a la base de datos (ej., `CREATE TABLE`, `ALTER TABLE`, `ADD COLUMN`).
  * **`down`**: Define cómo revertir esos cambios (ej., `DROP TABLE`, `DROP COLUMN`).

Sequelize mantiene un registro de las migraciones ejecutadas en una tabla especial dentro de la base de datos (comúnmente llamada `SequelizeMeta`). Esto le permite saber qué migraciones ya se han aplicado y cuáles no.

### Comandos de Migración Clave en Mediart:

El `package.json` de Mediart define scripts útiles para gestionar las migraciones:

  * **`npm run migrations:generate --name <nombre_de_la_migracion>`**: Genera un nuevo archivo de migración con una marca de tiempo y el nombre especificado. Este es el primer paso al necesitar un cambio de esquema.
  * **`npm run migrations:run`**: **Este es el comando más importante** para la configuración inicial y las actualizaciones. Ejecuta todas las migraciones pendientes que no se hayan aplicado todavía a la base de datos.
  * **`npm run migrations:revert`**: Revierte la última migración aplicada. Útil durante el desarrollo para deshacer el último cambio de esquema.
  * **`npm run migrations:delete`**: Elimina un archivo de migración (con precaución, solo para desarrollo y cuando la migración no se ha aplicado en entornos compartidos).

### Flujo de Trabajo Típico con Migraciones:

1.  Un desarrollador necesita añadir una nueva característica que requiere una nueva tabla (ej., `recommendation_logs`).
2.  Ejecuta `npm run migrations:generate --name create_recommendation_logs_table`.
3.  Edita el archivo de migración generado, escribiendo la lógica `up` para crear la tabla y la lógica `down` para eliminarla.
4.  Ejecuta `npm run migrations:run` para aplicar la nueva migración a su base de datos local.
5.  Una vez que la característica está lista, el código y la migración se envían al repositorio.
6.  Otros desarrolladores o el proceso de despliegue ejecutan `npm run migrations:run` para que sus bases de datos se actualicen al esquema más reciente.

### Manejo de Errores en Migraciones (Una Realidad del Desarrollo) ⚠️

Es una experiencia común, especialmente en proyectos en evolución con un historial de desarrollo prolongado como Mediart, encontrarse con **errores o advertencias al ejecutar `npm run migrations:run` para migraciones antiguas**. Esto puede ocurrir por varias razones:

  * **Cambios en Modelos Posteriores**: El esquema de la base de datos ha evolucionado. Una migración antigua podría intentar crear una columna que ya fue añadida (o renombrada/eliminada) por una migración posterior o por un cambio directo en la definición del modelo.
  * **Datos Existentes**: Si una migración intenta alterar una columna para hacerla `NOT NULL` en una tabla que ya tiene datos, y algunos de esos datos son `NULL`, la migración fallará.
  * **Refactorización del Código**: Si el código que generó una migración antigua ha cambiado significativamente, el ORM podría tener dificultades para interpretarla correctamente con la versión actual de Sequelize o Node.js.

**¡La Clave para la Instalación Inicial es la Primera Migración Exitosa\!**

Cuando configuras Mediart por primera vez, si ves errores en algunas migraciones, **no entres en pánico**. La prioridad es que la **primera migración relevante que crea la estructura básica de la base de datos se ejecute correctamente**. Si esta migración principal (que a menudo crea las tablas `users`, `playlists`, etc.) se completa, y ves que las tablas se han creado en tu base de datos PostgreSQL, la configuración inicial está en buen camino. Las migraciones posteriores que fallan a menudo lo hacen porque su objetivo ya fue logrado por una migración más reciente, o sus cambios no son estrictamente necesarios para el estado actual de la aplicación.

**En resumen:** mientras que las primeras migraciones clave para establecer la base de datos se ejecuten sin problemas (confirmable revisando tus tablas en PostgreSQL), los errores en migraciones posteriores durante la instalación inicial suelen ser inofensivos y esperados dada la naturaleza de la evolución de un proyecto. Sequelize mantendrá un registro de lo que se aplicó, y la aplicación funcionará con el esquema final resultante.

-----