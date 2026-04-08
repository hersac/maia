
# Arquitectura por Módulos (Modular Architecture)
Clara separación entre la lógica de negocio/datos y la interfaz de usuario. Es muy común en proyectos de **Angular** (por el uso de Guards e Interceptors) o en proyectos de **React/Vue** que buscan escalabilidad empresarial.

### 1. `core/` (El Motor)

Contiene elementos que se configuran una sola vez y afectan a toda la aplicación de manera global.

- **guard/:** Lógica de protección de rutas (ej. verificar si el usuario está autenticado antes de entrar a `/dashboard`).
- **interceptor/:** Clases que interceptan las peticiones HTTP para añadirles tokens JWT, manejar errores globales (401, 500) o mostrar un cargador (spinner).

### 2. `modules/users/` (Contexto Delimitado)

Es un módulo autónomo. Todo lo relacionado con "Usuarios" vive aquí.

- **data-access/:** Es la capa que gestiona el estado y la comunicación con la API.
    - **interfaces/:** Definición de los modelos de datos (ej. `User.interface.ts`).
    - **services/:** Clases o funciones que hacen las llamadas HTTP (Fetch/Axios).
    - **adapters/:** (Clave en Hexagonal) Funciones que transforman la respuesta "sucia" de la API en un objeto limpio para tus componentes.
- **helpers/:** Funciones de lógica pura que solo sirven para el módulo de usuarios (ej. `formatUserName.ts`).
- **ui/:** Componentes **"tontos"** o de presentación. No conocen la API, solo reciben datos por _props_ y emiten eventos. Se dividen por tipo (tablas, formularios, modales).
- **users-page / users-api-page:** Son los componentes **"listos"** o contenedores. Ellos conectan la lógica de `data-access` con los componentes de `ui`.
    
### 3. `shared/` (Librería Interna)

Recursos que pueden ser usados por cualquier módulo (Users, Products, Sales, etc.).

- **directives / pipes:** Herramientas para manipular el DOM o transformar texto en el template (ej. `CurrencyPipe`).
- **store/:** Estado global compartido (ej. información del usuario logueado o el tema oscuro/claro).
- **ui/:** Componentes genéricos reutilizables (Botones, Inputs, Spinners) que no pertenecen a un negocio específico.
- **utils/:** Funciones de ayuda globales (validadores, manejadores de fechas).

```
src/
|-core/
	|- guard/
	|- interceptor/
|-modules/
	|- users/
		|- data-access/
			|- adapters/
			|- interfaces/
			|- services/
		|- helpers/
		|- ui/
			|- cards/
			|- dialogs/
			|- forms/
			|- partials/
			|- tables/
		|- users-api-page/
		|- users-page/
|-shared/
	|- directives/
	|- pipes/
	|- store/
	|- ui/
	|- utils/
```

# Arquitectura Tradicional

se basa en la separación de responsabilidades por **funcionalidad y tipo de archivo**. A diferencia de la modular o la hexagonal, esta es más plana y directa, ideal para equipos que necesitan velocidad sin añadir demasiada abstracción.

```
src/
|- assets/          (Archivos estáticos: imágenes, fuentes, iconos)
|- components/      (Componentes globales y reutilizables)
|- config/          (Variables de entorno, constantes, axios config)
|- hooks/           (React) o composables/ (Vue) o services/ (Angular)
|- layouts/         (Estructuras de página: AdminLayout, AuthLayout)
|- middleware/      (Guards o protección de rutas)
|- router/          (Definición de rutas de la aplicación)
|- store/           (Estado global: Redux, Pinia, NgRx)
|- styles/          (CSS global, variables SASS/Tailwind)
|- utils/           (Funciones de ayuda: formateo de fechas, validaciones)
|- views/           (O pages/: Componentes que representan una ruta completa)
```

#### 1. `views/` (o `pages/`)

Son los componentes "padre" que están vinculados a una ruta.

- **Responsabilidad:** Orquestar los componentes pequeños. No deberían tener lógica compleja; su función es llamar a los servicios y pasar la información a los componentes hijos.
#### 2. `components/`

Aquí residen los componentes reutilizables de toda la aplicación (Botones, Inputs, Navbar, Footer).

- **Responsabilidad:** Ser lo más genéricos posible para poder usarse en múltiples vistas.
#### 3. `hooks / composables / services`

Es la **capa de lógica y datos**. Dependiendo del framework, el nombre cambia, pero el propósito es el mismo:

- **React (Hooks):** `useAuth.js`, `useUsers.js`.
- **Vue (Composables):** `useAuth.ts`.
- **Angular (Services):** `auth.service.ts`.
- **Responsabilidad:** Hacer llamadas a la API y gestionar la lógica que no es visual.
#### 4. `store/`

Maneja el estado compartido que persiste entre diferentes páginas.

- **Responsabilidad:** Guardar datos como el perfil del usuario, el carrito de compras o las preferencias de idioma.
#### 5. `layouts/`

Define la estructura visual común de las páginas.

- **Ejemplo:** Un layout que tiene el sidebar y el header fijos, y un espacio central donde se renderizan las `views`.