# Mapa general del sistema

## Objetivo

Esta página resume cómo está organizado el sistema Eco Agua / Productos de la Selva Belén.

Sirve para entender:

- Qué módulos existen.
- Qué hace cada módulo.
- Qué usuarios deben probar cada área.
- Cómo se conectan las áreas entre sí.
- Qué módulos son operativos, administrativos o gerenciales.

---

## Vista general por áreas

| Área | Módulo | Objetivo principal | Usuarios principales |
|---|---|---|---|
| Inicio | Dashboard | Ver resumen del negocio | admin_demo, gerencia_demo, owner_demo |
| Comercial | Ventas y pedidos | Registrar pedidos, pagos y ventas fiadas | oper_demo, sales_demo, super_demo |
| Comercial | Clientes | Registrar y analizar clientes | oper_demo, sales_demo, gerencia_demo |
| Finanzas | Finanzas y contabilidad | Controlar ingresos, egresos, caja y cuentas por cobrar | conta_demo, finance_demo |
| Marketing | Marketing | Gestionar campañas, blog, promociones e ideas | mkt_demo, marketing_demo |
| Público | Catálogo público | Mostrar productos y captar clientes por WhatsApp | visitante, marketing_demo |
| Logística | Logística y almacén | Controlar stock, proveedores, insumos y delivery | logistics_demo, super_demo |
| Producción | Producción | Gestionar órdenes e insumos productivos | production_demo |
| RRHH | Recursos humanos | Gestionar personal, puestos y pagos | rrhh_demo, hr_demo |
| Sistema | Configuración | Administrar usuarios, roles, permisos y módulos | admin_demo, owner_demo |

---

## Flujo principal del negocio

1. Marketing crea promociones, contenido y campañas.
2. El cliente ve el catálogo público.
3. El cliente contacta por WhatsApp o realiza un pedido.
4. Ventas registra el pedido.
5. Si el pedido es pagado, entra a ventas del día.
6. Si el pedido es fiado, entra a cuentas por cobrar.
7. Finanzas revisa pagos, ingresos, egresos y caja.
8. Logística revisa stock y entrega.
9. Producción repone productos si corresponde.
10. Gerencia revisa indicadores y decisiones.
11. RRHH controla personal y pagos.
12. Configuración administra accesos, módulos y permisos.

---

## Mapa de conexión entre módulos

| Módulo origen | Se conecta con | Motivo |
|---|---|---|
| Catálogo público | Marketing | Muestra promociones, blog y productos destacados |
| Catálogo público | Ventas | Genera contacto por WhatsApp |
| Ventas y pedidos | Clientes | Cada pedido debe asociarse a un cliente |
| Ventas y pedidos | Finanzas | Genera ingresos o cuentas por cobrar |
| Ventas y pedidos | Logística | Genera pedidos pendientes de entrega |
| Clientes | Finanzas | Permite revisar clientes con deuda |
| Clientes | Marketing | Ayuda a segmentar y recuperar clientes |
| Finanzas | Gerencia | Muestra caja, deudas, egresos y rentabilidad |
| Logística | Producción | Controla insumos y producto terminado |
| Producción | Stock | Consume insumos y aumenta producto terminado |
| RRHH | Finanzas | Pagos al personal pueden afectar egresos |
| Configuración | Todos | Controla permisos, módulos y visibilidad |

---

## Tipos de usuarios

| Tipo | Descripción | Ejemplos |
|---|---|---|
| Administrador | Puede revisar y configurar todo | admin, admin_demo |
| Dueño o gerencia | Revisa indicadores y decisiones | gerencia_demo, owner_demo |
| Operativo | Registra pedidos y atiende operación diaria | oper_demo |
| Supervisor | Supervisa pedidos, logística y stock | super_demo |
| Ventas | Gestiona clientes, pedidos y seguimiento comercial | sales_demo |
| Finanzas | Controla ingresos, egresos, caja y deudas | conta_demo, finance_demo |
| Marketing | Gestiona contenido, campañas y catálogo | mkt_demo, marketing_demo |
| Logística | Controla stock, insumos, proveedores y delivery | logistics_demo |
| Producción | Gestiona órdenes de producción | production_demo |
| RRHH | Gestiona personal, puestos y pagos | rrhh_demo, hr_demo |
| Solo lectura | Consulta sin modificar información | readonly_demo |

---

## Orden recomendado de pruebas

| Orden | Usuario | Qué validar primero |
|---|---|---|
| 1 | admin_demo | Que todo el sistema cargue |
| 2 | oper_demo | Pedido al contado y pedido fiado |
| 3 | sales_demo | Clientes, ventas y seguimiento |
| 4 | conta_demo | Cuentas por cobrar, pagos y caja |
| 5 | finance_demo | Reportes financieros |
| 6 | logistics_demo | Stock, proveedores y delivery |
| 7 | production_demo | Orden de producción e insumos |
| 8 | mkt_demo | Promociones, blog y campañas |
| 9 | marketing_demo | Catálogo público y contenido |
| 10 | rrhh_demo | Personal, puestos y pagos |
| 11 | gerencia_demo | Dashboard gerencial y reportes |
| 12 | readonly_demo | Validar solo lectura |

---

## Módulos críticos

| Módulo | Por qué es crítico |
|---|---|
| Ventas y pedidos | Es la operación diaria del negocio |
| Finanzas y contabilidad | Controla dinero, deudas y rentabilidad |
| Clientes | Permite seguimiento y recompra |
| Logística y almacén | Evita quedarse sin stock |
| Configuración | Controla seguridad, permisos y accesos |

---

## Módulos comerciales

| Módulo | Aporta |
|---|---|
| Marketing | Promociones, campañas y contenido |
| Catálogo público | Captación de clientes |
| Clientes | Seguimiento comercial |
| Ventas | Conversión en ingresos |

---

## Módulos administrativos

| Módulo | Aporta |
|---|---|
| Finanzas y contabilidad | Control económico |
| Recursos humanos | Control de personal |
| Configuración | Seguridad y estructura |
| Dashboard | Resumen para decisiones |

---

## Módulos operativos

| Módulo | Aporta |
|---|---|
| Ventas y pedidos | Registro diario de pedidos |
| Logística y almacén | Stock y entregas |
| Producción | Elaboración y reposición |
| Clientes | Atención y seguimiento |

---

## Capturas necesarias

Guardar capturas generales en:

- ~/Projects/eco-agua-workspace/screenshots/mapa-general/

Capturas sugeridas:

| Archivo | Pantalla |
|---|---|
| mapa-01-dashboard-admin.png | Dashboard administrador |
| mapa-02-sidebar.png | Menú lateral completo |
| mapa-03-dashboard-gerencia.png | Dashboard gerencial |
| mapa-04-modulos.png | Módulos del sistema |
| mapa-05-widgets.png | Widgets del dashboard |

Para agregar una imagen al Wiki:

![Dashboard administrador](images/mapa-01-dashboard-admin.png)

---

## Problemas encontrados

| Fecha | Área | Problema | Estado | Observación |
|---|---|---|---|---|
| Pendiente | General | Completar durante pruebas | Pendiente | |

---

## Mejoras posibles

| Prioridad | Mejora | Motivo |
|---|---|---|
| Alta | Crear diagrama visual del flujo del negocio | Ayuda a explicar el sistema |
| Alta | Agregar capturas reales por módulo | Facilita capacitación |
| Alta | Marcar módulos listos, en prueba y pendientes | Ayuda a priorizar |
| Media | Crear tabla de permisos por rol | Facilita auditoría |
| Media | Crear manual rápido para usuarios no técnicos | Facilita adopción |
