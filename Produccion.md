# Produccion

## ¿Para qué sirve?

El módulo de producción permite planificar y controlar la elaboración de productos, el uso de insumos y el avance de órdenes de producción.

Sirve para:

- Crear órdenes de producción.
- Revisar productos a producir.
- Controlar insumos necesarios.
- Cambiar estados de producción.
- Revisar impacto en stock.
- Detectar necesidades de reposición.
- Conectar producción con logística y ventas.

---

## Usuarios que deben probar este módulo

| Usuario | Rol | Objetivo de prueba |
|---|---|---|
| admin_demo | ADMIN | Validar acceso completo |
| production_demo | ROLE_PRODUCTION | Validar operación de producción |
| logistics_demo | ROLE_LOGISTICS | Validar conexión con insumos y stock |
| super_demo | SUPERVISOR | Supervisar producción |
| gerencia_demo | ADMIN_PRINC | Revisar resumen e impacto |
| readonly_demo | ROLE_READONLY | Validar consulta sin edición |

---

## Rutas o pantallas relacionadas

| Pantalla | Ruta probable | Uso |
|---|---|---|
| Producción | /production | Lista de órdenes |
| Nueva orden | /production/new | Crear orden de producción |
| Detalle de orden | /production/{id} | Revisar detalle |
| Editar orden | /production/{id}/edit | Modificar orden |
| Stock de insumos | /warehouse/supplies-stock | Revisar disponibilidad |
| Stock de productos | /warehouse/products-stock | Revisar producto terminado |
| Insumos | /admin/supplies | Gestión de insumos |
| Productos | /admin/products | Gestión de productos |

Nota: las rutas deben confirmarse durante la prueba real en navegador.

---

## Acciones principales

| Acción | Quién debería poder hacerla | Resultado esperado |
|---|---|---|
| Ver órdenes de producción | production_demo, super_demo, gerencia_demo | Lista visible |
| Crear orden | production_demo, admin_demo | Orden guardada |
| Editar orden | production_demo, admin_demo | Orden actualizada |
| Ver detalle | production_demo, logistics_demo, super_demo | Detalle visible |
| Revisar insumos | production_demo, logistics_demo | Insumos visibles |
| Cambiar estado | production_demo, super_demo | Estado actualizado |
| Revisar impacto en stock | production_demo, logistics_demo | Stock coherente |
| Consultar resumen | gerencia_demo | Información clara |

---

## Flujo de prueba 1: crear orden de producción

Usuario recomendado:

- production_demo

Pasos:

1. Iniciar sesión.
2. Entrar a Producción.
3. Crear una nueva orden.
4. Seleccionar producto terminado.
5. Indicar cantidad a producir.
6. Revisar insumos requeridos.
7. Guardar la orden.
8. Abrir el detalle de la orden.

Resultado esperado:

- La orden se guarda correctamente.
- El producto terminado queda asociado.
- La cantidad se muestra correctamente.
- Los insumos requeridos se muestran si aplica.

| Punto | Estado | Observación |
|---|---|---|
| Página carga correctamente | Pendiente | |
| Orden guarda correctamente | Pendiente | |
| Producto asociado correcto | Pendiente | |
| Insumos requeridos visibles | Pendiente | |

---

## Flujo de prueba 2: cambiar estado de producción

Usuario recomendado:

- production_demo
- super_demo

Pasos:

1. Entrar a una orden de producción existente.
2. Revisar estado actual.
3. Cambiar estado a En proceso, Terminado o similar.
4. Guardar.
5. Revisar si el estado cambió en la lista.
6. Revisar si se muestra la fecha o avance.

Resultado esperado:

- El estado se actualiza correctamente.
- La lista refleja el cambio.
- El usuario entiende en qué etapa está la producción.

| Punto | Estado | Observación |
|---|---|---|
| Estado actual visible | Pendiente | |
| Cambio de estado guarda | Pendiente | |
| Lista refleja el cambio | Pendiente | |
| Información clara para usuario | Pendiente | |

---

## Flujo de prueba 3: impacto en stock

Usuario recomendado:

- production_demo
- logistics_demo

Pasos:

1. Revisar stock de insumos antes de producir.
2. Revisar stock del producto terminado.
3. Crear o completar una orden de producción.
4. Revisar nuevamente stock de insumos.
5. Revisar nuevamente stock del producto terminado.
6. Validar si hubo movimiento de entrada o salida.

Resultado esperado:

- Si la lógica está implementada, los insumos deben descontarse.
- El producto terminado debe aumentar.
- El movimiento debe ser trazable.
- Si aún no está implementado, se registra como mejora pendiente.

| Punto | Estado | Observación |
|---|---|---|
| Stock inicial visible | Pendiente | |
| Insumos se descuentan si aplica | Pendiente | |
| Producto terminado aumenta si aplica | Pendiente | |
| Movimiento queda registrado | Pendiente | |

---

## Flujo de prueba 4: validación con logística

Usuario recomendado:

- logistics_demo
- production_demo

Pasos:

1. Entrar con logistics_demo.
2. Revisar stock de insumos.
3. Identificar insumo bajo.
4. Entrar con production_demo.
5. Crear orden que use ese insumo.
6. Validar si el sistema advierte falta de stock.

Resultado esperado:

- Producción debe depender de insumos disponibles.
- Si falta stock, debería advertirlo.
- Logística debe poder preparar reposición.

| Punto | Estado | Observación |
|---|---|---|
| Stock de insumos visible | Pendiente | |
| Insumo bajo identificado | Pendiente | |
| Sistema advierte falta de stock | Pendiente | |
| Logística puede actuar | Pendiente | |

---

## Validación de permisos

| Usuario | Debe acceder | No debe acceder |
|---|---|---|
| production_demo | Producción, órdenes, insumos necesarios | Finanzas sensibles |
| logistics_demo | Stock e insumos | Cambiar configuración crítica |
| super_demo | Supervisar producción | Roles y permisos |
| gerencia_demo | Ver resumen e indicadores | Edición operativa innecesaria |
| oper_demo | Operación básica | Crear órdenes de producción si no corresponde |
| readonly_demo | Consultar si está permitido | Crear, editar o borrar órdenes |

---

## Capturas necesarias

Guardar capturas en:

- ~/Projects/eco-agua-workspace/screenshots/produccion/

Capturas sugeridas:

| Archivo | Pantalla |
|---|---|
| produccion-01-lista.png | Lista de órdenes |
| produccion-02-nueva-orden.png | Formulario de orden |
| produccion-03-detalle.png | Detalle de orden |
| produccion-04-estado.png | Cambio de estado |
| produccion-05-insumos.png | Insumos requeridos |
| produccion-06-impacto-stock.png | Stock relacionado |

Para agregar una imagen al Wiki:

![Lista de produccion](images/produccion-01-lista.png)

---

## Problemas encontrados

| Fecha | Usuario | Problema | Estado | Observación |
|---|---|---|---|---|
| Pendiente | - | Completar durante pruebas | Pendiente | |

---

## Mejoras posibles

| Prioridad | Mejora | Motivo |
|---|---|---|
| Alta | Advertencia por falta de insumos | Evita crear producción imposible |
| Alta | Descuento automático de insumos | Mejora control de stock |
| Alta | Entrada automática de producto terminado | Conecta producción con almacén |
| Media | Estados más claros | Ayuda a supervisar avance |
| Media | Reporte de producción diaria | Apoya gerencia y logística |
| Media | Recetas o fórmulas por producto | Facilita producción repetitiva |

