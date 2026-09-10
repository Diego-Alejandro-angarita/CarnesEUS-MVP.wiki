# Sección 1. Descripción del Negocio

##  Descripción del Negocio

CarnesEUS es una carnicería tradicional que hoy vende únicamente en tienda física. Esto limita su alcance de clientes: la gente tiene que desplazarse hasta el local, no conoce los cortes disponibles ni sus precios de antemano, y no existen opciones de pago digital ni de entrega a domicilio. CarnesEUS-MVP es la plataforma de e-commerce que resuelve esta problemática mediante un catálogo con fotos, descripciones y precios, pedidos en línea, pago digital seguro y gestión de domicilios.

## Misión y Visión

Misión: Modernizar la experiencia de compra de carnicería tradicional, dándole a los clientes un canal digital simple y confiable para consultar el catálogo, comprar y recibir sus pedidos en casa, sin sacrificar la calidad y confianza del negocio de barrio.

Visión: Convertirnos en la plataforma de referencia para que carnicerías independientes compitan digitalmente frente a supermercados y cadenas, con una arquitectura pensada para escalar a más locales.

# Sección 2. Análisis del Mercado

## Investigación de mercado

Se analizaron tres competidores directos del sector:

La Fazenda (Agropecuaria Aliar S.A.): tienda virtual, recetas, distribución nacional, acceso gratuito. Su fortaleza es la escala de producción y distribución que le da su respaldo corporativo. Su debilidad es que, al operar a nivel masivo, pierde el trato cercano y la especialización de una carnicería de barrio.

La Carnicerie SAS: carnes premium, pedidos por WhatsApp, pago en línea, productos desde $16.500 COP. Su fortaleza es un posicionamiento premium claro con diseño moderno y búsqueda rápida. Su debilidad es que el precio de entrada limita su mercado a un segmento de mayor poder adquisitivo, y no ofrece herramientas de gestión operativa para el negocio.
Merkarnes: catálogo, domicilios, pagos digitales, promociones. Su fortaleza es la amplitud de catálogo y el enfoque en compras rápidas. Su debilidad es que no tiene un factor de especialización claro frente a los otros dos.

Ninguno de los tres combina especialización de carnicería con un panel de gestión operativa robusto (inventario, alertas de stock, reportes en tiempo real). Ese es el espacio que ocupa nuestra propuesta.

##  Segmentación del Mercado

Clientes actuales: ya compran en el local físico y buscan comodidad, evitando el desplazamiento y ahorrando tiempo.
Clientes potenciales: están dentro de la zona de cobertura pero no conocían el negocio, o preferían supermercados y otras plataformas por conveniencia. Con la plataforma pueden acceder a carnicería especializada desde el celular o el computador.

##  Clientes Objetivo

El comprador de carnicería especializada valora la calidad y variedad de los cortes, pero hoy elige el supermercado por conveniencia, no porque el producto sea mejor. La plataforma ataca directamente esa fricción de conveniencia sin pedirle al cliente que sacrifique calidad. Por eso los requisitos no funcionales priorizan diseño mobile-first, tiempos de respuesta bajos y un botón de pedido rápido por WhatsApp: el cliente objetivo decide rápido y desde el celular.

# Sección 3. Producto o Servicio

## Descripción del Producto/Servicio

La plataforma es una SPA responsive que incluye:

Catálogo de cortes con fotos, descripción, precio y disponibilidad, con búsqueda y filtros.
Registro/login, carrito de compras y checkout con pasarela de pago externa (los datos de tarjeta nunca se almacenan en la plataforma).
Estados del pedido, indicador de zona de cobertura y promociones básicas.
Panel administrativo embebido por rol para que el personal gestione inventario, precios y pedidos.
Backend como monolito modular (auth, catálogo, carrito/pedidos, pagos, notificaciones), decisión tomada por el tamaño del equipo y el plazo del proyecto.

Esta solución elimina el desplazamiento obligatorio, da visibilidad de precios y cortes antes de comprar, y habilita pago y domicilio digital: los mismos puntos identificados como barrera para el negocio.

##  Propuesta de Valor

Frente a la competencia, el diferenciador no está en el catálogo ni en el domicilio, funcionalidades que ya ofrecen los tres competidores analizados, sino en la capa de gestión para el negocio: dashboard administrativo con inventario, pedidos y reportes en tiempo real, alertas de bajo stock, y espacio reservado para analítica de ventas y pronóstico de demanda en una segunda versión.

Para el cliente final, el beneficio es comprar carne de carnicería especializada con la misma comodidad de un supermercado, sin perder la calidad del negocio de barrio. Para el dueño del negocio, la plataforma no es solo un canal de venta adicional: es control operativo real sobre inventario y pedidos.