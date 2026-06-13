# Eco Agua / Productos de la Selva Belén

Wiki general del sistema para documentar módulos, usuarios, roles, pruebas funcionales, capturas, problemas conocidos y mejoras pendientes.

Este Wiki sirve como manual vivo del proyecto.

---

## Objetivo del sistema

Eco Agua / Productos de la Selva Belén busca centralizar la gestión del negocio en una sola plataforma:

- Ventas y pedidos.
- Clientes y seguimiento.
- Finanzas y contabilidad.
- Marketing y catálogo público.
- Logística, stock y delivery.
- Producción.
- Recursos humanos.
- Usuarios, roles y permisos.
- Dashboard por área.

---

## Inicio rápido

| Página | Para qué sirve |
|---|---|
| [[Mapa general del sistema]] | Entender todos los módulos y cómo se conectan |
| [[Usuarios y roles]] | Ver usuarios demo, roles y áreas |
| [[Pruebas por usuario]] | Probar el sistema rol por rol |
| [[Problemas conocidos]] | Registrar errores encontrados |
| [[Backlog de mejoras]] | Registrar mejoras futuras |

---

## Manual por módulo

| Área | Página | Descripción |
|---|---|---|
| Comercial | [[Ventas y pedidos]] | Registro de pedidos, ventas al contado, fiados y pagos |
| Comercial | [[Clientes]] | Clientes, historial, cartera y seguimiento |
| Finanzas | [[Finanzas y contabilidad]] | Ingresos, egresos, caja, cuentas por cobrar y punto de equilibrio |
| Marketing | [[Marketing]] | Campañas, promociones, blog, ideas y publicaciones |
| Público | [[Catalogo publico]] | Portal, catálogo, detalle de producto, blog y WhatsApp |
| Logística | [[Logistica y almacen]] | Stock, insumos, proveedores, movimientos y delivery |
| Producción | [[Produccion]] | Órdenes de producción, insumos y stock |
| RRHH | [[Recursos humanos]] | Personal, puestos, pagos y obligaciones |
| Sistema | [[Configuracion del sistema]] | Usuarios, roles, permisos, módulos y parámetros |

---

## Usuarios principales de prueba

| Usuario | Área principal |
|---|---|
| admin_demo | Administración completa |
| gerencia_demo | Gerencia |
| oper_demo | Operación diaria |
| super_demo | Supervisión |
| conta_demo | Contabilidad |
| mkt_demo | Marketing |
| rrhh_demo | Recursos humanos |
| sales_demo | Ventas |
| finance_demo | Finanzas |
| logistics_demo | Logística |
| production_demo | Producción |
| readonly_demo | Solo lectura |

---

## Orden recomendado para probar

1. Revisar [[Mapa general del sistema]].
2. Revisar [[Usuarios y roles]].
3. Entrar con admin_demo y validar acceso general.
4. Probar [[Ventas y pedidos]] con oper_demo o sales_demo.
5. Probar [[Clientes]].
6. Probar [[Finanzas y contabilidad]] con conta_demo o finance_demo.
7. Probar [[Logistica y almacen]].
8. Probar [[Produccion]].
9. Probar [[Marketing]] y [[Catalogo publico]].
10. Probar [[Recursos humanos]].
11. Probar [[Configuracion del sistema]].
12. Registrar errores en [[Problemas conocidos]].
13. Registrar mejoras en [[Backlog de mejoras]].

---

## Carpetas de apoyo

| Carpeta | Uso |
|---|---|
| ~/Projects/eco-agua-workspace/screenshots | Capturas para documentación |
| ~/Projects/eco-agua-workspace/context-zips | ZIPs de contexto del proyecto |
| ~/Projects/eco-agua-workspace/database/dumps | Dumps de base de datos |
| ~/Projects/eco-agua-workspace/releases | Versiones entregables |
| ~/Projects/eco-agua-workspace/notes | Notas rápidas |

---

## Estado general

| Bloque | Estado |
|---|---|
| Organización del workspace | Iniciado |
| Wiki base | Iniciado |
| Manual por módulos | En avance |
| Checklist por usuario | En avance |
| Capturas reales | Pendiente |
| Validación de permisos | Pendiente |
| Pruebas finales por rol | Pendiente |

---

## Regla de documentación

Cada módulo debe tener:

1. Para qué sirve.
2. Usuarios que deben probarlo.
3. Rutas o pantallas relacionadas.
4. Acciones principales.
5. Flujos de prueba.
6. Validación de permisos.
7. Capturas necesarias.
8. Problemas encontrados.
9. Mejoras posibles.

