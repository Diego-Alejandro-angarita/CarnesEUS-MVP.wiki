# Pruebas Funcionales Manuales - Sprint 1

## Objetivo

Validar manualmente las funcionalidades implementadas durante el Sprint 1, verificando que el comportamiento del sistema corresponda con los requisitos funcionales definidos.

Cada caso de prueba contiene:

- Precondiciones.
- Pasos de ejecución.
- Resultado esperado.
- Resultado obtenido.
- Evidencia.

---

## CP-FR02-01 - Inicio de sesión con credenciales válidas

**Precondición:**  
Existe un usuario registrado en el sistema.

**Pasos:**
1. Abrir la pantalla de inicio de sesión.
2. Ingresar un correo registrado.
3. Ingresar la contraseña correcta.
4. Presionar "Iniciar sesión".

**Resultado esperado:**  
El sistema autentica al usuario y permite el acceso.

**Resultado obtenido:**  
El sistema autenticó correctamente al usuario.

**Evidencia:**  
<img width="1512" height="854" alt="Image" src="https://github.com/user-attachments/assets/622b2567-d741-4fd1-bc43-a41a960941ef" />

<img width="1512" height="857" alt="Image" src="https://github.com/user-attachments/assets/d2210ecf-5478-442a-9fc3-0e6bc38b61a7" />

<img width="1512" height="856" alt="Image" src="https://github.com/user-attachments/assets/e3177297-5c78-4bf6-8904-75c9007634f5" />

---

## CP-FR02-02 - Inicio de sesión con contraseña incorrecta

**Precondición:**  
Existe un usuario registrado en el sistema.

**Pasos:**
1. Abrir la pantalla de inicio de sesión.
2. Ingresar un correo registrado.
3. Ingresar una contraseña incorrecta.
4. Presionar "Iniciar sesión".

**Resultado esperado:**  
El sistema rechaza las credenciales y no permite el acceso.

**Resultado obtenido:**  
El sistema no permitió iniciar sesión.

**Evidencia:**  
<img width="1512" height="852" alt="Image" src="https://github.com/user-attachments/assets/ae0df3f0-76c2-45bb-8e30-37b2d93b51c4" />

---

## CP-FR03 - Crear producto con datos válidos

**Precondición:**  
Usuario administrador autenticado.

**Pasos:**
1. Ingresar a Administración de Django.
2. Ir a Catálogo > Productos.
3. Seleccionar "Añadir producto".
4. Completar categoría, nombre, slug, descripción, presentación, precio y disponibilidad.
5. Presionar "Grabar".
6. Verificar que el producto aparezca registrado.

**Resultado esperado:**  
El sistema crea correctamente el producto.

**Resultado obtenido:**  
El producto fue creado correctamente.

**Evidencia:**  
<img width="1512" height="857" alt="Image" src="https://github.com/user-attachments/assets/d0f796ec-eb9a-4fec-a851-6079a444e0d6" />

<img width="1512" height="860" alt="Image" src="https://github.com/user-attachments/assets/4d7f5aec-00b1-4b68-beba-cfdd0aae3d0f" />

---

## CP-FR04 - Modificar producto existente

**Precondición:**  
Existe un producto registrado y el usuario administrador está autenticado.

**Pasos:**
1. Ingresar a Administración de Django.
2. Ir a Catálogo > Productos.
3. Seleccionar un producto existente.
4. Modificar nombre, categoría, descripción y precio.
5. Presionar "Grabar".
6. Volver a abrir el producto.
7. Verificar que los cambios permanezcan guardados.

**Resultado esperado:**  
El sistema guarda correctamente los cambios realizados al producto.

**Resultado obtenido:**  
El sistema guardó correctamente las modificaciones realizadas.

**Evidencia:**  
<img width="906" height="127" alt="Image" src="https://github.com/user-attachments/assets/a4856b9d-4360-4914-a0d4-ebd514a84052" />

<img width="1512" height="617" alt="Image" src="https://github.com/user-attachments/assets/10f0f85b-f6b4-4600-8e19-2dc0c84e8e85" />

---

## CP-FR05 - Eliminar producto

**Precondición:**  
Existe un producto registrado y el usuario administrador está autenticado.

**Pasos:**
1. Ingresar a Administración de Django.
2. Ir a Catálogo > Productos.
3. Seleccionar un producto existente.
4. Presionar "Eliminar".
5. Confirmar la eliminación.
6. Verificar que el producto ya no aparezca en la lista.

**Resultado esperado:**  
El sistema elimina correctamente el producto seleccionado.

**Resultado obtenido:**  
El producto fue eliminado correctamente.

**Observación:**  
El requisito menciona que el producto debe poder eliminarse únicamente si no tiene pedidos pendientes asociados. Sin embargo, durante este caso de prueba no se verificó la relación del producto con pedidos pendientes, ya que desde la interfaz probada no se evidenció dicha asociación.

**Evidencia:**  

---

## CP-FR07 - Buscar producto existente

**Precondición:**  
Existe al menos un producto registrado en el catálogo.

**Pasos:**
1. Abrir el catálogo de productos.
2. Ubicar el campo de búsqueda.
3. Ingresar el nombre de un producto existente.
4. Revisar los resultados mostrados.

**Resultado esperado:**  
El sistema muestra los productos cuyo nombre coincide con la búsqueda realizada.

**Resultado obtenido:**  
El sistema mostró correctamente el producto buscado.

**Evidencia:**  
<img width="1512" height="854" alt="Image" src="https://github.com/user-attachments/assets/39397a68-6545-4dd4-9095-296d3958b8f5" />

<img width="1510" height="860" alt="Image" src="https://github.com/user-attachments/assets/f78a6f7c-469b-4115-a1b4-f6b3c3d30d78" />

<img width="1512" height="859" alt="Image" src="https://github.com/user-attachments/assets/a81f692e-3a4a-4827-b486-f24c5025dea6" />

---

## CP-FR00 - Visualizar catálogo de productos

**Precondición:**  
Existen productos registrados en el sistema.

**Pasos:**
1. Abrir la aplicación.
2. Ingresar al catálogo de productos.
3. Revisar los productos mostrados.

**Resultado esperado:**  
El sistema muestra el catálogo con los productos registrados.

**Resultado obtenido:**  
El catálogo se mostró correctamente con los productos disponibles.

**Evidencia:**  

<img width="1512" height="862" alt="Image" src="https://github.com/user-attachments/assets/135f2e96-67d5-4853-86d8-32a955be7b4c" />

---

## CP-FR08 - Filtrar productos por categoría

**Precondición:**  
Existen productos registrados en diferentes categorías.

**Pasos:**
1. Abrir el catálogo de productos.
2. Seleccionar una categoría en los filtros.
3. Revisar los productos mostrados.
4. Cambiar a otra categoría.
5. Revisar nuevamente los resultados.
6. Quitar el filtro o seleccionar "Todos".

**Resultado esperado:**  
El sistema muestra únicamente los productos correspondientes al filtro seleccionado y actualiza los resultados al cambiarlo.

**Resultado obtenido:**  
El sistema filtró correctamente los productos según la categoría seleccionada.

**Evidencia:**  
<img width="1512" height="857" alt="Image" src="https://github.com/user-attachments/assets/1f5dfc74-1a06-4e9f-b10d-2faca13d4559" />

<img width="1512" height="858" alt="Image" src="https://github.com/user-attachments/assets/e542d7c5-7bc6-4832-b299-e9ee97e33551" />

<img width="1511" height="854" alt="Image" src="https://github.com/user-attachments/assets/07534067-1d0b-4e71-bfc5-1986df9dbf17" />

---

## CP-FR09 - Cambiar disponibilidad de un producto

**Precondición:**  
Existe un producto registrado y el usuario administrador está autenticado.

**Pasos:**
1. Ingresar a Administración de Django.
2. Ir a Catálogo > Productos.
3. Seleccionar un producto disponible.
4. Desmarcar la opción "Disponible".
5. Guardar los cambios.
6. Verificar el comportamiento del producto en la aplicación.
7. Volver a marcar el producto como disponible.
8. Guardar los cambios.
9. Verificar nuevamente su comportamiento.

**Resultado esperado:**  
El sistema actualiza correctamente la disponibilidad del producto y refleja el cambio en la aplicación.

**Resultado obtenido:**  
El cambio de disponibilidad se reflejó correctamente en el sistema.

**Evidencia:**  
<img width="1512" height="854" alt="Image" src="https://github.com/user-attachments/assets/119cf0c7-10e8-4d13-9b42-98d3e2b42e4d" />

<img width="1512" height="855" alt="Image" src="https://github.com/user-attachments/assets/a18441df-0efd-43a7-939e-4175732815ec" />

---

## CP-FR10 - Validar funciones principales del carrito de compras

**Precondición:**  
Existen productos disponibles y no disponibles en el catálogo.

**Pasos:**
1. Abrir el catálogo de productos.
2. Seleccionar un producto disponible.
3. Presionar "Agregar al carrito".
4. Abrir el carrito y verificar que el producto aparezca.
5. Verificar que el sistema muestre el costo total del carrito.
6. Eliminar el producto del carrito.
7. Verificar que el producto desaparezca y que el total se actualice.
8. Regresar al catálogo.
9. Seleccionar un producto marcado como no disponible.
10. Intentar agregarlo al carrito.

**Resultado esperado:**  
- El sistema permite agregar productos disponibles al carrito.
- El producto agregado aparece correctamente en el carrito.
- El sistema muestra correctamente el costo total.
- El sistema permite eliminar productos del carrito.
- El total se actualiza correctamente después de eliminar productos.
- El sistema no permite agregar productos marcados como no disponibles.

**Resultado obtenido:**  
El sistema permitió agregar correctamente productos disponibles al carrito.  
El producto agregado se mostró correctamente dentro del carrito.  
El costo total se calculó y mostró correctamente.  
El sistema permitió eliminar el producto del carrito y actualizó el total de forma adecuada.  
Los productos marcados como no disponibles no pudieron agregarse al carrito.

**Evidencia:**  
<img width="1512" height="855" alt="Image" src="https://github.com/user-attachments/assets/97b8a2ac-6f70-415c-a069-ac7aa0aa3518" />

<img width="1512" height="859" alt="Image" src="https://github.com/user-attachments/assets/39f9b8ad-1156-4c9b-aaa9-1f9e818863c1" />

<img width="1512" height="851" alt="Image" src="https://github.com/user-attachments/assets/c725c3d8-1964-492a-854e-ab6ca22d2afa" />

<img width="1512" height="854" alt="Image" src="https://github.com/user-attachments/assets/36f8b401-cbb8-4f6b-8c04-e7f9edd043ef" />

---

## CP-FR14 - Verificar diseño responsive

**Precondición:**  
La aplicación se encuentra disponible y accesible desde el navegador.

**Pasos:**
1. Abrir la aplicación en resolución de escritorio.
2. Verificar la correcta visualización de la interfaz.
3. Cambiar la resolución a formato tablet.
4. Verificar la distribución y funcionamiento de los elementos.
5. Cambiar la resolución a formato móvil.
6. Probar específicamente una resolución de iPhone.
7. Verificar textos, botones, menús, imágenes y tarjetas de productos.

**Resultado esperado:**  
La interfaz debe adaptarse correctamente a resoluciones de escritorio, tablet y móvil, manteniendo la legibilidad, distribución y funcionalidad de sus elementos.

**Resultado obtenido:**  
La aplicación se adaptó correctamente a las diferentes resoluciones probadas. En la visualización de iPhone, el fondo no se muestra completamente, presentando un detalle visual en la distribución. Sin embargo, este comportamiento no afecta de forma significativa la interacción con la aplicación ni impide el uso de sus funcionalidades principales.

**Observación:**  
Se detectó un inconveniente visual menor en dispositivos iPhone relacionado con la visualización completa del fondo. La navegación, los botones y las funcionalidades principales continúan siendo utilizables.

**Evidencia:**  
<img width="960" height="829" alt="Image" src="https://github.com/user-attachments/assets/fcedb4b2-16ac-47aa-a503-d0fa34568627" />

<img width="955" height="828" alt="Image" src="https://github.com/user-attachments/assets/f819d65e-9756-4a72-ba43-bb4df79d4a4a" />

<img width="1512" height="982" alt="Image" src="https://github.com/user-attachments/assets/623b19f4-06d6-4e2f-8350-11c99f95ab8b" />

---

# Conclusión

Las pruebas funcionales manuales realizadas durante el Sprint 1 evidencian que la mayoría de las funcionalidades implementadas cumplen con el comportamiento esperado.

En **FR 05 - Eliminar producto** queda pendiente validar específicamente el comportamiento cuando un producto tiene pedidos pendientes asociados.

En **FR 14 - Diseño responsive** se identificó un inconveniente visual menor en dispositivos iPhone, donde el fondo no se visualiza completamente, aunque esto no afecta significativamente la interacción ni las funcionalidades principales de la aplicación.