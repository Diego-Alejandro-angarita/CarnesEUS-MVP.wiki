<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Deliverable 1 - Sprint 0: Definición del Producto y Arquitectura</h1>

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
| Diego Angarita | daangarita@eafit.edu.co | <img width="80" height="80" alt="Diego Angarita" src="https://github.com/user-attachments/assets/d2b89407-76f8-4627-bfc5-fc075fa808ba" /> | Desarrollador |
| Juan Miguel Arriola | jmarriolam@eafit.edu.co | <img width="80" height="80" alt="Juan Miguel Arriola" src="https://github.com/user-attachments/assets/55a1a852-67b3-49e4-aa38-cc2a965dc956" /> | UX |
| David Osorio | dosorio2@eafit.edu.co | <img width="80" height="80" alt="David Osorio" src="https://github.com/user-attachments/assets/b0f415ee-4e02-4a7b-b994-624f19ceaa0d" /> | Analista de Datos e IA |

### 1.3 Público objetivo y contexto

**Tipos de usuario:**

- **Clientes actuales de la carnicería:** personas que ya compran en el local físico y buscan una forma más cómoda de hacer pedidos (sin desplazarse, ahorrando tiempo).
- **Clientes potenciales / nuevos:** personas en la zona de cobertura que no conocían la carnicería o que preferían comprar en supermercados/otras plataformas por comodidad, y que ahora pueden acceder a productos de carnicería especializada desde su celular o computador.

**Sistemas que interactúan con la plataforma:**

- Pasarela de pagos (para procesar transacciones en línea).
- Sistema/servicio de gestión de domicilios (interno o tercerizado, para la entrega de pedidos).
- Panel administrativo interno (para que el personal de la carnicería gestione inventario, pedidos y precios).

<img width="815" height="371" alt="Screenshot 2026-08-04 at 2 27 49 PM" src="https://github.com/user-attachments/assets/3ec91a50-247b-48c3-b677-8cc5b45de4b1" />


### 1.4 Descripción del proceso de interacción

<img width="686" height="1246" alt="image" src="https://github.com/user-attachments/assets/12c6b4cf-2047-45d8-8d9e-ea83abc5d040" />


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

## 2. Determinación de necesidades

### 2.1 Requisitos Funcionales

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

# Análisis de la competencia

| Criterio | La Fazenda | La Carnicerie | Merkarnes |
|----------|------------|---------------|------------|
| **Empresa** | Agropecuaria Aliar S.A. | La Carnicerie SAS | Merkarnes |
| **Funcionalidad** | Venta de carne de cerdo, tienda virtual, recetas, pedidos en línea y distribución nacional. | Venta de carnes premium, compra por categorías, domicilios, pedidos por WhatsApp y pago en línea. | Catálogo de carnes, pedidos en línea, domicilios, pagos digitales y promociones. |
| **Costo** | Acceso gratuito a la plataforma; el cliente solo paga los productos adquiridos. | Acceso gratuito; productos desde aproximadamente **$16.500 COP** según el corte seleccionado. | Acceso gratuito; precios variables según el producto y peso seleccionado. |
| **UX** | Interfaz sencilla y organizada por categorías, con navegación intuitiva. | Diseño moderno, búsqueda rápida y proceso de compra simple. | Plataforma fácil de usar, enfocada en compras rápidas y promociones. |
| **Modelo de negocio** | Venta directa de productos cárnicos y distribución nacional. | Comercio electrónico especializado en carnes premium con servicio a domicilio. | Venta minorista de carnes frescas mediante tienda virtual y domicilios. |
| **Factor diferenciador de nuestro proyecto** | Nuestro sistema incluirá un **dashboard administrativo** con gestión de inventario, proveedores, clientes, pedidos y reportes en tiempo real. | Además de las ventas, ofrecerá **control de inventario, alertas de bajo stock, gestión de empleados y estadísticas de ventas**. | Incorporará **analítica de ventas, pronóstico de demanda, control de vencimientos y gestión integral del negocio**, funcionalidades que van más allá de una tienda en línea. |

## 3. User Story Mapping y Backlog del Producto

### 3.1 Story Mapping

### Usuario
<img width="988" height="603" alt="Screenshot 2026-08-04 at 2 09 13 PM" src="https://github.com/user-attachments/assets/ac3d288e-6b02-488a-a6cf-0e86d99c3e43" />

### Administrador
<img width="524" height="612" alt="Screenshot 2026-08-04 at 2 04 03 PM" src="https://github.com/user-attachments/assets/8049396b-6b3a-4d19-80fe-fa4cd46cc644" />

### 3.2 Backlog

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

## 4. Sprint 1 Planning

## 4. Sprint 1 Planning

| Historia de Usuario | Tareas | Criterios de aceptación | Estimación | Responsable |
|---|---|---|---|---|
| **FR-01 – Registro de cliente** | - Formulario de registro<br>- Endpoint con validaciones<br>- Cifrado de contraseña | - Registro exitoso con datos válidos<br>- Error si el correo ya existe | 5 pts | Juan José Montoya |
| **FR-02 – Inicio de sesión** | - Formulario de login<br>- Endpoint de autenticación<br>- Manejo de sesión | - Acceso con credenciales correctas<br>- Error genérico si son incorrectas | 3 pts | Miguel Aguilar |
| **FR-00 – Catálogo de productos** | - Vista de catálogo<br>- Endpoint de listado paginado | - Se listan productos con foto, precio y disponibilidad | 5 pts | Diego Angarita |
| **FR-07 – Buscar productos / FR-08 – Filtrar productos** | - Barra de búsqueda<br>- Filtros por categoría/precio<br>- Endpoint de búsqueda/filtrado | - Resultados relevantes al buscar<br>- Mensaje si no hay coincidencias | 5 pts | Miguel Aguilar |
| **FR-16 – Ficha de producto** | - Vista de detalle<br>- Endpoint de detalle por ID | - Se muestra info completa (fotos, precio, descripción, presentaciones) | 2 pts | Juan José Montoya |
| **FR-03 – Crear producto / FR-04 – Modificar producto / FR-05 – Eliminar producto / FR-09 – Cambiar disponibilidad** | - CRUD de productos en panel admin<br>- Validaciones de campos<br>- Toggle de disponibilidad | - Un admin puede crear, editar y eliminar productos<br>- Un producto no disponible no se puede agregar al carrito | 8 pts | Diego Angarita |
| **FR-10 – Carrito de compras** | - Agregar/quitar productos<br>- Cálculo de subtotal | - El usuario puede agregar y quitar productos<br>- El total se actualiza correctamente | 5 pts | Juan José Montoya |
| **FR-14 – Diseño responsive** | - Adaptar catálogo, login y ficha de producto a mobile/tablet/desktop | - La interfaz se visualiza correctamente en los tres tamaños de pantalla | 3 pts | Juan Miguel Arriola |

**Total del sprint:** 36 puntos

## 5. Diseño de la Arquitectura

### 5.1 Alcance del MVP

**Dentro del alcance:** registro/login, CRUD de productos y disponibilidad, catálogo (búsqueda/filtros/ficha), carrito, checkout con pago, estados del pedido, promociones básicas, zona de cobertura, diseño responsive.

**Fuera de alcance (V2):** reseñas y calificaciones, panel administrativo avanzado, motor de recomendaciones con analítica avanzada.

### 5.2 Dimensiones del sistema y Requisitos No Funcionales

- 50–150 usuarios concurrentes en hora pico · catálogo de 100–500 productos
- Respuesta: páginas <2s, backend <800ms · disponibilidad 99%
- Seguridad: tráfico cifrado, contraseñas cifradas, sesiones con expiración, datos de tarjeta nunca almacenados (los maneja el proveedor de pagos), mitigaciones básicas de seguridad web
- Mobile-first, buen contraste · arquitectura modular pensada para crecer

### 5.3 Modelado del dominio

Usuario, Dirección, Categoría, Producto, Carrito, ItemCarrito, Pedido, ItemPedido, Pago, Promoción — con sus relaciones (ver diagrama entidad-relación adjunto).

<img width="600" alt="Diagrama entidad-relación" src="https://github.com/user-attachments/assets/333d3365-2ac0-45b4-b4bd-51d21d19a6e2" />

### 5.4 Componentes del sistema

- Frontend web: SPA responsive con catálogo, carrito, checkout y panel admin embebido por rol
- Backend: monolito modular (auth, catálogo, carrito/pedidos, pagos, notificaciones) — sin microservicios, por tamaño de equipo y plazo
- Base de datos: modelo relacional
- Pasarela de pago: proveedor externo, nunca se almacenan datos de tarjeta
- Almacenamiento de imágenes: servicio externo con distribución acelerada
- Analítica: reportes básicos de ventas; motor de sugerencias más avanzado queda para V2

### 5.5 Diagrama de componentes

<img width="500" alt="Diagrama de componentes" src="https://github.com/user-attachments/assets/3d8dc928-5135-414d-a0d1-32f5f7f044b1" />

Cliente/Administrador → Frontend → Backend → Base de datos + Servicios externos (ver diagrama adjunto).

Justificación: monolito modular por su bajo costo operativo frente a microservicios, adecuado para el alcance y el plazo del MVP; los servicios externos quedan desacoplados para poder aislarse más adelante sin tocar el resto del sistema.

## 6. Diseño de Interfaces

### 6.1 Prototipo

Lo primero que verá el usuario al entrar en la aplicación será una página de log in.

<img width="951" height="1126" alt="Pantalla de login" src="https://github.com/user-attachments/assets/f84eb317-1cac-439f-841d-00e1df2a8eaf" />

Al iniciar sesión (o crear una cuenta en el caso de que no tenga una), el usuario será redirigido a la página de la tienda.

<img width="1054" height="971" alt="Pantalla de tienda 1" src="https://github.com/user-attachments/assets/ffa2ff53-e9ae-49b9-a253-ec084c2de4db" />
<img width="1041" height="807" alt="Pantalla de tienda 2" src="https://github.com/user-attachments/assets/75790dd4-85a1-4ba6-ba3e-34fe87402e15" />
<img width="1021" height="982" alt="Pantalla de tienda 3" src="https://github.com/user-attachments/assets/e77cd300-4c15-426b-8723-54df84b33743" />
