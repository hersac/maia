### Definición de las Capas y Carpetas

#### 1. Capa de Dominio (Domain)

Es el "corazón". No tiene dependencias externas (no sabe que existe una base de datos o una API).
- **entity:** Clases que representan conceptos clave (ej. `Usuario`). Aquí va la lógica que valida el estado del objeto.
- **model:** Objetos de valor (ej. `Email`, `Password`) que no tienen identidad pero sí reglas de validación.
- **repository:** **Interfaces** (contratos). El dominio dice: _"Necesito que alguien guarde un usuario"_, pero no le importa si es en MySQL o un archivo de texto.
#### 2. Capa de Aplicación (Application)

Actúa como frontera entre el mundo exterior y el dominio.
- **use-case / service:** Aquí se implementa la lógica de la aplicación (ej. `CrearUsuarioService`). Orquesta la entidad y usa el repositorio.
- **dto:** Define exactamente qué datos recibe y devuelve la aplicación para no exponer las entidades internas al exterior.
- **mapper:** Se encarga de convertir un DTO en Entidad (al entrar) y una Entidad en DTO (al salir).
#### 3. Capa de Infraestructura (Infrastructure)

Contiene todo lo que puede cambiar (el "detalle").
- **controller:** Adaptador que traduce una petición HTTP a una llamada a la capa de aplicación.
- **adapter/persistence:** Aquí es donde vive el código de **Laravel (Eloquent)** o **Node (TypeORM)** que implementa las interfaces definidas en el dominio.
- **error:** Traduce las excepciones del dominio o de infraestructura a respuestas comprensibles para el cliente (ej. transformar una `UserNotFoundException` en un `404 Not Found`).

```
src/
src/
|- domain/              (El Núcleo: Reglas de negocio puras)
|   |- entity/          (Objetos con identidad y lógica de negocio)
|   |- model/           (Value Objects y tipos de datos del dominio)
|   |- repository/      (PUERTOS DE SALIDA: Interfaces que el dominio necesita)
|   |- exception/       (Excepciones específicas del negocio)
|
|- application/         (Casos de Uso: Orquestación del sistema)
|   |- use-case/        (PUERTOS DE ENTRADA: Lógica de acciones específicas)
|   |- dto/             (Data Transfer Objects: Entrada/Salida de la aplicación)
|   |- mapper/          (Transformación entre DTOs y Entidades)
|   |- service/         (Implementación de los casos de uso)
|
|- infrastructure/      (Adaptadores: Detalle técnico y herramientas)
|   |- adapter/         (Implementaciones de los puertos)
|   |   |- persistence/ (Implementación de los Repositories - BD)
|   |   |- external/    (Clientes de APIs, Mailers, etc.)
|   |- controller/      (Adaptadores de entrada: REST, CLI, GraphQL)
|   |- middleware/      (Seguridad, Logs, etc.)
|   |- config/          (Inyección de dependencias y variables)
|   |- error/           (Manejador global de errores técnicos)
```


El éxito de esta arquitectura depende de una sola regla: **Las dependencias siempre van hacia adentro.**

- `Infrastructure` conoce a `Application` y `Domain`.
- `Application` conoce solo a `Domain`.
- `Domain` **no conoce a nadie**.

**Un consejo práctico:** En una arquitectura hexagonal pura, evita usar los modelos de Eloquent dentro de la carpeta `domain/entity`. La entidad de dominio debe ser una clase de PHP pura. El modelo de Eloquent debería vivir en `infrastructure/adapter/persistence` y ser mapeado a la entidad de dominio cuando sea necesario.