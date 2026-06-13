# Ventas y pedidos

## ¿Para qué sirve?

El módulo de ventas y pedidos permite registrar la operación comercial diaria del negocio.

Sirve para:

- Registrar pedidos al contado.
- Registrar pedidos fiados.
- Buscar clientes.
- Crear clientes nuevos durante la venta.
- Ver detalle del pedido.
- Registrar pagos.
- Consultar cuentas por cobrar.
- Hacer seguimiento de pedidos solicitados o pendientes.

---

## Usuarios que deben probar este módulo

| Usuario | Rol | Objetivo de prueba |
|---|---|---|
| admin_demo | ADMIN | Validar acceso completo |
| oper_demo | OPERARIO | Validar operación diaria |
| super_demo | SUPERVISOR | Validar supervisión de ventas y pedidos |
| sales_demo | ROLE_SALES | Validar rol moderno de ventas |
| conta_demo | ADMIN_CONT | Validar impacto en cuentas por cobrar |
| finance_demo | ROLE_FINANCE | Validar impacto financiero |

---

## Rutas o pantallas relacionadas

| Pantalla | Ruta probable | Uso |
|---|---|---|
| Registrar pedido | /orders/new | Crear pedido nuevo |
| Detalle de pedido | /orders/{id} | Ver información completa del pedido |
| Ventas por fecha | /income/sales-by-date | Revisar ventas registradas |
| Cuentas por cobrar | /income/credit-accounts | Revisar ventas fiadas |
| Detalle de deuda | /income/credit-detail/{id} | Revisar deuda de cliente |
| Clientes | /admin/clients | Buscar o crear cliente |

Nota: las rutas deben confirmarse durante la prueba real en navegador.

---

## Acciones principales

| Acción | Quién debería poder hacerla | Resultado esperado |
|---|---|---|
| Crear pedido al contado | oper_demo, sales_demo, admin_demo | Pedido guardado como pagado |
| Crear pedido fiado | oper_demo, sales_demo, admin_demo | Pedido guardado con deuda |
| Buscar cliente | oper_demo, sales_demo, super_demo | Cliente encontrado correctamente |
| Crear cliente desde venta | oper_demo, sales_demo, admin_demo | Cliente registrado |
| Ver detalle del pedido | oper_demo, sales_demo, super_demo, admin_demo | Detalle visible |
| Registrar pago | conta_demo, finance_demo, admin_demo | Deuda actualizada |
| Revisar cuentas por cobrar | conta_demo, finance_demo, super_demo | Lista de deudas visible |
| Revisar ventas por fecha | conta_demo, finance_demo, gerencia_demo | Reporte visible |

---

## Iconos sugeridos

| Concepto | Icono sugerido |
|---|---|
| Pedido | 🛒 |
| Cliente | 👤 |
| Pago | 💰 |
| Cuenta por cobrar | 📄 |
| Entrega | 🚚 |
| Buscar | 🔎 |
| Editar | ✏️ |
| Eliminar | 🗑️ |

---

## Flujo de prueba 1: pedido al contado

Usuario recomendado:

- oper_demo
- sales_demo

Pasos:

1. Iniciar sesión.
2. Entrar a ventas o pedidos.
3. Crear pedido nuevo.
4. Seleccionar o crear cliente.
5. Agregar producto.
6. Registrar cantidad.
7. Confirmar pago al contado.
8. Guardar pedido.
9. Abrir detalle del pedido.
10. Revisar ventas por fecha.

Resultado esperado:

- El pedido queda guardado.
- El total se calcula correctamente.
- El pedido aparece en ventas por fecha.
- No aparece como deuda pendiente.

| Punto | Estado | Observación |
|---|---|---|
| Pedido guarda correctamente | Pendiente | |
| Total correcto | Pendiente | |
| Aparece en ventas por fecha | Pendiente | |
| No aparece en cuentas por cobrar | Pendiente | |

---

## Flujo de prueba 2: pedido fiado

Usuario recomendado:

- oper_demo
- sales_demo

Pasos:

1. Iniciar sesión.
2. Crear pedido nuevo.
3. Seleccionar cliente.
4. Agregar producto.
5. Marcar como fiado o pendiente de pago.
6. Guardar pedido.
7. Entrar a cuentas por cobrar.
8. Buscar al cliente.
9. Revisar deuda.

Resultado esperado:

- El pedido queda guardado.
- La deuda aparece en cuentas por cobrar.
- El cliente queda asociado a la deuda.
- El estado permite registrar pago después.

| Punto | Estado | Observación |
|---|---|---|
| Pedido fiado guarda correctamente | Pendiente | |
| Aparece en cuentas por cobrar | Pendiente | |
| Cliente asociado correctamente | Pendiente | |
| Permite pago posterior | Pendiente | |

---

## Flujo de prueba 3: pago de deuda

Usuario recomendado:

- conta_demo
- finance_demo

Pasos:

1. Iniciar sesión.
2. Entrar a cuentas por cobrar.
3. Buscar cliente con deuda.
4. Abrir detalle.
5. Registrar pago parcial o total.
6. Guardar.
7. Revisar estado de deuda.
8. Revisar flujo de caja o ventas por fecha.

Resultado esperado:

- El pago queda registrado.
- La deuda baja o se cancela.
- El cambio se refleja en finanzas.
- No se duplica el ingreso.

| Punto | Estado | Observación |
|---|---|---|
| Pago registra correctamente | Pendiente | |
| Deuda se actualiza | Pendiente | |
| Caja refleja el pago | Pendiente | |
| No duplica ingreso | Pendiente | |

---

## Validación de permisos

| Usuario | Debe acceder | No debe acceder |
|---|---|---|
| oper_demo | Crear pedidos, buscar clientes | Configuración, roles, contabilidad sensible |
| sales_demo | Crear pedidos, clientes, ventas | Roles, configuración general |
| super_demo | Ver pedidos, supervisar, consultar stock | Cambiar roles |
| conta_demo | Ver ventas, cobrar deudas | Crear campañas de marketing |
| finance_demo | Ver ingresos, deudas y pagos | Cambiar configuración técnica |
| readonly_demo | Consultar si está permitido | Crear, editar o borrar pedidos |

---

## Capturas necesarias

Guardar capturas en:

- ~/Projects/eco-agua-workspace/screenshots/ventas/

Capturas sugeridas:

| Archivo | Pantalla |
|---|---|
| ventas-01-lista-pedidos.png | Lista o acceso a pedidos |
| ventas-02-nuevo-pedido.png | Formulario de nuevo pedido |
| ventas-03-detalle-pedido.png | Detalle del pedido |
| ventas-04-ventas-por-fecha.png | Reporte de ventas por fecha |
| ventas-05-cuentas-por-cobrar.png | Cuentas por cobrar |
| ventas-06-pago-deuda.png | Registro de pago |

Para agregar una imagen al Wiki:

![Nuevo pedido](images/ventas-02-nuevo-pedido.png)

---

## Problemas encontrados

| Fecha | Usuario | Problema | Estado | Observación |
|---|---|---|---|---|
| Pendiente | - | Completar durante pruebas | Pendiente | |

---

## Mejoras posibles

| Prioridad | Mejora | Motivo |
|---|---|---|
| Alta | Confirmación visual al guardar pedido | Evita dudas del operario |
| Alta | Mejorar detalle de deuda | Facilita cobranza |
| Media | Filtros por cliente, fecha y estado | Ayuda en operación diaria |
| Media | Botón rápido para WhatsApp | Facilita seguimiento al cliente |
| Media | Resumen diario de ventas | Ayuda al supervisor |

