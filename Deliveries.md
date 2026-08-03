<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Deliveries</h1>
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Deliverable 1: Project Definition and Software Requirements Specification (Sprint 0)&lt;/b&gt;&lt;/summary&gt;
<h2>1. Definición del Producto</h2>
<h3>1.1 Descripción del problema y su solución software</h3>
<p>Actualmente, muchas carnicerías tradicionales dependen exclusivamente de la venta física en tienda, lo que limita su alcance de clientes y su capacidad de crecimiento. Los clientes deben desplazarse físicamente al local, no tienen visibilidad previa de los cortes disponibles, sus precios o presentaciones, y no cuentan con opciones de pago digital ni de entrega a domicilio. Esto representa una barrera tanto para clientes actuales (que buscan comodidad) como para clientes potenciales que preferirían comprar en línea.</p>
<p>Para resolver esta problemática, se propone el desarrollo de una <strong>plataforma de e-commerce para carnicería</strong>, que permita:</p>
<ul>
<li>Mostrar el catálogo de cortes de carne disponibles (con fotos, descripciones, precios y presentaciones).</li>
<li>Realizar pedidos en línea de forma sencilla.</li>
<li>Procesar pagos digitales de manera segura.</li>
<li>Gestionar el domicilio de los pedidos hasta la puerta del cliente.</li>
</ul>
<p>Con esto, la carnicería busca expandir su base de clientes, modernizar su operación y ofrecer una experiencia de compra más ágil, cómoda y eficiente.</p>
<h3>1.2 Personas y roles del proyecto</h3>

Nombre | Correo institucional | Foto | Rol
-- | -- | -- | --
Juan José Montoya | jjmontoya5@eafit.edu.co | <img width="80" height="80" alt="Juan José Montoya" src="https://github.com/user-attachments/assets/60a01101-f682-4fbc-9c0b-a7d8b020674e" /> | Desarrollador
Miguel Aguilar | maaguilarg@eafit.edu.co | <img width="80" height="80" alt="Miguel Aguilar" src="https://github.com/user-attachments/assets/81a173a9-dfa0-4070-b965-e5ab998ec90c" /> | Desarrollador
Valentina Hidalgo | vhidalgou@eafit.edu.co | <img width="80" height="80" alt="Valentina Hidalgo" src="https://github.com/user-attachments/assets/fe7499dc-726c-4688-9bfa-8b42dfef64b2" /> | Scrum Master
Diego Angarita | maaguilarg@eafit.edu.co | <img width="80" height="80" alt="Diego Angarita" src="https://github.com/user-attachments/assets/d2b89407-76f8-4627-bfc5-fc075fa808ba" /> | Desarrollador
Juan Miguel Arriola | jmarriolam@eafit.edu.co | <img width="80" height="80" alt="Juan Miguel Arriola" src="https://github.com/user-attachments/assets/55a1a852-67b3-49e4-aa38-cc2a965dc956" /> | UX
David Osorio | maaguilarg@eafit.edu.co | <img width="80" height="80" alt="David Osorio" src="https://github.com/user-attachments/assets/b0f415ee-4e02-4a7b-b994-624f19ceaa0d" /> | Analista de Datos e IA


<blockquote>
<p>⚠️ <strong>Pendiente:</strong> agrupar estas 20 historias en épicas (ej. Cuenta y Perfil, Catálogo, Carrito y Checkout, Pedidos y Pagos, Administración) tanto en el Backlog de GitHub como aquí.</p>
</blockquote>
<hr>
<h2>4. Sprint 1 Planning</h2>
<blockquote>
<p>⚠️ <strong>Pendiente.</strong> Para cada historia de usuario asignada al Sprint 1 se debe incluir: lista de tareas, criterios de aceptación, estimación de esfuerzo y responsable.</p>
</blockquote>
<hr>
<h2>5. Diseño de la Arquitectura</h2>
<h3>5.1 Alcance del MVP</h3>
<p><strong>Dentro del alcance:</strong> registro/login, CRUD de productos y disponibilidad, catálogo (búsqueda/filtros/ficha), carrito, checkout con pago, estados del pedido, promociones básicas, zona de cobertura, diseño responsive.</p>
<p><strong>Fuera de alcance (V2):</strong> reseñas y calificaciones, panel administrativo avanzado, motor de recomendaciones con analítica avanzada.</p>
<h3>5.2 Dimensiones del sistema y Requisitos No Funcionales</h3>
<ul>
<li><strong>Carga esperada:</strong> 50–150 usuarios concurrentes en hora pico · catálogo de 100–500 productos.</li>
<li><strong>Rendimiento:</strong> respuesta de páginas &lt; 2s, backend &lt; 800ms · disponibilidad 99%.</li>
<li><strong>Seguridad:</strong> tráfico cifrado, contraseñas cifradas, sesiones con expiración, datos de tarjeta nunca almacenados (los maneja el proveedor de pagos), mitigaciones básicas de seguridad web.</li>
<li><strong>Usabilidad/Accesibilidad:</strong> diseño mobile-first, buen contraste.</li>
<li><strong>Escalabilidad:</strong> arquitectura modular pensada para crecer.</li>
</ul>
<h3>5.3 Modelado del dominio</h3>
<p>Entidades principales: <strong>Usuario, Dirección, Categoría, Producto, Carrito, ItemCarrito, Pedido, ItemPedido, Pago, Promoción</strong>, con sus relaciones (ver diagrama entidad-relación adjunto).</p>
&lt;img width="600" alt="Diagrama entidad-relación" src="https://github.com/user-attachments/assets/333d3365-2ac0-45b4-b4bd-51d21d19a6e2" /&gt;
<h3>5.4 Descripción de los componentes</h3>
<ul>
<li><strong>Frontend web:</strong> SPA responsive con catálogo, carrito, checkout y panel admin embebido por rol.</li>
<li><strong>Backend:</strong> monolito modular (auth, catálogo, carrito/pedidos, pagos, notificaciones) — sin microservicios, por tamaño de equipo y plazo.</li>
<li><strong>Base de datos:</strong> modelo relacional.</li>
<li><strong>Pasarela de pago:</strong> proveedor externo, nunca se almacenan datos de tarjeta.</li>
<li><strong>Almacenamiento de imágenes:</strong> servicio externo con distribución acelerada.</li>
<li><strong>Analítica:</strong> reportes básicos de ventas; motor de sugerencias más avanzado queda para V2.</li>
</ul>
<h3>5.5 Diagrama de componentes del sistema</h3>
&lt;img width="500" alt="Diagrama de componentes" src="https://github.com/user-attachments/assets/3d8dc928-5135-414d-a0d1-32f5f7f044b1" /&gt;
<p><strong>Flujo:</strong> Cliente/Administrador → Frontend → Backend → Base de datos + Servicios externos.</p>
<p><strong>Justificación:</strong> se eligió un monolito modular por su bajo costo operativo frente a microservicios, adecuado para el alcance y el plazo del MVP; los servicios externos quedan desacoplados para poder aislarse más adelante sin tocar el resto del sistema.</p>
<hr>
<h2>6. Diseño de Interfaces</h2>
<h3>6.1 Prototipo</h3>
<blockquote>
<p>⚠️ <strong>Pendiente.</strong> Falta el prototipo dinámico (mockup interactivo) para las primeras pruebas de aceptación.</p>
</blockquote>
<h3>6.2 Prueba de prototipo</h3>
<blockquote>
<p>⚠️ <strong>Pendiente.</strong> Falta la sesión de pruebas con el usuario e indicar si aceptó el diseño.</p>
</blockquote>
<hr>
<h2>7. Sustentación</h2>
<blockquote>
<p>⚠️ <strong>Pendiente — obligatoria para todos los integrantes.</strong> Checklist de contenidos a cubrir:</p>
<ul>
<li>[ ] Problemática (con cifras/estadísticas).</li>
<li>[ ] Solución propuesta y cómo resuelve la problemática.</li>
<li>[ ] Arquitectura planteada.</li>
<li>[ ] Tecnologías a usar.</li>
<li>[ ] Principales funcionalidades.</li>
<li>[ ] Prototipos (idealmente interactivos).</li>
<li>[ ] Análisis de competencia y ventaja competitiva.</li>
<li>[ ] Mostrar el backlog.</li>
</ul>
</blockquote>
&lt;/details&gt;
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Deliverable 2: Solution design + Functionality preview&lt;/b&gt;&lt;/summary&gt;
<blockquote>
<p>Contenido pendiente.</p>
</blockquote>
&lt;/details&gt;
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Deliverable 3: MPV&lt;/b&gt;&lt;/summary&gt;
<blockquote>
<p>Contenido pendiente.</p>
</blockquote>
&lt;/details&gt;
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Deliverable 4: PMV + Documentation&lt;/b&gt;&lt;/summary&gt;
<blockquote>
<p>Contenido pendiente.</p>
</blockquote>
&lt;/details&gt;</body></html><!--EndFragment-->
</body>
</html># Deliveries

<details>
<summary><b>Deliverable 1: Project Definition and Software Requirements Specification (Sprint 0)</b></summary>

## 1. Definición del Producto

### 1.1 Descripción del problema y su solución software

Actualmente, muchas carnicerías tradicionales dependen exclusivamente de la venta física en tienda, lo que limita su alcance de clientes y su capacidad de crecimiento. Los clientes deben desplazarse físicamente al local, no tienen visibilidad previa de los cortes disponibles, sus precios o presentaciones, y no cuentan con opciones de pago digital ni de entrega a domicilio. Esto representa una barrera tanto para clientes actuales (que buscan comodidad) como para clientes potenciales que preferirían comprar en línea.

Para resolver esta problemática, se propone el desarrollo de una **plataforma de e-commerce para carnicería**, que permita:

- Mostrar el catálogo de cortes de carne disponibles (con fotos, descripciones, precios y presentaciones).
- Realizar pedidos en línea de forma sencilla.
- Procesar pagos digitales de manera segura.
- Gestionar el domicilio de los pedidos hasta la puerta del cliente.

Con esto, la carnicería busca expandir su base de clientes, modernizar su operación y ofrecer una experiencia de compra más ágil, cómoda y eficiente.

### 1.2 Personas y roles del proyecto

| Nombre | Correo institucional | Foto | Rol |
|---|---|---|---|
| Juan José Montoya | jjmontoya5@eafit.edu.co | <img width="80" height="80" alt="Juan José Montoya" src="https://github.com/user-attachments/assets/60a01101-f682-4fbc-9c0b-a7d8b020674e" /> | Desarrollador |
| Miguel Aguilar | maaguilarg@eafit.edu.co | <img width="80" height="80" alt="Miguel Aguilar" src="https://github.com/user-attachments/assets/81a173a9-dfa0-4070-b965-e5ab998ec90c" /> | Desarrollador |
| Valentina Hidalgo | vhidalgou@eafit.edu.co | <img width="80" height="80" alt="Valentina Hidalgo" src="https://github.com/user-attachments/assets/fe7499dc-726c-4688-9bfa-8b42dfef64b2" /> | Scrum Master |
| Diego Angarita | maaguilarg@eafit.edu.co | <img width="80" height="80" alt="Diego Angarita" src="https://github.com/user-attachments/assets/d2b89407-76f8-4627-bfc5-fc075fa808ba" /> | Desarrollador |
| Juan Miguel Arriola | jmarriolam@eafit.edu.co | <img width="80" height="80" alt="Juan Miguel Arriola" src="https://github.com/user-attachments/assets/55a1a852-67b3-49e4-aa38-cc2a965dc956" /> | UX |
| David Osorio | maaguilarg@eafit.edu.co | <img width="80" height="80" alt="David Osorio" src="https://github.com/user-attachments/assets/b0f415ee-4e02-4a7b-b994-624f19ceaa0d" /> | Analista de Datos e IA |

### 1.3 Público objetivo y contexto

**Tipos de usuario:**

- **Clientes actuales de la carnicería:** personas que ya compran en el local físico y buscan una forma más cómoda de hacer pedidos (sin desplazarse, ahorrando tiempo).
- **Clientes potenciales / nuevos:** personas en la zona de cobertura que no conocían la carnicería o que preferían comprar en supermercados/otras plataformas por comodidad, y que ahora pueden acceder a productos de carnicería especializada desde su celular o computador.

**Sistemas que interactúan con la plataforma:**

- Pasarela de pagos (para procesar transacciones en línea).
- Sistema/servicio de gestión de domicilios (interno o tercerizado, para la entrega de pedidos).
- Panel administrativo interno (para que el personal de la carnicería gestione inventario, pedidos y precios).

### 1.4 Descripción del proceso de interacción

> ⚠️ **Pendiente.** Falta la descripción textual o diagrama de flujo que muestre cómo cada tipo de usuario (cliente, administrador/carnicero) interactúa con el sistema.

### 1.5 Glosario de términos

| Término | Definición |
|---|---|
| Corte de carne | Porción o pieza específica de carne (ej. lomo, costilla, molida), clasificada según su ubicación anatómica y forma de preparación. |
| Carnicería | Establecimiento especializado en la venta de carnes y derivados. |
| E-commerce | Comercio electrónico; venta de productos o servicios a través de internet. |
| Domicilio | Servicio de entrega del pedido en la dirección indicada por el cliente. |
| Pasarela de pagos | Servicio tecnológico que permite procesar pagos electrónicos de forma segura. |
| Catálogo | Listado de productos disponibles para la venta, con su información (precio, descripción, disponibilidad). |
| Carrito de compras | Funcionalidad que permite al cliente seleccionar y acumular productos antes de finalizar la compra. |

---

## 2. Determinación de necesidades

### 2.1 Requisitos Funcionales

**Proceso de elicitación:** los requisitos se obtuvieron mediante **entrevista con el dueño de la carnicería**, realizada durante la semana del 27 de julio al 3 de agosto de 2026. Participaron la Scrum Master (Valentina Hidalgo) y el responsable de UX (Juan Miguel Arriola).

> ⚠️ **Pendiente:** adjuntar evidencia de la entrevista (grabación, fotos o acta escrita).

| Código | Requisito Funcional |
|---|---|
| FR-00 | Catálogo de productos |
| FR-01 | Registro de cliente |
| FR-02 | Inicio de sesión |
| FR-03 | Crear producto |
| FR-04 | Modificar producto |
| FR-05 | Eliminar producto |
| FR-06 | Toma de datos |
| FR-07 | Buscar productos |
| FR-08 | Filtrar productos |
| FR-09 | Cambiar disponibilidad |
| FR-10 | Carrito de compras |
| FR-11 | Sistema de pago |
| FR-12 | Estados del pedido |
| FR-13 | Gestión de promociones |
| FR-14 | Diseño responsive |
| FR-15 | Indicador de zona de cobertura |
| FR-16 | Ficha de producto |
| FR-17 | Botón de pedido rápido por WhatsApp |
| FR-18 | Calificación y reseñas de productos |
| FR-19 | Panel administrativo de gestión de datos |

### 2.2 Análisis de la competencia

> ⚠️ **Pendiente.** Falta documentar mínimo 3 aplicaciones similares, indicando: empresa que la ofrece, costo, y diferenciador frente a la solución propuesta.

---

## 3. User Story Mapping y Backlog del Producto

### 3.1 Story Mapping

> ⚠️ **Pendiente.** Falta realizar el Story Mapping (Miro/Canva) y enlazarlo aquí.

### 3.2 Backlog

🔗 Backlog completo (Historias de Usuario) en GitHub Issues:
[[CarnesEUS-MVP — Issues](https://github.com/Diego-Alejandro-angarita/CarnesEUS-MVP/issues?q=is%3Aissue%20state%3Aopen)](https://github.com/Diego-Alejandro-angarita/CarnesEUS-MVP/issues?q=is%3Aissue%20state%3Aopen)

| Código | Historia de Usuario |
|---|---|
| HU01 | Registro de usuario |
| HU02 | Inicio de sesión |
| HU03 | Recuperación de contraseña |
| HU04 | Actualización de perfil |
| HU05 | Visualizar productos |
| HU06 | Buscar productos |
| HU07 | Ver detalles del producto |
| HU08 | Administrar productos |
| HU09 | Agregar productos al carrito |
| HU10 | Modificar el carrito |
| HU11 | Confirmar compra |
| HU12 | Consultar historial de pedidos |
| HU13 | Realizar pagos |
| HU14 | Consultar el estado del pedido |
| HU15 | Gestionar pedidos |
| HU16 | Actualizar estado del pedido |
| HU17 | Gestionar inventario |
| HU18 | Gestionar usuarios |
| HU19 | Generar reportes |
| HU20 | Gestionar promociones |

> ⚠️ **Pendiente:** agrupar estas 20 historias en épicas (ej. Cuenta y Perfil, Catálogo, Carrito y Checkout, Pedidos y Pagos, Administración) tanto en el Backlog de GitHub como aquí.

---

## 4. Sprint 1 Planning

> ⚠️ **Pendiente.** Para cada historia de usuario asignada al Sprint 1 se debe incluir: lista de tareas, criterios de aceptación, estimación de esfuerzo y responsable.

---

## 5. Diseño de la Arquitectura

### 5.1 Alcance del MVP

**Dentro del alcance:** registro/login, CRUD de productos y disponibilidad, catálogo (búsqueda/filtros/ficha), carrito, checkout con pago, estados del pedido, promociones básicas, zona de cobertura, diseño responsive.

**Fuera de alcance (V2):** reseñas y calificaciones, panel administrativo avanzado, motor de recomendaciones con analítica avanzada.

### 5.2 Dimensiones del sistema y Requisitos No Funcionales

- **Carga esperada:** 50–150 usuarios concurrentes en hora pico · catálogo de 100–500 productos.
- **Rendimiento:** respuesta de páginas < 2s, backend < 800ms · disponibilidad 99%.
- **Seguridad:** tráfico cifrado, contraseñas cifradas, sesiones con expiración, datos de tarjeta nunca almacenados (los maneja el proveedor de pagos), mitigaciones básicas de seguridad web.
- **Usabilidad/Accesibilidad:** diseño mobile-first, buen contraste.
- **Escalabilidad:** arquitectura modular pensada para crecer.

### 5.3 Modelado del dominio

Entidades principales: **Usuario, Dirección, Categoría, Producto, Carrito, ItemCarrito, Pedido, ItemPedido, Pago, Promoción**, con sus relaciones (ver diagrama entidad-relación adjunto).

<img width="600" alt="Diagrama entidad-relación" src="https://github.com/user-attachments/assets/333d3365-2ac0-45b4-b4bd-51d21d19a6e2" />

### 5.4 Descripción de los componentes

- **Frontend web:** SPA responsive con catálogo, carrito, checkout y panel admin embebido por rol.
- **Backend:** monolito modular (auth, catálogo, carrito/pedidos, pagos, notificaciones) — sin microservicios, por tamaño de equipo y plazo.
- **Base de datos:** modelo relacional.
- **Pasarela de pago:** proveedor externo, nunca se almacenan datos de tarjeta.
- **Almacenamiento de imágenes:** servicio externo con distribución acelerada.
- **Analítica:** reportes básicos de ventas; motor de sugerencias más avanzado queda para V2.

### 5.5 Diagrama de componentes del sistema

<img width="500" alt="Diagrama de componentes" src="https://github.com/user-attachments/assets/3d8dc928-5135-414d-a0d1-32f5f7f044b1" />

**Flujo:** Cliente/Administrador → Frontend → Backend → Base de datos + Servicios externos.

**Justificación:** se eligió un monolito modular por su bajo costo operativo frente a microservicios, adecuado para el alcance y el plazo del MVP; los servicios externos quedan desacoplados para poder aislarse más adelante sin tocar el resto del sistema.

---

## 6. Diseño de Interfaces

### 6.1 Prototipo

> ⚠️ **Pendiente.** Falta el prototipo dinámico (mockup interactivo) para las primeras pruebas de aceptación.

### 6.2 Prueba de prototipo

> ⚠️ **Pendiente.** Falta la sesión de pruebas con el usuario e indicar si aceptó el diseño.

---

## 7. Sustentación

> ⚠️ **Pendiente — obligatoria para todos los integrantes.** Checklist de contenidos a cubrir:
> - [ ] Problemática (con cifras/estadísticas).
> - [ ] Solución propuesta y cómo resuelve la problemática.
> - [ ] Arquitectura planteada.
> - [ ] Tecnologías a usar.
> - [ ] Principales funcionalidades.
> - [ ] Prototipos (idealmente interactivos).
> - [ ] Análisis de competencia y ventaja competitiva.
> - [ ] Mostrar el backlog.

</details>

<details>
<summary><b>Deliverable 2: Solution design + Functionality preview</b></summary>

> Contenido pendiente.

</details>

<details>
<summary><b>Deliverable 3: MPV</b></summary>

> Contenido pendiente.

</details>

<details>
<summary><b>Deliverable 4: PMV + Documentation</b></summary>

> Contenido pendiente.

</details>