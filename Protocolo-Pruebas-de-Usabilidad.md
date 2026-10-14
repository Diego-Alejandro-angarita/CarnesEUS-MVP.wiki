# Protocolo de Pruebas de Usabilidad — Sprint 2

**Objetivo:** validar que un cliente nuevo y una persona del personal de la carnicería puedan completar las tareas clave del MVP sin ayuda.

> **Alcance:** este documento solo planea las pruebas. La ejecución con usuarios reales se hace en el Sprint 3.

## Avisos sobre el backlog

- **FR-06 – Toma de datos**: no está fusionado a `development` (vive en la rama `feature/FR-06-toma-de-datos`) y resultó ser un dashboard de estadísticas de ventas con IA para el staff, no una captura de datos del cliente. Pendiente de confirmar el alcance real con el equipo.
- **FR-17 – Botón de pedido rápido por WhatsApp**: no tiene ninguna implementación en el repositorio (ni rama, ni commit). La tarea de este requisito queda marcada como *pendiente de desarrollo*.

## Criterios de evaluación

Los mismos cuatro criterios se miden en todas las tareas:

| Criterio | Qué se mide |
|---|---|
| Tasa de éxito | % de participantes que completa la tarea sin ayuda del facilitador |
| Tiempo en tarea | Segundos/minutos desde que se lee la tarea hasta que se completa |
| Tasa de error | Número de pasos equivocados o intentos fallidos antes de lograrlo |
| Satisfacción | Pregunta post-tarea de 1 a 5: "¿Qué tan fácil te pareció esto?" |

---

## Perfil 1 — Cliente

### Tarea 1 — Zona de cobertura (FR-15)

**Tarea:** "Vives en un barrio específico y quieres saber si CarnesEUS hace domicilios ahí antes de decidir si comprar. Averígualo en la página."

**Hipótesis:** El indicador de cobertura se encuentra sin ayuda porque está enlazado como "Cobertura" en el menú principal, y el autocompletado de Municipio/Barrio evita errores de escritura.

**Pregunta de investigación:** ¿Los usuarios entienden el resultado ("Si llegamos" / "Fuera de la zona") sin necesitar explicación adicional?

### Tarea 2 — Promociones en el catálogo (FR-13)

**Tarea:** "Busca en el catálogo un producto que esté en promoción e identifica cuánto te ahorrarías comprándolo."

**Hipótesis:** La insignia "-X%" junto al precio tachado es suficientemente visible para identificar la promoción sin instrucciones.

**Pregunta de investigación:** ¿Los usuarios distinguen correctamente el precio con descuento del precio original?

### Tarea 3 — Comprar con pago por transferencia (FR-11)

**Tarea:** "Agrega dos productos al carrito y completa la compra pagando por transferencia."

**Hipótesis:** El formulario de "Datos de entrega" junto al selector de método de pago (con su explicación de qué implica cada uno) se completa sin asistencia.

**Pregunta de investigación:** ¿Los usuarios comprenden qué deben hacer después de confirmar el pedido (transferir y usar el número de pedido como referencia)?

### Tarea 4 — Calificar una compra (FR-18)

**Tarea:** "Acabas de comprar. Califica uno de los productos y deja un comentario sobre tu experiencia."

**Hipótesis:** Mostrar el formulario de reseña directamente en la pantalla de confirmación (sin volver al catálogo) aumenta la probabilidad de que el usuario la complete.

**Pregunta de investigación:** ¿Los usuarios notan y usan la sección "Califica tu compra" sin que se les señale dónde está?

### Tarea 5 — Consultar el estado de un pedido (FR-12)

**Tarea:** "Sin iniciar sesión, consulta en qué va un pedido que hiciste, usando el número de pedido y tu correo."

**Hipótesis:** El formulario "Consulta tu pedido" es suficientemente visible para alguien sin sesión iniciada.

**Pregunta de investigación:** ¿Los usuarios interpretan correctamente la línea de tiempo (Recibido / En preparación / En camino / Entregado) y ubican en qué paso está su pedido?

### Tarea 6 — Pedido rápido por WhatsApp (FR-17 — pendiente de desarrollo)

**Tarea:** "Haz un pedido rápido de un producto específico por WhatsApp, sin pasar por el carrito."

**Hipótesis:** Pendiente — no hay diseño ni implementación todavía.

**Pregunta de investigación:** Pendiente de definición con el equipo antes de poder formularla.

---

## Perfil 2 — Personal administrativo (staff)

### Tarea 7 — Crear y agotar un producto (FR-19)

**Tarea:** "Agrega un producto nuevo al catálogo y, después, márcalo como agotado."

**Hipótesis:** El flujo de alta reutiliza los mismos campos que el personal ya conoce de otras pantallas, así que no necesita capacitación previa.

**Pregunta de investigación:** ¿El personal entiende la diferencia entre marcar "Agotado" y "Eliminar" un producto?

### Tarea 8 — Crear una promoción (FR-13)

**Tarea:** "Crea una promoción del 20% de descuento para dos productos, válida por una semana a partir de hoy."

**Hipótesis:** El selector de productos filtrable y los campos de fecha permiten crear la promoción sin errores de validación.

**Pregunta de investigación:** ¿El personal comprende la diferencia entre los estados "programada" y "vigente" de una promoción?

### Tarea 9 — Cambiar la etapa de un pedido (FR-12 + FR-19)

**Tarea:** "Busca un pedido 'Por confirmar', cámbialo a 'En preparación' y luego a 'En camino'."

**Hipótesis:** Mostrar un solo botón con el siguiente paso disponible ("Pasar a en preparación") evita que el personal se equivoque de etapa.

**Pregunta de investigación:** ¿El personal distingue correctamente entre el estado del pago (Por confirmar/Por cobrar/Pagado) y la etapa de entrega (Recibido/En preparación/...)?

### Tarea 10 — Desactivar un usuario (FR-19)

**Tarea:** "Busca a un cliente registrado por su correo y desactiva su cuenta."

**Hipótesis:** La tabla de usuarios con el botón de activar/desactivar es suficiente sin necesitar una pantalla de confirmación aparte.

**Pregunta de investigación:** ¿El personal entiende qué efecto tiene desactivar una cuenta (el cliente ya no puede iniciar sesión)?

### Tarea 11 — Estadísticas de ventas (FR-06 — pendiente de fusión)

**Tarea:** "Revisa cuánto se vendió la semana pasada y cuál fue el producto más vendido."

**Hipótesis:** Los KPIs (Total vendido, Pedidos, Ticket promedio) y la tabla "Productos más vendidos" responden la pregunta sin necesitar capacitación.

**Pregunta de investigación:** ¿El personal interpreta correctamente el rango de fechas y los KPIs mostrados?

> Nota: requiere construir/probar sobre la rama `feature/FR-06-toma-de-datos`, que no está fusionada a `development`.
