## 1. Resumen ejecutivo de funcionalidades

CarnesEUS es una aplicación orientada a facilitar la consulta de productos, la realización de pedidos y la administración de operaciones de un canal digital para una carnicería.

La siguiente tabla presenta las funcionalidades identificadas en el código revisado y su estado de verificación registrado.

| Funcionalidad | Alcance identificado en el código revisado | Estado de verificación final |
|---|---|---|
| Catálogo | Productos, precios, búsqueda, filtros y disponibilidad | Verificado |
| Cuentas | Registro, inicio de sesión y roles | Verificado |
| Carrito y compra | Cantidades, total, datos de entrega y confirmación de pedido | Verificado |
| Pagos | Transferencia con revisión del personal y cobro contraentrega | Verificado |
| Seguimiento | Etapas del pedido y consulta por cliente | Pendiente de prueba final |
| Promociones | Descuentos sobre productos y fechas de vigencia | Pendiente de prueba final |
| Cobertura | Consulta de zonas de domicilio | Verificado |
| Reseñas | Calificación y comentario de clientes habilitados | Pendiente de prueba final |
| Administración | Productos, promociones, usuarios y pedidos | Acceso al admin de Django reportado |
| Estadísticas | Consulta de ventas e indicadores | Pendiente de prueba final con datos controlados |
| WhatsApp | Contacto con un asesor | Pedido rápido completo |

Los estados corresponden a la información registrada en la revisión del proyecto. Las funcionalidades pendientes deben someterse a las verificaciones correspondientes antes de declarar su aceptación final.

## 2. Evidencias de pruebas y calidad

La calidad del producto debe sustentarse mediante pruebas funcionales, automatizadas y de usabilidad, además de evidencias del despliegue y la aceptación del negocio.

| Tipo de evidencia | Disponible | Pendiente para cierre |
|---|---|---|
| Pruebas funcionales | Casos y evidencias documentados en la Wiki | Confirmar vigencia sobre la versión final |
| Pruebas automáticas | Código de pruebas y configuración de ejecución | Adjuntar ejecución final, fecha, versión y resultados |
| Pruebas de usabilidad | Protocolo y plantilla; ejemplo simulado separado | Ejecutar sesiones reales y registrar resultados |
| Despliegue | Despliegue en internet | Enlace público y documentación de publicación |
| Aceptación | Sin acta de aceptación aportada | Revisión y aceptación del representante del negocio |

### Consideraciones sobre las pruebas de usabilidad

Las pruebas de usabilidad deberán contemplar dos perfiles de clientes:

- **Clientes nuevos:** Personas que no han utilizado previamente el canal digital de CarnesEUS y necesitan descubrir su funcionamiento.
- **Clientes habituales:** Personas familiarizadas con el negocio y sus productos, cuya experiencia permite evaluar el uso del canal como alternativa de compra.

Esta división permitirá identificar diferencias en la comprensión de la interfaz, la navegación y la ejecución de las tareas.

Los ejemplos simulados de pruebas de usabilidad deben mantenerse identificados como simulaciones y no presentarse como resultados obtenidos con participantes reales.

## 3. Métricas y recomendaciones

Se propone utilizar indicadores para monitorear tanto el desempeño comercial del canal digital como la calidad de la aplicación.

| Métrica | Meta propuesta / acción |
|---|---|
| Pedidos digitales mensuales | Revisar frente al equilibrio estimado de 27 pedidos |
| Contribución por pedido | Contrastar con el supuesto de 18.000 COP |
| Éxito de tareas de clientes | Registrar éxito sin ayuda por tarea y grupo |
| Tiempo y errores por tarea | Medir durante las sesiones y priorizar dificultades |
| Facilidad de uso | Registrar valoración de 1 a 5 después de cada tarea |
| Pruebas automáticas aprobadas | Adjuntar aprobadas, fallidas y total de la versión entregada |
| Entregas a tiempo | Definir compromiso de tiempo y medir su cumplimiento |
| Recuperación de información | Ejecutar y documentar una recuperación de respaldo |

### Recomendaciones de seguimiento

Se recomienda revisar periódicamente los indicadores comerciales y técnicos con el propósito de identificar oportunidades de mejora.

El seguimiento de los pedidos digitales permitirá contrastar los resultados reales con los escenarios financieros proyectados.

Las métricas de usabilidad ayudarán a identificar dificultades experimentadas por clientes nuevos y habituales.

Por su parte, los indicadores de pruebas automáticas, entregas y recuperación de