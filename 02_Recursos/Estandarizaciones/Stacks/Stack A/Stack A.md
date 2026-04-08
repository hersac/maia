# Java Full Stack

El Stack A corrsponde al Stack Java para #backend y #frontend. Esto esta comprendido por las tecnologías:

## #Angular 
Esta pensado por su alta reactividad, escalabilidad robusta y estándares bien definidos por el propio framework por lo cual no es necesario preocuparse por el código spaguetti. Se trabaja con la versión de Angular 21 lo que permite trabajar de manera reactiva con el estado y las vistas gracias as signals. Sin embargo se puede continuar trabajando con RxJs.

Lista de tecnologías integradas al framework:
- Tailwind
- PNPM
- RxJs
- Signals
- HttpClient
- Prettier
- Eslint

## #SpringBoot 
Esta tecnología es seleccionada debido a su robustes y facilidad de integrar desde su propio stack herramientas como Spring Security, Spring Web o Web Flux, Spring Vaidation o Open Api, sin la necesidad de regirse a reglas del propio framework

Lista de tecnologías integradas al framework:
- Spring security
- Spring JPA
- Spring Validation
- Spring Doc Open API
- Thymelief
- PostgreSQL
- FlyWay
- Mapstruct
- HttpClient
- Docker Compose
## #PostgresSQlL 
Se selecciona esta tecnología gracias a su gran capacidad de almacenamiento de datos, estructura relacional, facilidad para trabajar con sentencias SQL ademas de que al ser el standard del mercado 

## Arquitectura

La arquitectura utilizada para este tipo de proyectos es la arquitectura [[Domain Driven Design (DDD)|DDD]] orientada a pensar hacia el futuro dividiendo todos los contextos en modulo. Si estas aplicaciones crecen lo suficiente pueden ser separadas y convertir el propio modulo en un servicio aparte. es por eso también que se piensa en micro servicios.