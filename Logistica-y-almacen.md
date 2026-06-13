# Logistica y almacen

## ¿Para qué sirve?

El módulo de logística y almacén permite controlar productos, stock, insumos, proveedores, zonas de reparto y entregas.

Sirve para:

- Revisar stock de productos.
- Revisar stock de insumos.
- Registrar movimientos de almacén.
- Controlar productos con bajo stock.
- Revisar proveedores.
- Revisar zonas de delivery.
- Supervisar pedidos pendientes de entrega.
- Apoyar producción y ventas.

---

## Usuarios que deben probar este módulo

| Usuario | Rol | Objetivo de prueba |
|---|---|---|
| admin_demo | ADMIN | Validar acceso completo |
| super_demo | SUPERVISOR | Supervisar stock y entregas |
| logistics_demo | ROLE_LOGISTICS | Validar rol moderno de logística |
| oper_demo | OPERARIO | Ver operación básica |
| production_demo | ROLE_PRODUCTION | Validar conexión con producción |
| gerencia_demo | ADMIN_PRINC | Revisar indicadores generales |

---

## Rutas o pantallas relacionadas

| Pantalla | Ruta probable | Uso |
|---|---|---|
| Productos | /admin/products | Gestión de productos |
| Stock de productos | /warehouse/products-stock | Control de stock |
| Movimientos de productos | /warehouse/product-movements | Entradas y salidas |
| Insumos | /admin/supplies | Gestión de insumos |
| Stock de insumos | /warehouse/supplies-stock | Control de insumos |
| Movimientos de insumos | /warehouse/supply-movements | Entradas y salidas |
| Proveedores | /admin/suppliers | Gestión de proveedores |
| Zonas de delivery | /admin/delivery-zones | Configuración de reparto |
| Delivery diario | /delivery/daily | Seguimiento de entregas |

Nota: las rutas deben confirmarse durante la prueba real en navegador.

---

## Acciones principales

| Acción | Quién debería poder hacerla | Resultado esperado |
|---|---|---|
| Ver stock de productos | logistics_demo, super_demo, admin_demo | Stock visible |
| Ver stock de insumos | logistics_demo, production_demo, admin_demo | Stock visible |
| Registrar movimiento | logistics_demo, admin_demo | Stock actualizado |
| Ver productos bajo stock | logistics_demo, super_demo | Alertas visibles |
| Crear proveedor | logistics_demo, admin_demo | Proveedor guardado |
| Editar proveedor | logistics_demo, admin_demo | Proveedor actualizado |
| Revisar delivery | logistics_demo, super_demo, oper_demo | Entregas visibles |
| Configurar zonas | logistics_demo, admin_demo | Zonas guardadas |

---

## Flujo de prueba 1: revisar stock de productos

Usuario recomendado:

- logistics_demo
- super_demo

Pasos:

1. Iniciar sesión.
2. Entrar a stock de productos.
3. Revisar lista de productos.
4. Identificar productos con stock bajo.
5. Abrir detalle o movimientos si existe.
6. Comparar stock con ventas recientes.

Resultado esperado:

- La página carga correctamente.
- El stock se muestra claro.
- Los productos con bajo stock se identifican rápido.
- El stock coincide con ventas y movimientos.

| Punto | Estado | Observación |
|---|---|---|
| Página carga correctamente | Pendiente | |
| Stock visible | Pendiente | |
| Bajo stock identificado | Pendiente | |
| Datos coherentes | Pendiente | |

---

## Flujo de prueba 2: registrar movimiento de almacén

Usuario recomendado:

- logistics_demo

Pasos:

1. Entrar a movimientos de productos.
2. Registrar una entrada o salida.
3. Seleccionar producto.
4. Indicar cantidad.
5. Guardar.
6. Volver a stock de productos.
7. Revisar si el stock cambió.

Resultado esperado:

- El movimiento se guarda.
- El stock se actualiza correctamente.
- El historial queda registrado.
- No permite cantidades inválidas.

| Punto | Estado | Observación |
|---|---|---|
| Movimiento guarda correctamente | Pendiente | |
| Stock se actualiza | Pendiente | |
| Historial visible | Pendiente | |
| Valida cantidades | Pendiente | |

---

## Flujo de prueba 3: proveedores

Usuario recomendado:

- logistics_demo
- admin_demo

Pasos:

1. Entrar a Proveedores.
2. Crear proveedor nuevo.
3. Completar datos básicos.
4. Guardar.
5. Buscar proveedor.
6. Editar datos.
7. Revisar si queda actualizado.

Resultado esperado:

- El proveedor se guarda correctamente.
- Se puede buscar.
- Se puede editar.
- La información queda disponible para compras o reposición.

| Punto | Estado | Observación |
|---|---|---|
| Formulario carga correctamente | Pendiente | |
| Proveedor guarda | Pendiente | |
| Búsqueda funciona | Pendiente | |
| Edición funciona | Pendiente | |

---

## Flujo de prueba 4: delivery y zonas

Usuario recomendado:

- logistics_demo
- super_demo
- oper_demo

Pasos:

1. Entrar a zonas de delivery.
2. Revisar zonas registradas.
3. Crear o editar zona si corresponde.
4. Entrar a delivery diario.
5. Revisar pedidos pendientes.
6. Cambiar estado de entrega si existe.
7. Revisar si el pedido queda actualizado.

Resultado esperado:

- Las zonas de delivery se muestran correctamente.
- Los pedidos pendientes aparecen.
- El estado de entrega se actualiza.
- Operario solo ve lo necesario.

| Punto | Estado | Observación |
|---|---|---|
| Zonas cargan correctamente | Pendiente | |
| Delivery diario carga | Pendiente | |
| Pedidos pendientes visibles | Pendiente | |
| Estado de entrega actualiza | Pendiente | |

---

## Flujo de prueba 5: insumos

Usuario recomendado:

- logistics_demo
- production_demo

Pasos:

1. Entrar a insumos.
2. Revisar lista de insumos.
3. Entrar a stock de insumos.
4. Registrar movimiento si corresponde.
5. Revisar impacto en producción.

Resultado esperado:

- Los insumos se muestran correctamente.
- El stock de insumos es claro.
- Producción puede revisar disponibilidad.
- Logística puede controlar reposición.

| Punto | Estado | Observación |
|---|---|---|
| Insumos visibles | Pendiente | |
| Stock de insumos visible | Pendiente | |
| Movimiento funciona | Pendiente | |
| Producción ve disponibilidad | Pendiente | |

---

## Validación de permisos

| Usuario | Debe acceder | No debe acceder |
|---|---|---|
| logistics_demo | Stock, proveedores, delivery, movimientos | Roles y configuración crítica |
| super_demo | Supervisar stock y entregas | Cambiar roles |
| oper_demo | Ver operación básica y pedidos | Movimientos críticos si no corresponde |
| production_demo | Ver insumos necesarios | Finanzas sensibles |
| conta_demo | Ver impacto financiero si corresponde | Administrar stock operativo |
| readonly_demo | Consultar si está permitido | Crear, editar o borrar movimientos |

---

## Capturas necesarias

Guardar capturas en:

- ~/Projects/eco-agua-workspace/screenshots/logistica/

Capturas sugeridas:

| Archivo | Pantalla |
|---|---|
| logistica-01-stock-productos.png | Stock de productos |
| logistica-02-movimientos-productos.png | Movimientos de productos |
| logistica-03-stock-insumos.png | Stock de insumos |
| logistica-04-proveedores.png | Proveedores |
| logistica-05-zonas-delivery.png | Zonas de delivery |
| logistica-06-delivery-diario.png | Delivery diario |

Para agregar una imagen al Wiki:

![Stock de productos](images/logistica-01-stock-productos.png)

---

## Problemas encontrados

| Fecha | Usuario | Problema | Estado | Observación |
|---|---|---|---|---|
| Pendiente | - | Completar durante pruebas | Pendiente | |

---

## Mejoras posibles

| Prioridad | Mejora | Motivo |
|---|---|---|
| Alta | Alertas claras de bajo stock | Evita quedarse sin productos |
| Alta | Historial de movimientos más visible | Ayuda a auditar entradas y salidas |
| Alta | Mejorar flujo de delivery diario | Facilita reparto |
| Media | Mapa o agrupación por zonas | Ayuda a organizar rutas |
| Media | Reporte de productos más movidos | Apoya compras y producción |
| Media | Control de insumos por producción | Mejora planificación |

