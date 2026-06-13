# Pruebas por usuario

Esta página sirve para validar el sistema usando usuarios de prueba por rol.  
La idea es entrar con cada usuario, revisar qué puede ver, qué puede hacer y qué no debería poder hacer.

## Regla de prueba

Para cada usuario se debe validar:

1. Puede iniciar sesión.
2. Ve solo los módulos que corresponden a su rol.
3. Puede realizar las acciones permitidas.
4. No puede acceder a módulos sensibles que no le corresponden.
5. El dashboard muestra información útil para su área.
6. Las acciones quedan registradas correctamente.

---

# Checklist general

| Usuario | Rol | Estado | Observaciones |
|---|---|---|---|
| admin_demo | ADMIN | Pendiente | |
| gerencia_demo | ADMIN_PRINC | Pendiente | |
| oper_demo | OPERARIO | Pendiente | |
| super_demo | SUPERVISOR | Pendiente | |
| conta_demo | ADMIN_CONT | Pendiente | |
| mkt_demo | ADMIN_MKT | Pendiente | |
| rrhh_demo | ADMIN_RRHH | Pendiente | |
| owner_demo | ROLE_OWNER | Pendiente | |
| management_demo | ROLE_MANAGEMENT | Pendiente | |
| sales_demo | ROLE_SALES | Pendiente | |
| finance_demo | ROLE_FINANCE | Pendiente | |
| logistics_demo | ROLE_LOGISTICS | Pendiente | |
| marketing_demo | ROLE_MARKETING | Pendiente | |
| production_demo | ROLE_PRODUCTION | Pendiente | |
| hr_demo | ROLE_HR | Pendiente | |
| readonly_demo | ROLE_READONLY | Pendiente | |

---

# admin_demo

## Objetivo

Validar el acceso completo al sistema.

## Debe poder

- Ver dashboard general.
- Ver ventas.
- Ver clientes.
- Ver finanzas.
- Ver marketing.
- Ver logística.
- Ver producción.
- Ver recursos humanos.
- Ver configuración.
- Administrar usuarios.
- Administrar roles y permisos.

## Pruebas

| Acción | Resultado esperado | Estado | Observación |
|---|---|---|---|
| Iniciar sesión | Accede correctamente | Pendiente | |
| Ver dashboard | Muestra widgets generales | Pendiente | |
| Entrar a ventas | Accede sin error | Pendiente | |
| Entrar a finanzas | Accede sin error | Pendiente | |
| Entrar a marketing | Accede sin error | Pendiente | |
| Entrar a configuración | Accede sin error | Pendiente | |
| Crear usuario de prueba | Se guarda correctamente | Pendiente | |
| Editar permisos | Se guarda correctamente | Pendiente | |

---

# gerencia_demo

## Objetivo

Validar la vista de dueño o gerente principal.

## Debe poder

- Ver resumen del negocio.
- Ver ventas.
- Ver reportes.
- Ver clientes.
- Ver seguimiento mensual.
- Ver indicadores financieros.
- Revisar módulos activos.

## No debería enfocarse en

- Operación diaria detallada.
- Registro repetitivo de pedidos.
- Edición técnica de configuración sensible.

## Pruebas

| Acción | Resultado esperado | Estado | Observación |
|---|---|---|---|
| Iniciar sesión | Accede correctamente | Pendiente | |
| Ver dashboard gerencial | Muestra resumen ejecutivo | Pendiente | |
| Ver ventas del día | Muestra datos correctos | Pendiente | |
| Ver seguimiento mensual | Muestra indicadores | Pendiente | |
| Ver cartera de clientes | Accede correctamente | Pendiente | |
| Ver reportes financieros | Accede correctamente | Pendiente | |

---

# oper_demo

## Objetivo

Validar la operación diaria básica.

## Debe poder

- Registrar pedidos.
- Buscar clientes.
- Crear clientes básicos.
- Ver pedidos solicitados.
- Ver pedidos pendientes.
- Ver información básica de stock.
- Registrar pagos básicos si corresponde.

## No debe poder

- Administrar usuarios.
- Cambiar roles.
- Cambiar configuración del sistema.
- Ver configuración contable sensible.
- Editar módulos de gerencia.

## Pruebas

| Acción | Resultado esperado | Estado | Observación |
|---|---|---|---|
| Iniciar sesión | Accede correctamente | Pendiente | |
| Crear pedido al contado | Pedido guardado | Pendiente | |
| Crear pedido fiado | Pedido guardado como deuda | Pendiente | |
| Buscar cliente | Encuentra cliente existente | Pendiente | |
| Crear cliente | Cliente guardado | Pendiente | |
| Ver detalle de pedido | Muestra información correcta | Pendiente | |
| Entrar a configuración | Debe bloquear acceso | Pendiente | |
| Entrar a roles/permisos | Debe bloquear acceso | Pendiente | |

---

# super_demo

## Objetivo

Validar supervisión de operaciones, stock y entregas.

## Debe poder

- Ver pedidos.
- Supervisar entregas.
- Ver stock.
- Ver productos.
- Revisar proveedores.
- Revisar reportes operativos.
- Ver seguimiento comercial.

## Pruebas

| Acción | Resultado esperado | Estado | Observación |
|---|---|---|---|
| Iniciar sesión | Accede correctamente | Pendiente | |
| Ver dashboard de supervisión | Muestra widgets operativos | Pendiente | |
| Revisar pedidos pendientes | Accede correctamente | Pendiente | |
| Revisar stock de productos | Accede correctamente | Pendiente | |
| Revisar delivery | Accede correctamente | Pendiente | |
| Revisar proveedores | Accede correctamente | Pendiente | |
| Intentar cambiar roles | Debe bloquear acceso | Pendiente | |

---

# conta_demo

## Objetivo

Validar finanzas, caja, cuentas por cobrar y contabilidad.

## Debe poder

- Ver ingresos.
- Ver egresos.
- Ver flujo de caja.
- Ver cuentas por cobrar.
- Registrar pagos.
- Ver punto de equilibrio.
- Revisar reportes contables.

## No debe poder

- Cambiar configuración general del sistema.
- Administrar campañas de marketing.
- Cambiar permisos de usuarios, salvo que se defina lo contrario.

## Pruebas

| Acción | Resultado esperado | Estado | Observación |
|---|---|---|---|
| Iniciar sesión | Accede correctamente | Pendiente | |
| Ver ingresos por fecha | Muestra ventas | Pendiente | |
| Ver egresos | Muestra gastos | Pendiente | |
| Ver cuentas por cobrar | Muestra deudas | Pendiente | |
| Registrar pago de cliente | Actualiza deuda | Pendiente | |
| Ver flujo de caja | Muestra resumen | Pendiente | |
| Ver punto de equilibrio | Muestra cálculo | Pendiente | |
| Entrar a marketing | Debe bloquear o limitar acceso | Pendiente | |

---

# mkt_demo

## Objetivo

Validar marketing, promociones, blog y contenido público.

## Debe poder

- Crear promociones.
- Editar promociones.
- Crear entradas de blog.
- Ver campañas.
- Registrar ideas de contenido.
- Planificar publicaciones.
- Revisar productos destacados.
- Validar catálogo público.

## No debe poder

- Ver datos contables sensibles.
- Cambiar permisos.
- Administrar usuarios generales.
- Cambiar configuración crítica.

## Pruebas

| Acción | Resultado esperado | Estado | Observación |
|---|---|---|---|
| Iniciar sesión | Accede correctamente | Pendiente | |
| Ver módulo marketing | Accede correctamente | Pendiente | |
| Crear promoción | Se guarda correctamente | Pendiente | |
| Ver promoción en catálogo | Aparece públicamente | Pendiente | |
| Crear blog | Se guarda correctamente | Pendiente | |
| Ver blog público | Aparece correctamente | Pendiente | |
| Crear idea de contenido | Se guarda correctamente | Pendiente | |
| Crear plan de publicación | Se guarda correctamente | Pendiente | |
| Entrar a finanzas | Debe bloquear o limitar acceso | Pendiente | |

---

# rrhh_demo

## Objetivo

Validar recursos humanos, personal, pagos y usuarios.

## Debe poder

- Ver personal.
- Crear trabajador.
- Editar trabajador.
- Ver puestos.
- Registrar pagos.
- Ver obligaciones del trabajador.
- Revisar usuarios relacionados.

## No debe poder

- Registrar ventas.
- Cambiar datos financieros sensibles.
- Cambiar configuración general sin permiso.

## Pruebas

| Acción | Resultado esperado | Estado | Observación |
|---|---|---|---|
| Iniciar sesión | Accede correctamente | Pendiente | |
| Ver personal | Accede correctamente | Pendiente | |
| Crear trabajador | Se guarda correctamente | Pendiente | |
| Editar trabajador | Se actualiza correctamente | Pendiente | |
| Ver puestos | Accede correctamente | Pendiente | |
| Registrar pago | Se guarda correctamente | Pendiente | |
| Ver obligaciones | Accede correctamente | Pendiente | |
| Entrar a ventas | Debe bloquear o limitar acceso | Pendiente | |

---

# sales_demo

## Objetivo

Validar el rol moderno de ventas.

## Debe poder

- Crear pedidos.
- Ver clientes.
- Registrar clientes.
- Ver ventas.
- Revisar cuentas por cobrar si corresponde.
- Ver seguimiento comercial.

## Pruebas

| Acción | Resultado esperado | Estado | Observación |
|---|---|---|---|
| Iniciar sesión | Accede correctamente | Pendiente | |
| Crear pedido | Pedido guardado | Pendiente | |
| Crear cliente | Cliente guardado | Pendiente | |
| Ver ventas | Accede correctamente | Pendiente | |
| Ver deuda de cliente | Accede si tiene permiso | Pendiente | |
| Entrar a configuración | Debe bloquear acceso | Pendiente | |

---

# finance_demo

## Objetivo

Validar el rol moderno de finanzas.

## Debe poder

- Ver ingresos.
- Ver egresos.
- Ver caja.
- Ver cuentas por cobrar.
- Ver contabilidad.
- Ver reportes financieros.

## Pruebas

| Acción | Resultado esperado | Estado | Observación |
|---|---|---|---|
| Iniciar sesión | Accede correctamente | Pendiente | |
| Ver ventas por fecha | Accede correctamente | Pendiente | |
| Ver cuentas por cobrar | Accede correctamente | Pendiente | |
| Registrar pago | Se guarda correctamente | Pendiente | |
| Ver egresos | Accede correctamente | Pendiente | |
| Ver flujo de caja | Accede correctamente | Pendiente | |
| Ver punto de equilibrio | Accede correctamente | Pendiente | |

---

# logistics_demo

## Objetivo

Validar el rol moderno de logística.

## Debe poder

- Ver productos.
- Ver stock.
- Ver insumos.
- Ver proveedores.
- Ver delivery.
- Registrar movimientos si corresponde.

## Pruebas

| Acción | Resultado esperado | Estado | Observación |
|---|---|---|---|
| Iniciar sesión | Accede correctamente | Pendiente | |
| Ver stock de productos | Accede correctamente | Pendiente | |
| Ver stock de insumos | Accede correctamente | Pendiente | |
| Ver proveedores | Accede correctamente | Pendiente | |
| Ver delivery | Accede correctamente | Pendiente | |
| Intentar entrar a roles | Debe bloquear acceso | Pendiente | |

---

# marketing_demo

## Objetivo

Validar el rol moderno de marketing.

## Debe poder

- Administrar promociones.
- Administrar blog.
- Ver campañas.
- Ver productos destacados.
- Revisar catálogo público.

## Pruebas

| Acción | Resultado esperado | Estado | Observación |
|---|---|---|---|
| Iniciar sesión | Accede correctamente | Pendiente | |
| Crear promoción | Se guarda correctamente | Pendiente | |
| Crear blog | Se guarda correctamente | Pendiente | |
| Revisar catálogo público | Se ve correctamente | Pendiente | |
| Revisar productos destacados | Accede correctamente | Pendiente | |
| Entrar a contabilidad | Debe bloquear acceso | Pendiente | |

---

# production_demo

## Objetivo

Validar producción.

## Debe poder

- Crear órdenes de producción.
- Ver órdenes.
- Revisar insumos necesarios.
- Cambiar estado de producción.
- Revisar impacto en stock.

## Pruebas

| Acción | Resultado esperado | Estado | Observación |
|---|---|---|---|
| Iniciar sesión | Accede correctamente | Pendiente | |
| Ver producción | Accede correctamente | Pendiente | |
| Crear orden de producción | Se guarda correctamente | Pendiente | |
| Ver detalle | Muestra información correcta | Pendiente | |
| Cambiar estado | Se actualiza correctamente | Pendiente | |
| Revisar stock | Refleja impacto si aplica | Pendiente | |

---

# hr_demo

## Objetivo

Validar el rol moderno de recursos humanos.

## Debe poder

- Ver personal.
- Ver puestos.
- Ver pagos.
- Ver obligaciones.
- Gestionar información laboral.

## Pruebas

| Acción | Resultado esperado | Estado | Observación |
|---|---|---|---|
| Iniciar sesión | Accede correctamente | Pendiente | |
| Ver personal | Accede correctamente | Pendiente | |
| Crear trabajador | Se guarda correctamente | Pendiente | |
| Ver pagos | Accede correctamente | Pendiente | |
| Registrar pago | Se guarda correctamente | Pendiente | |
| Entrar a finanzas | Debe bloquear o limitar acceso | Pendiente | |

---

# readonly_demo

## Objetivo

Validar usuario de solo lectura.

## Debe poder

- Ver reportes.
- Ver resúmenes.
- Ver información sin modificar.
- Consultar datos autorizados.

## No debe poder

- Crear registros.
- Editar registros.
- Borrar registros.
- Cambiar configuración.
- Registrar pagos.
- Crear pedidos.

## Pruebas

| Acción | Resultado esperado | Estado | Observación |
|---|---|---|---|
| Iniciar sesión | Accede correctamente | Pendiente | |
| Ver dashboard | Accede correctamente | Pendiente | |
| Ver reportes | Accede correctamente | Pendiente | |
| Intentar crear pedido | Debe bloquear acceso | Pendiente | |
| Intentar editar cliente | Debe bloquear acceso | Pendiente | |
| Intentar registrar pago | Debe bloquear acceso | Pendiente | |
| Intentar cambiar configuración | Debe bloquear acceso | Pendiente | |

