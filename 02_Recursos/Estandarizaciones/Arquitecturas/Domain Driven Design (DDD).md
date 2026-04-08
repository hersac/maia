# Concepto
La arquitectura **Domain-Driven Design (DDD)** no es un patrón técnico, sino un enfoque centrado en el **dominio** (la lógica del negocio). Su objetivo es separar las reglas de negocio de los detalles de implementación (como la base de datos o el framework), permitiendo que el sistema sea escalable y fácil de mantener.

En la estructura que se presenta, el dominio es el corazón, la aplicación actúa como orquestador y la infraestructura maneja las herramientas externas.

#### `1. core/`

Contiene la configuración global y técnica que permite que la aplicación funcione, pero que no pertenece a la lógica de negocio específica.

- **DBConnection:** Configuración técnica de la base de datos (pools, drivers, credenciales).
- **SecurityConfig:** Reglas de seguridad, autenticación (JWT, OAuth) y filtros de acceso.
- **SwaggerOptions:** Configuración de la documentación técnica de la API.

#### `2. modules/users/` (Bounded Context)

Representa un módulo específico del negocio. Se divide en tres capas fundamentales:

- **application/ (Capa de Aplicación):** Orquestador que dirige el flujo de datos. No contiene lógica de negocio, solo coordina.    
    - **dto:** Objetos de transferencia de datos para comunicar la API con el exterior sin exponer la entidad.
    - **mapper:** Conversores entre DTOs y Entidades de dominio.
    - **service/impl:** Implementación de los casos de uso (ej. `RegistrarUsuario`). La interfaz suele estar en `service` y la lógica de flujo en `impl`.

- **domain/ (Capa de Dominio):** El núcleo del sistema. Es independiente de cualquier tecnología.
    - **entity:** Objetos que tienen identidad propia y mantienen el estado del negocio.
    - **model:** Definiciones de datos, interfaces o Value Objects necesarios para el dominio.
    - **repository:** **Interfaces** que definen qué acciones se pueden hacer (ej. `save`), pero no cómo se hacen.

- **infrastructure/ (Capa de Infraestructura):** Implementaciones concretas de herramientas externas.
    - **controller:** Puntos de entrada (REST/GraphQL) que reciben las peticiones.
    - **error:** Manejo específico de excepciones técnicas o de infraestructura del módulo.
#### `3. shared/`

Contiene código reutilizable por múltiples módulos para evitar la duplicidad.

- **AuditEntity:** Clase base o interfaz para campos comunes (ej. `fecha_creacion`, `usuario_modifico`).
- **GlobalException:** Manejador centralizado de errores para toda la aplicación.
- **utils:** Funciones puras y herramientas transversales (formateo de fechas, validaciones genéricas).
# Estructura de carpetas general

```
src
|- core/
	|- DBConection
	|- SecurityConfig
	|- SwaggerOptions
|- modules/
	|- users/
		|- application/
			|- dto/
			|- mapper/
			|- service/
				|-impl/
		|- domain/
			|- entity/
			|- model/
			|- repository/
		|- infrastructure/
			|- controller
			|- error
|- shared/
	|- AuditEntity
	|- GlobalException
	|- utils
```

