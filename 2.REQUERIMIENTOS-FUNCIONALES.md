

---

## 1. Gestión de Productos

- **RF1.** El sistema debe permitir registrar nuevos productos con información detallada, incluyendo: nombre, código, descripción, precio, cantidad en stock, categoría y proveedor asociado.  
- **RF2.** El sistema debe permitir editar, eliminar y consultar la información de los productos registrados en el inventario.  
- **RF3.** El sistema debe mostrar en tiempo real la cantidad disponible de cada producto, reflejando automáticamente los cambios tras las entradas o salidas.  
- **RF4.** El sistema debe permitir clasificar los productos por categorías (por ejemplo: electrónicos, alimentos, ropa, etc.) para facilitar su organización y búsqueda.  
- **RF5.** El sistema debe actualizar automáticamente las existencias de cada producto al registrar operaciones de entrada o salida de inventario.  

---

## 2. Control de Inventario

- **RF6.** El sistema debe permitir registrar **entradas de productos**, ya sea por compras, devoluciones de clientes o ajustes manuales autorizados.  
- **RF7.** El sistema debe permitir registrar **salidas de productos**, como ventas, traslados a otras sucursales o devoluciones a proveedores.  
- **RF8.** El sistema debe permitir generar reportes de inventario con filtros por **fecha, categoría, proveedor o tipo de movimiento**.  
- **RF9.** El sistema debe generar **alertas automáticas** cuando la cantidad disponible de un producto se encuentre por debajo del nivel mínimo de stock definido.  
- **RF10.** El sistema debe permitir **buscar y filtrar productos** por nombre, código, categoría o proveedor para una consulta rápida y eficiente.

---

## 3. Gestión de Proveedores

- **RF11.** El sistema debe permitir registrar, editar, consultar y eliminar la información de los proveedores (nombre, NIT, teléfono, dirección, correo electrónico, entre otros datos relevantes).  
- **RF12.** El sistema debe permitir **asociar productos** con sus proveedores correspondientes para facilitar la trazabilidad de compras.  
- **RF13.** El sistema debe permitir **consultar el historial de compras** o transacciones realizadas con cada proveedor, incluyendo fechas, productos y cantidades.

---

## 4. Usuarios y Seguridad

- **RF14.** El sistema debe permitir **crear y gestionar usuarios** con diferentes roles, tales como: auxiliar de bodega, jefe de bodega y supervisor, cada uno con distintos niveles de permisos y accesos.  
- **RF15.** El sistema debe requerir un **inicio de sesión** mediante usuario y contraseña válidos para acceder a las funcionalidades internas.  
- **RF16.** El sistema debe registrar en un **log de auditoría** todas las acciones relevantes de los usuarios (creación, modificación o eliminación de productos, proveedores o movimientos).  

---

## 5. Reportes y Exportación

- **RF17.** El sistema debe permitir **generar reportes** de inventario y movimientos en formatos **PDF y Excel**, listos para impresión o descarga.  
- **RF18.** El sistema debe permitir **visualizar gráficos estadísticos** y reportes visuales sobre el estado del inventario, tales como:
  - Productos más vendidos o con mayor rotación.  
  - Productos con stock más bajo o próximos a agotarse.  
  - Movimientos totales (entradas y salidas) por período de tiempo.

---

## 6. Notificaciones y Configuración 

- **RF19.** El sistema debe permitir configurar los niveles de **stock mínimo y máximo** para cada producto.  
- **RF20.** El sistema debe enviar **notificaciones automáticas** (en pantalla o correo) cuando se detecten productos por debajo del stock mínimo.  
- **RF21.** El sistema debe permitir **personalizar parámetros generales**, como categorías, tipos de movimientos y roles de usuario.  

---
