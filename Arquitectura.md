1. Alcance del MVP

Dentro: registro/login, CRUD de productos y disponibilidad, catálogo (búsqueda/filtros/ficha), carrito, checkout con pago, estados del pedido, promociones básicas, zona de cobertura, diseño responsive.
Fuera (V2): reseñas y calificaciones, panel administrativo avanzado, motor de recomendaciones con analítica avanzada.

2. Dimensiones y requisitos no funcionales
50–150 usuarios concurrentes en hora pico · catálogo de 100–500 productos
Respuesta: páginas <2s, backend <800ms · disponibilidad 99%
Seguridad: tráfico cifrado, contraseñas cifradas, sesiones con expiración, datos de tarjeta nunca almacenados (los maneja el proveedor de pagos), mitigaciones básicas de seguridad web
Mobile-first, buen contraste · arquitectura modular pensada para crecer
3. Modelado del dominio

Usuario, Dirección, Categoría, Producto, Carrito, ItemCarrito, Pedido, ItemPedido, Pago, Promoción — con sus relaciones (ver diagrama entidad-relación adjunto).
<img width="752" height="636" alt="Captura de pantalla 2026-08-02 141240" src="https://github.com/user-attachments/assets/333d3365-2ac0-45b4-b4bd-51d21d19a6e2" />


4. Componentes del sistema
Frontend web: SPA responsive con catálogo, carrito, checkout y panel admin embebido por rol
Backend: monolito modular (auth, catálogo, carrito/pedidos, pagos, notificaciones) — sin microservicios, por tamaño de equipo y plazo
Base de datos: modelo relacional
Pasarela de pago: proveedor externo, nunca se almacenan datos de tarjeta
Almacenamiento de imágenes: servicio externo con distribución acelerada
Analítica: reportes básicos de ventas; motor de sugerencias más avanzado queda para V2
5. Diagrama de componentes
<img width="611" height="457" alt="Captura de pantalla 2026-08-02 141257" src="https://github.com/user-attachments/assets/3d8dc928-5135-414d-a0d1-32f5f7f044b1" />

Cliente/Administrador → Frontend → Backend → Base de datos + Servicios externos (ver diagrama adjunto).
Justificación: monolito modular por su bajo costo operativo frente a microservicios, adecuado para el alcance y el plazo del MVP; los servicios externos quedan desacoplados para poder aislarse más adelante sin tocar el resto del sistema.