<head></head><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">GameHub — Tienda Online de Videojuegos</h1><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Plataforma web de comercio electrónico orientada a la venta de videojuegos digitales y físicos.<br>El sistema permite autenticación segura mediante JWT, gestión de catálogo, carrito de compras, pedidos, administración de usuarios y un menú dinámico jerárquico construido mediante recursividad.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Historias de Usuario — GameHub</h1>
IDENTIFICADOR | HISTORIA DE USUARIO
-- | --
HU-01 | Registro de usuario
HU-02 | Inicio de sesión
HU-03 | Renovación de sesión con Refresh Token
HU-04 | Cierre de sesión seguro
HU-05 | Visualizar catálogo de videojuegos
HU-06 | Buscar y filtrar videojuegos
HU-07 | Ver detalle de videojuego
HU-08 | Gestionar catálogo de videojuegos
HU-09 | Gestionar categorías
HU-10 | Visualizar carrito de compras
HU-11 | Agregar videojuegos al carrito
HU-12 | Modificar cantidad de productos
HU-13 | Eliminar ítems y vaciar carrito
HU-14 | Confirmar compra (Checkout)
HU-15 | Ver historial de pedidos
HU-16 | Ver detalle de pedido
HU-17 | Gestionar pedidos
HU-18 | Cambiar estado del pedido
HU-19 | Visualizar usuarios registrados
HU-20 | Gestionar menú de navegación jerárquico

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Funcionalidades Principales</h1><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li><p>Registro e inicio de sesión seguro</p></li><li><p>Renovación automática de sesión</p></li><li><p>Catálogo público de videojuegos</p></li><li><p>Búsqueda y filtrado avanzado</p></li><li><p>Carrito de compras persistente</p></li><li><p>Checkout y generación de pedidos</p></li><li><p>Gestión de estados de pedidos</p></li><li><p>Administración de videojuegos y categorías</p></li><li><p>Gestión dinámica del menú de navegación</p></li><li><p>Renderizado recursivo de opciones en Angular</p></li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Arquitectura General</h1><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">GameHub implementa una arquitectura por capas:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li><p>Frontend Angular SPA</p></li><li><p>Backend Spring Boot REST API</p></li><li><p>PostgreSQL como persistencia</p></li><li><p>Autenticación JWT Stateless</p></li><li><p>Infraestructura desplegada en Railway</p></li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">El sistema utiliza una estructura de menú jerárquico almacenada en base de datos mediante relaciones padre-hijo y renderizada recursivamente en el frontend.</p># GameHub — Tienda Online de Videojuegos

Plataforma web de comercio electrónico orientada a la venta de videojuegos digitales y físicos.
El sistema permite autenticación segura mediante JWT, gestión de catálogo, carrito de compras, pedidos, administración de usuarios y un menú dinámico jerárquico construido mediante recursividad.

---

# Historias de Usuario — GameHub

| IDENTIFICADOR                                               | HISTORIA DE USUARIO                     |
| ----------------------------------------------------------- | --------------------------------------- |
| [[HU-01](https://github.com/ghosstbabby12/GameHub/issues/1)](https://github.com/ghosstbabby12/GameHub/issues/1)  | Registro de usuario                     |
| [[HU-02](https://github.com/ghosstbabby12/GameHub/issues/2)](https://github.com/ghosstbabby12/GameHub/issues/2)  | Inicio de sesión                        |
| [[HU-03](https://github.com/ghosstbabby12/GameHub/issues/3)](https://github.com/ghosstbabby12/GameHub/issues/3)  | Renovación de sesión con Refresh Token  |
| [[HU-04](https://github.com/ghosstbabby12/GameHub/issues/4)](https://github.com/ghosstbabby12/GameHub/issues/4)  | Cierre de sesión seguro                 |
| [[HU-05](https://github.com/ghosstbabby12/GameHub/issues/5)](https://github.com/ghosstbabby12/GameHub/issues/5)  | Visualizar catálogo de videojuegos      |
| [[HU-06](https://github.com/ghosstbabby12/GameHub/issues/6)](https://github.com/ghosstbabby12/GameHub/issues/6)  | Buscar y filtrar videojuegos            |
| [[HU-07](https://github.com/ghosstbabby12/GameHub/issues/7)](https://github.com/ghosstbabby12/GameHub/issues/7)  | Ver detalle de videojuego               |
| [[HU-08](https://github.com/ghosstbabby12/GameHub/issues/8)](https://github.com/ghosstbabby12/GameHub/issues/8)  | Gestionar catálogo de videojuegos       |
| [[HU-09](https://github.com/ghosstbabby12/GameHub/issues/9)](https://github.com/ghosstbabby12/GameHub/issues/9)  | Gestionar categorías                    |
| [[HU-10](https://github.com/ghosstbabby12/GameHub/issues/10)](https://github.com/ghosstbabby12/GameHub/issues/10) | Visualizar carrito de compras           |
| [[HU-11](https://github.com/ghosstbabby12/GameHub/issues/11)](https://github.com/ghosstbabby12/GameHub/issues/11) | Agregar videojuegos al carrito          |
| [[HU-12](https://github.com/ghosstbabby12/GameHub/issues/12)](https://github.com/ghosstbabby12/GameHub/issues/12) | Modificar cantidad de productos         |
| [[HU-13](https://github.com/ghosstbabby12/GameHub/issues/13)](https://github.com/ghosstbabby12/GameHub/issues/13) | Eliminar ítems y vaciar carrito         |
| [[HU-14](https://github.com/ghosstbabby12/GameHub/issues/14)](https://github.com/ghosstbabby12/GameHub/issues/14) | Confirmar compra (Checkout)             |
| [[HU-15](https://github.com/ghosstbabby12/GameHub/issues/15)](https://github.com/ghosstbabby12/GameHub/issues/15) | Ver historial de pedidos                |
| [[HU-16](https://github.com/ghosstbabby12/GameHub/issues/16)](https://github.com/ghosstbabby12/GameHub/issues/16) | Ver detalle de pedido                   |
| [[HU-17](https://github.com/ghosstbabby12/GameHub/issues/17)](https://github.com/ghosstbabby12/GameHub/issues/17) | Gestionar pedidos                       |
| [[HU-18](https://github.com/ghosstbabby12/GameHub/issues/18)](https://github.com/ghosstbabby12/GameHub/issues/18) | Cambiar estado del pedido               |
| [[HU-19](https://github.com/ghosstbabby12/GameHub/issues/19)](https://github.com/ghosstbabby12/GameHub/issues/19) | Visualizar usuarios registrados         |
| [[HU-20](https://github.com/ghosstbabby12/GameHub/issues/20)](https://github.com/ghosstbabby12/GameHub/issues/20) | Gestionar menú de navegación jerárquico |

---

# Tecnologías Utilizadas

## Frontend

* Angular SPA
* TypeScript
* Angular Material / TailwindCSS
* HttpClient
* Renderizado recursivo de menú dinámico

## Backend

* Java 17
* Spring Boot 3.3.5
* Spring Security
* JWT Authentication
* Refresh Token
* Hibernate ORM
* API REST

## Base de Datos

* PostgreSQL
* Railway Cloud Database

## Infraestructura

* Railway Deployment
* Arquitectura Cliente-Servidor
* Comunicación REST/JSON
* Seguridad STATELESS con JWT

---

# Roles del Sistema

| Rol       | Descripción                                                |
| --------- | ---------------------------------------------------------- |
| VISITANTE | Usuario sin autenticación. Puede explorar el catálogo.     |
| USER      | Cliente autenticado que puede gestionar carrito y pedidos. |
| ADMIN     | Administrador con acceso a gestión completa del sistema.   |

---

# Funcionalidades Principales

* Registro e inicio de sesión seguro
* Renovación automática de sesión
* Catálogo público de videojuegos
* Búsqueda y filtrado avanzado
* Carrito de compras persistente
* Checkout y generación de pedidos
* Gestión de estados de pedidos
* Administración de videojuegos y categorías
* Gestión dinámica del menú de navegación
* Renderizado recursivo de opciones en Angular

---

# Arquitectura General

GameHub implementa una arquitectura por capas:

* Frontend Angular SPA
* Backend Spring Boot REST API
* PostgreSQL como persistencia
* Autenticación JWT Stateless
* Infraestructura desplegada en Railway

El sistema utiliza una estructura de menú jerárquico almacenada en base de datos mediante relaciones padre-hijo y renderizada recursivamente en el frontend.<head></head><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">GameHub — Tienda Online de Videojuegos</h1><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Plataforma web de comercio electrónico orientada a la venta de videojuegos digitales y físicos.<br>El sistema permite autenticación segura mediante JWT, gestión de catálogo, carrito de compras, pedidos, administración de usuarios y un menú dinámico jerárquico construido mediante recursividad.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Historias de Usuario — GameHub</h1>
IDENTIFICADOR | HISTORIA DE USUARIO
-- | --
HU-01 | Registro de usuario
HU-02 | Inicio de sesión
HU-03 | Renovación de sesión con Refresh Token
HU-04 | Cierre de sesión seguro
HU-05 | Visualizar catálogo de videojuegos
HU-06 | Buscar y filtrar videojuegos
HU-07 | Ver detalle de videojuego
HU-08 | Gestionar catálogo de videojuegos
HU-09 | Gestionar categorías
HU-10 | Visualizar carrito de compras
HU-11 | Agregar videojuegos al carrito
HU-12 | Modificar cantidad de productos
HU-13 | Eliminar ítems y vaciar carrito
HU-14 | Confirmar compra (Checkout)
HU-15 | Ver historial de pedidos
HU-16 | Ver detalle de pedido
HU-17 | Gestionar pedidos
HU-18 | Cambiar estado del pedido
HU-19 | Visualizar usuarios registrados
HU-20 | Gestionar menú de navegación jerárquico

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Funcionalidades Principales</h1><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li><p>Registro e inicio de sesión seguro</p></li><li><p>Renovación automática de sesión</p></li><li><p>Catálogo público de videojuegos</p></li><li><p>Búsqueda y filtrado avanzado</p></li><li><p>Carrito de compras persistente</p></li><li><p>Checkout y generación de pedidos</p></li><li><p>Gestión de estados de pedidos</p></li><li><p>Administración de videojuegos y categorías</p></li><li><p>Gestión dinámica del menú de navegación</p></li><li><p>Renderizado recursivo de opciones en Angular</p></li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Arquitectura General</h1><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">GameHub implementa una arquitectura por capas:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li><p>Frontend Angular SPA</p></li><li><p>Backend Spring Boot REST API</p></li><li><p>PostgreSQL como persistencia</p></li><li><p>Autenticación JWT Stateless</p></li><li><p>Infraestructura desplegada en Railway</p></li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">El sistema utiliza una estructura de menú jerárquico almacenada en base de datos mediante relaciones padre-hijo y renderizada recursivamente en el frontend.</p># GameHub — Tienda Online de Videojuegos

Plataforma web de comercio electrónico orientada a la venta de videojuegos digitales y físicos.
El sistema permite autenticación segura mediante JWT, gestión de catálogo, carrito de compras, pedidos, administración de usuarios y un menú dinámico jerárquico construido mediante recursividad.

---

# Historias de Usuario — GameHub

| IDENTIFICADOR                                               | HISTORIA DE USUARIO                     |
| ----------------------------------------------------------- | --------------------------------------- |
| [[HU-01](https://github.com/ghosstbabby12/GameHub/issues/1)](https://github.com/ghosstbabby12/GameHub/issues/1)  | Registro de usuario                     |
| [[HU-02](https://github.com/ghosstbabby12/GameHub/issues/2)](https://github.com/ghosstbabby12/GameHub/issues/2)  | Inicio de sesión                        |
| [[HU-03](https://github.com/ghosstbabby12/GameHub/issues/3)](https://github.com/ghosstbabby12/GameHub/issues/3)  | Renovación de sesión con Refresh Token  |
| [[HU-04](https://github.com/ghosstbabby12/GameHub/issues/4)](https://github.com/ghosstbabby12/GameHub/issues/4)  | Cierre de sesión seguro                 |
| [[HU-05](https://github.com/ghosstbabby12/GameHub/issues/5)](https://github.com/ghosstbabby12/GameHub/issues/5)  | Visualizar catálogo de videojuegos      |
| [[HU-06](https://github.com/ghosstbabby12/GameHub/issues/6)](https://github.com/ghosstbabby12/GameHub/issues/6)  | Buscar y filtrar videojuegos            |
| [[HU-07](https://github.com/ghosstbabby12/GameHub/issues/7)](https://github.com/ghosstbabby12/GameHub/issues/7)  | Ver detalle de videojuego               |
| [[HU-08](https://github.com/ghosstbabby12/GameHub/issues/8)](https://github.com/ghosstbabby12/GameHub/issues/8)  | Gestionar catálogo de videojuegos       |
| [[HU-09](https://github.com/ghosstbabby12/GameHub/issues/9)](https://github.com/ghosstbabby12/GameHub/issues/9)  | Gestionar categorías                    |
| [[HU-10](https://github.com/ghosstbabby12/GameHub/issues/10)](https://github.com/ghosstbabby12/GameHub/issues/10) | Visualizar carrito de compras           |
| [[HU-11](https://github.com/ghosstbabby12/GameHub/issues/11)](https://github.com/ghosstbabby12/GameHub/issues/11) | Agregar videojuegos al carrito          |
| [[HU-12](https://github.com/ghosstbabby12/GameHub/issues/12)](https://github.com/ghosstbabby12/GameHub/issues/12) | Modificar cantidad de productos         |
| [[HU-13](https://github.com/ghosstbabby12/GameHub/issues/13)](https://github.com/ghosstbabby12/GameHub/issues/13) | Eliminar ítems y vaciar carrito         |
| [[HU-14](https://github.com/ghosstbabby12/GameHub/issues/14)](https://github.com/ghosstbabby12/GameHub/issues/14) | Confirmar compra (Checkout)             |
| [[HU-15](https://github.com/ghosstbabby12/GameHub/issues/15)](https://github.com/ghosstbabby12/GameHub/issues/15) | Ver historial de pedidos                |
| [[HU-16](https://github.com/ghosstbabby12/GameHub/issues/16)](https://github.com/ghosstbabby12/GameHub/issues/16) | Ver detalle de pedido                   |
| [[HU-17](https://github.com/ghosstbabby12/GameHub/issues/17)](https://github.com/ghosstbabby12/GameHub/issues/17) | Gestionar pedidos                       |
| [[HU-18](https://github.com/ghosstbabby12/GameHub/issues/18)](https://github.com/ghosstbabby12/GameHub/issues/18) | Cambiar estado del pedido               |
| [[HU-19](https://github.com/ghosstbabby12/GameHub/issues/19)](https://github.com/ghosstbabby12/GameHub/issues/19) | Visualizar usuarios registrados         |
| [[HU-20](https://github.com/ghosstbabby12/GameHub/issues/20)](https://github.com/ghosstbabby12/GameHub/issues/20) | Gestionar menú de navegación jerárquico |

---

# Tecnologías Utilizadas

## Frontend

* Angular SPA
* TypeScript
* Angular Material / TailwindCSS
* HttpClient
* Renderizado recursivo de menú dinámico

## Backend

* Java 17
* Spring Boot 3.3.5
* Spring Security
* JWT Authentication
* Refresh Token
* Hibernate ORM
* API REST

## Base de Datos

* PostgreSQL
* Railway Cloud Database

## Infraestructura

* Railway Deployment
* Arquitectura Cliente-Servidor
* Comunicación REST/JSON
* Seguridad STATELESS con JWT

---

# Roles del Sistema

| Rol       | Descripción                                                |
| --------- | ---------------------------------------------------------- |
| VISITANTE | Usuario sin autenticación. Puede explorar el catálogo.     |
| USER      | Cliente autenticado que puede gestionar carrito y pedidos. |
| ADMIN     | Administrador con acceso a gestión completa del sistema.   |

---

# Funcionalidades Principales

* Registro e inicio de sesión seguro
* Renovación automática de sesión
* Catálogo público de videojuegos
* Búsqueda y filtrado avanzado
* Carrito de compras persistente
* Checkout y generación de pedidos
* Gestión de estados de pedidos
* Administración de videojuegos y categorías
* Gestión dinámica del menú de navegación
* Renderizado recursivo de opciones en Angular

---

# Arquitectura General

GameHub implementa una arquitectura por capas:

* Frontend Angular SPA
* Backend Spring Boot REST API
* PostgreSQL como persistencia
* Autenticación JWT Stateless
* Infraestructura desplegada en Railway

El sistema utiliza una estructura de menú jerárquico almacenada en base de datos mediante relaciones padre-hijo y renderizada recursivamente en el frontend.