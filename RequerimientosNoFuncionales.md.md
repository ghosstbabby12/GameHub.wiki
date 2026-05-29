# Requisitos No Funcionales
## RNF-01 · Seguridad
* RNF-01.1 — Las contraseñas se almacenan encriptadas con BCrypt
* RNF-01.2 — Toda comunicación requiere JWT válido, excepto: login, registro y catálogo público
* RNF-01.3 — Los endpoints de administración requieren rol ROLE_ADMIN
* RNF-01.4 — Los tokens expirados o malformados son rechazados con error 401 Unauthorized
* RNF-02 · Rendimiento
* RNF-02.1 — El frontend usa detección de cambios zoneless (Angular 19) para minimizar re-renders innecesarios
* RNF-02.2 — Las peticiones del dashboard se ejecutan en paralelo con forkJoin y timeout de 8 segundos por llamada
* RNF-02.3 — Las relaciones entre entidades usan carga lazy (FetchType.LAZY) para evitar consultas innecesarias
* RNF-03 · Disponibilidad y Despliegue
* RNF-03.1 — El backend se despliega en Railway con variables de entorno para credenciales sensibles
* RNF-03.2 — El esquema de base de datos usa ddl-auto=update para preservar datos entre reinicios
* RNF-03.3 — Los datos iniciales (usuarios, catálogo, menú) se cargan automáticamente al arrancar mediante DataInitializer
* RNF-04 · Mantenibilidad
* RNF-04.1 — Los servicios dependen de interfaces (IVideojuegoService, IAuthService, etc.) y no de implementaciones concretas (principio de inversión de dependencias)
* RNF-04.2 — La lógica de negocio está separada del controlador mediante capas: Controller → Service → Repository
* RNF-04.3 — Los conceptos de POO aplicados están documentados explícitamente en el código:
Herencia simple — Persona → Usuario, Cliente, Admin
Herencia múltiple de interfaces — IVideojuegoService extends IConsultable, IModificable
Composición — Pedido tiene ItemPedido, Carrito tiene ItemCarrito
Delegación — AuthService delega JWT a JwtUtils y tokens a RefreshTokenService
Recursividad — MenuOpcionService.toDTO() construye el árbol de menú recursivamente
* RNF-05 · Usabilidad
* RNF-05.1 — La interfaz es una SPA (Single Page Application) desarrollada en Angular 19
* RNF-05.2 — El sistema muestra mensajes de éxito y error al usuario tras cada operación
* RNF-05.3 — Los mensajes de éxito desaparecen automáticamente después de 3 segundos
* RNF-05.4 — La navegación entre secciones no recarga la página completa
* RNF-06 · Integridad de Datos
* RNF-06.1 — No pueden existir dos usuarios con el mismo email (restricción única en BD)
* RNF-06.2 — Un pedido no puede crearse sin al menos un ítem válido con videojuego y cantidad
* RNF-06.3 — El estado de un pedido solo acepta valores definidos en el enum EstadoPedido
* RNF-06.4 — Al eliminar un pedido o usuario se eliminan en cascada sus entidades dependientes
