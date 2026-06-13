# Finanzas y contabilidad

## ¿Para qué sirve?

El módulo de finanzas y contabilidad permite controlar ingresos, egresos, cuentas por cobrar, caja, punto de equilibrio y reportes financieros del negocio.

Sirve para:

- Revisar ventas por fecha.
- Controlar cuentas por cobrar.
- Registrar pagos de clientes.
- Revisar egresos.
- Revisar flujo de caja.
- Revisar punto de equilibrio.
- Validar información contable.
- Apoyar la toma de decisiones de gerencia.

---

## Usuarios que deben probar este módulo

| Usuario | Rol | Objetivo de prueba |
|---|---|---|
| admin_demo | ADMIN | Validar acceso completo |
| gerencia_demo | ADMIN_PRINC | Revisar indicadores y reportes |
| conta_demo | ADMIN_CONT | Validar operación contable |
| finance_demo | ROLE_FINANCE | Validar rol moderno de finanzas |
| readonly_demo | ROLE_READONLY | Validar consulta sin edición |

---

## Rutas o pantallas relacionadas

| Pantalla | Ruta probable | Uso |
|---|---|---|
| Ventas por fecha | /income/sales-by-date | Revisar ventas registradas |
| Cuentas por cobrar | /income/credit-accounts | Revisar ventas fiadas |
| Detalle de deuda | /income/credit-detail/{id} | Revisar deuda de cliente |
| Otros ingresos | /income/other | Registrar ingresos adicionales |
| Egresos | /expenses | Revisar gastos |
| Flujo de caja | /cashflow | Revisar caja |
| Punto de equilibrio | /cashflow/break-even | Revisar rentabilidad mínima |
| Registro de ventas | /accounting/sales-registry | Reporte contable de ventas |
| Registro de compras | /accounting/purchase-registry | Reporte contable de compras |

Nota: las rutas deben confirmarse durante la prueba real en navegador.

---

## Acciones principales

| Acción | Quién debería poder hacerla | Resultado esperado |
|---|---|---|
| Ver ventas por fecha | conta_demo, finance_demo, gerencia_demo | Reporte visible |
| Ver cuentas por cobrar | conta_demo, finance_demo, gerencia_demo | Lista de deudas visible |
| Registrar pago de deuda | conta_demo, finance_demo, admin_demo | Deuda actualizada |
| Ver egresos | conta_demo, finance_demo | Gastos visibles |
| Registrar egreso | conta_demo, finance_demo | Gasto guardado |
| Ver flujo de caja | conta_demo, finance_demo, gerencia_demo | Resumen visible |
| Ver punto de equilibrio | conta_demo, finance_demo, gerencia_demo | Cálculo visible |
| Ver registros contables | conta_demo, finance_demo | Reportes visibles |

---

## Flujo de prueba 1: revisar ventas del día

Usuario recomendado:

- conta_demo
- finance_demo

Pasos:

1. Iniciar sesión.
2. Entrar a ventas por fecha.
3. Filtrar por fecha actual.
4. Revisar total vendido.
5. Comparar con pedidos registrados.
6. Revisar si los pedidos pagados aparecen correctamente.

Resultado esperado:

- Las ventas aparecen correctamente.
- El total coincide con los pedidos pagados.
- Los pedidos fiados no deben duplicarse como ingreso cobrado si aún no fueron pagados.

| Punto | Estado | Observación |
|---|---|---|
| Reporte carga correctamente | Pendiente | |
| Filtro por fecha funciona | Pendiente | |
| Total vendido es correcto | Pendiente | |
| No duplica ventas fiadas | Pendiente | |

---

## Flujo de prueba 2: cuentas por cobrar

Usuario recomendado:

- conta_demo
- finance_demo

Pasos:

1. Iniciar sesión.
2. Entrar a cuentas por cobrar.
3. Buscar cliente con pedido fiado.
4. Abrir detalle.
5. Revisar monto pendiente.
6. Registrar pago parcial o total.
7. Guardar.
8. Revisar nuevo saldo.

Resultado esperado:

- La deuda aparece correctamente.
- El pago reduce la deuda.
- Si el pago es total, la deuda queda cancelada.
- El pago debe reflejarse en caja.

| Punto | Estado | Observación |
|---|---|---|
| Deuda aparece correctamente | Pendiente | |
| Detalle de deuda carga | Pendiente | |
| Pago parcial funciona | Pendiente | |
| Pago total cancela deuda | Pendiente | |
| Caja refleja el pago | Pendiente | |

---

## Flujo de prueba 3: egresos

Usuario recomendado:

- conta_demo
- finance_demo

Pasos:

1. Iniciar sesión.
2. Entrar a egresos.
3. Registrar un gasto simple.
4. Guardar.
5. Revisar que aparezca en la lista.
6. Revisar impacto en flujo de caja.

Resultado esperado:

- El egreso queda guardado.
- Se muestra en la lista.
- Reduce el flujo de caja.
- Se puede clasificar por categoría si corresponde.

| Punto | Estado | Observación |
|---|---|---|
| Egreso guarda correctamente | Pendiente | |
| Aparece en listado | Pendiente | |
| Categoría correcta | Pendiente | |
| Impacta caja | Pendiente | |

---

## Flujo de prueba 4: punto de equilibrio

Usuario recomendado:

- gerencia_demo
- conta_demo
- finance_demo

Pasos:

1. Iniciar sesión.
2. Entrar a punto de equilibrio.
3. Revisar costos fijos.
4. Revisar margen por producto.
5. Revisar cantidad mínima necesaria.
6. Comparar con ventas reales.

Resultado esperado:

- El sistema muestra cuánto necesita vender el negocio para cubrir costos.
- El cálculo debe ser entendible para gerencia.
- Debe ayudar a decidir precios, metas y promociones.

| Punto | Estado | Observación |
|---|---|---|
| Página carga correctamente | Pendiente | |
| Costos fijos aparecen | Pendiente | |
| Margen se calcula | Pendiente | |
| Cantidad mínima es clara | Pendiente | |

---

## Validación de permisos

| Usuario | Debe acceder | No debe acceder |
|---|---|---|
| conta_demo | Finanzas, ingresos, egresos, cuentas por cobrar | Configuración crítica si no corresponde |
| finance_demo | Finanzas, caja, contabilidad, reportes | Roles y permisos |
| gerencia_demo | Reportes e indicadores | Edición operativa innecesaria |
| oper_demo | Operación básica | Reportes financieros sensibles |
| mkt_demo | Marketing | Finanzas sensibles |
| readonly_demo | Consultar reportes permitidos | Crear, editar o borrar registros |

---

## Capturas necesarias

Guardar capturas en:

- ~/Projects/eco-agua-workspace/screenshots/finanzas/

Capturas sugeridas:

| Archivo | Pantalla |
|---|---|
| finanzas-01-ventas-por-fecha.png | Ventas por fecha |
| finanzas-02-cuentas-por-cobrar.png | Cuentas por cobrar |
| finanzas-03-detalle-deuda.png | Detalle de deuda |
| finanzas-04-registrar-pago.png | Registro de pago |
| finanzas-05-egresos.png | Egresos |
| finanzas-06-flujo-caja.png | Flujo de caja |
| finanzas-07-punto-equilibrio.png | Punto de equilibrio |

Para agregar una imagen al Wiki:

![Ventas por fecha](images/finanzas-01-ventas-por-fecha.png)

---

## Problemas encontrados

| Fecha | Usuario | Problema | Estado | Observación |
|---|---|---|---|---|
| Pendiente | - | Completar durante pruebas | Pendiente | |

---

## Mejoras posibles

| Prioridad | Mejora | Motivo |
|---|---|---|
| Alta | Resumen financiero diario más claro | Ayuda a saber cuánto entró y salió |
| Alta | Separar ventas cobradas y ventas fiadas | Evita confusión de caja |
| Alta | Mejorar detalle de cuentas por cobrar | Facilita cobranza |
| Media | Exportar reportes a Excel o PDF | Útil para análisis y contador |
| Media | Alertas de deudas vencidas | Ayuda a cobrar a tiempo |
| Media | Dashboard financiero por rol | Cada usuario ve solo lo necesario |

