# ✅RequerimientosFuncionales
## RF-01 · Autenticación y Registro
* RF-01.1 — El sistema permite registrar un nuevo usuario con nombre, email y contraseña
* RF-01.2 — El sistema permite iniciar sesión y retorna un access token JWT (1h) y un refresh token (7d)
* RF-01.3 — El sistema renueva el access token usando el refresh token sin requerir nuevo login
* RF-01.4 — El sistema permite cerrar sesión invalidando el refresh token en base de datos
* RF-01.5 — El sistema permite cancelar el registro en cualquier momento antes de confirmarlo
* RF-01.6 — El sistema muestra un mensaje de confirmación con cuenta regresiva (3s) tras registrarse exitosamente
* RF-02 · Catálogo de Videojuegos
* RF-02.1 — El sistema muestra todos los videojuegos disponibles en stock
* RF-02.2 — El sistema permite buscar videojuegos por título
* RF-02.3 — El sistema filtra videojuegos por categoría
* RF-02.4 — El sistema filtra videojuegos por plataforma (PS5, XBOX, PC, SWITCH, MOBILE)
* RF-02.5 — El sistema muestra el detalle de un videojuego: descripción, precio, plataforma y género
* RF-03 · Gestión de Categorías
* RF-03.1 — El sistema lista todas las categorías disponibles
* RF-03.2 — El administrador puede crear, editar y eliminar categorías desde el panel
* RF-04 · Carrito de Compras
* RF-04.1 — El usuario autenticado puede agregar videojuegos al carrito
* RF-04.2 — El usuario puede actualizar la cantidad de un ítem en el carrito
* RF-04.3 — El usuario puede eliminar ítems individuales del carrito
* RF-04.4 — El usuario puede vaciar el carrito completo
* RF-04.5 — El usuario puede realizar checkout, convirtiendo el carrito en un pedido confirmado
* RF-05 · Gestión de Pedidos
* RF-05.1 — El usuario consulta su historial de pedidos con detalle de ítems, precios y subtotales
* RF-05.2 — El administrador puede ver todos los pedidos del sistema
* RF-05.3 — El administrador puede crear pedidos manuales asignando cliente, estado e ítems
* RF-05.4 — El administrador puede cambiar el estado de un pedido:
PENDIENTE → CONFIRMADO → ENVIADO → ENTREGADO
PENDIENTE → CANCELADO
* RF-05.5 — El administrador puede eliminar un pedido del sistema
* RF-06 · Gestión de Usuarios (Admin)
* RF-06.1 — El administrador lista todos los usuarios registrados
* RF-06.2 — El administrador puede cambiar el rol de un usuario (USER / ADMIN)
* RF-06.3 — El administrador puede eliminar un usuario del sistema
* RF-06.4 — El administrador puede filtrar usuarios por rol
* RF-07 · Panel Administrativor
* RF-07.1 — El administrador puede crear, editar y eliminar videojuegos desde el panel
* RF-07.2 — El panel muestra imágenes en miniatura de cada videojuego en la tabla
* RF-07.3 — El panel incluye un dashboard con estadísticas globales:
Total de pedidos
Total de usuarios registrados
Total de videojuegos en catálogo
Ingresos acumulados
* RF-08 · Menú de Navegación
* RF-08.1 — El sistema muestra un menú lateral dinámico cargado desde base de datos
* RF-08.2 — El menú navega correctamente a secciones filtradas por género de videojuego
* RF-08.3 — El menú soporta estructura jerárquica padre → hijos construida de forma recursiva