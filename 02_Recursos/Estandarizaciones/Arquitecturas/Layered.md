Optimizada para aplicaciones modernas de Node.js (Express) o PHP. Se aleja del MVC clásico para separar las responsabilidades técnicas de la lógica de negocio, lo que facilita enormemente el mantenimiento y las pruebas unitarias.

### Descripción de la Estructura de Capas

#### 1. `route/` (Capa de Entrada)

Es la primera línea de contacto con el mundo exterior. Su única función es definir los puntos de acceso (endpoints) de la API.
- **Responsabilidad:** Mapear una URL y un método HTTP (GET, POST, etc.) a un controlador específico.

#### 2. `middleware/` (Capa de Intercepción)

Son funciones que se ejecutan **antes** de que la petición llegue al controlador. Actúan como filtros de seguridad y validación.

- **Responsabilidad:** Verificar tokens de autenticación (JWT), validar si el usuario tiene permisos (Roles), o transformar datos de entrada.
- **Uso común:** Si un usuario no está logueado, el middleware corta la petición y devuelve un error 401 antes de siquiera tocar el controlador.

#### 3. `controller/` (Capa de Orquestación)

El controlador es el "traductor" entre el protocolo HTTP y tu lógica de negocio.
- **Responsabilidad:** Recibir los datos de la petición (`body`, `params`), llamar al **Service** correspondiente para procesar la información y, finalmente, enviar una respuesta al cliente (JSON, XML, etc.).    
- **Regla de Oro:** Debe ser un "Skinny Controller" (controlador delgado). No debe contener cálculos complejos ni acceso directo a la base de datos.

#### 4. `service/` (Capa de Lógica de Negocio)

Es el núcleo de tu aplicación. Aquí es donde reside la inteligencia del sistema.

- **Responsabilidad:** Ejecutar las reglas de negocio. Por ejemplo: "Si un usuario compra más de 5 artículos, aplica un 10% de descuento y envía un correo de confirmación".
- **Ventaja:** Al estar aislado, se puede reutilizar un servicio en diferentes controladores o incluso en tareas programadas (cron jobs) sin repetir código.
#### 5. `model/` (Capa de Persistencia)

Representa la estructura de tus datos y la comunicación con la base de datos.
- **Responsabilidad:** Definir los esquemas (tablas/colecciones) y realizar las operaciones de lectura/escritura (CRUD).
- **Herramientas:** Aquí es donde se configura Eloquent (PHP), Sequelize/Mongoose (JS) o cualquier ORM que se utilice.
#### 6. `config/` (Capa de Entorno)

Contiene los ajustes globales que permiten que la aplicación se adapte a diferentes entornos (Desarrollo, Producción).
- **Responsabilidad:** Configuración de la conexión a la base de datos, llaves secretas de APIs externas, puertos del servidor y variables de entorno (`.env`).

```
src
|- config
|- controller
|- middleware
|- model
|- route
|- service
```