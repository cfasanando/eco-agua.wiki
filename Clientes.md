# Clientes

## ¿Para qué sirve?

El módulo de clientes permite registrar, consultar y analizar la información comercial de las personas o negocios que compran productos.

Sirve para:

- Registrar clientes nuevos.
- Editar datos de clientes.
- Buscar clientes.
- Clasificar clientes por perfil.
- Ver historial de pedidos.
- Revisar clientes frecuentes.
- Detectar clientes con deuda.
- Analizar recompra y seguimiento comercial.

---

## Usuarios que deben probar este módulo

| Usuario | Rol | Objetivo de prueba |
|---|---|---|
| admin_demo | ADMIN | Validar acceso completo |
| oper_demo | OPERARIO | Crear y buscar clientes durante venta |
| super_demo | SUPERVISOR | Supervisar clientes y seguimiento |
| sales_demo | ROLE_SALES | Validar gestión comercial |
| gerencia_demo | ADMIN_PRINC | Revisar cartera y clientes importantes |
| readonly_demo | ROLE_READONLY | Validar consulta sin edición |

---

## Rutas o pantallas relacionadas

| Pantalla | Ruta probable | Uso |
|---|---|---|
| Clientes | /admin/clients | Lista y gestión de clientes |
| Perfiles de cliente | /admin/client-profiles | Clasificación comercial |
| Cartera de clientes | /admin/client-portfolio | Seguimiento y segmentación |
| Estadísticas de cliente | /admin/client-stats | Análisis comercial |
| Ficha 360 de cliente | /admin/client-stats/ficha360 | Vista completa del cliente |
| Pedido nuevo | /orders/new | Crear pedido asociado a cliente |
| Cuentas por cobrar | /income/credit-accounts | Revisar clientes con deuda |

Nota: las rutas deben confirmarse durante la prueba real en navegador.

---

## Acciones principales

| Acción | Quién debería poder hacerla | Resultado esperado |
|---|---|---|
| Crear cliente | oper_demo, sales_demo, admin_demo | Cliente guardado correctamente |
| Editar cliente | sales_demo, super_demo, admin_demo | Datos actualizados |
| Buscar cliente | oper_demo, sales_demo, super_demo | Cliente encontrado |
| Ver historial | sales_demo, super_demo, gerencia_demo | Historial visible |
| Ver deuda | conta_demo, finance_demo, gerencia_demo | Deuda visible si existe |
| Ver cartera | super_demo, sales_demo, gerencia_demo | Segmentación visible |
| Ver ficha 360 | gerencia_demo, sales_demo, admin_demo | Vista completa del cliente |

---

## Flujo de prueba 1: crear cliente

Usuario recomendado:

- oper_demo
- sales_demo

Pasos:

1. Iniciar sesión.
2. Entrar a Clientes.
3. Crear cliente nuevo.
4. Completar nombre, teléfono, dirección y referencia.
5. Guardar.
6. Buscar el cliente creado.
7. Abrir o editar el cliente.

Resultado esperado:

- El cliente se guarda correctamente.
- Se puede buscar por nombre o teléfono.
- Los datos se muestran sin errores.
- El cliente queda disponible para registrar pedidos.

| Punto | Estado | Observación |
|---|---|---|
| Formulario carga correctamente | Pendiente | |
| Cliente guarda correctamente | Pendiente | |
| Búsqueda funciona | Pendiente | |
| Cliente aparece para pedidos | Pendiente | |

---

## Flujo de prueba 2: cliente con pedido

Usuario recomendado:

- oper_demo
- sales_demo

Pasos:

1. Crear o buscar cliente.
2. Crear pedido para ese cliente.
3. Guardar pedido.
4. Volver a la ficha o lista de clientes.
5. Revisar si el historial refleja el pedido.

Resultado esperado:

- El pedido queda asociado al cliente.
- El historial comercial se actualiza.
- El cliente aparece en reportes o seguimiento.

| Punto | Estado | Observación |
|---|---|---|
| Pedido asociado al cliente | Pendiente | |
| Historial actualizado | Pendiente | |
| Cliente aparece en cartera | Pendiente | |
| Datos comerciales correctos | Pendiente | |

---

## Flujo de prueba 3: cliente con deuda

Usuario recomendado:

- sales_demo
- conta_demo
- finance_demo

Pasos:

1. Crear pedido fiado para un cliente.
2. Entrar a cuentas por cobrar.
3. Buscar al cliente.
4. Revisar deuda.
5. Registrar pago parcial o total.
6. Volver a revisar estado del cliente.

Resultado esperado:

- El cliente aparece con deuda pendiente.
- La deuda se actualiza al registrar pago.
- El estado financiero del cliente queda claro.

| Punto | Estado | Observación |
|---|---|---|
| Cliente aparece con deuda | Pendiente | |
| Monto pendiente correcto | Pendiente | |
| Pago actualiza deuda | Pendiente | |
| Cliente queda sin deuda si paga todo | Pendiente | |

---

## Flujo de prueba 4: cartera y ficha 360

Usuario recomendado:

- gerencia_demo
- super_demo
- sales_demo

Pasos:

1. Entrar a cartera de clientes.
2. Revisar clientes frecuentes.
3. Revisar clientes con deuda.
4. Revisar clientes sin recompra.
5. Abrir ficha 360 si existe.
6. Revisar historial, deuda, compras y comportamiento.

Resultado esperado:

- La cartera muestra información útil.
- Gerencia puede identificar clientes importantes.
- Ventas puede hacer seguimiento.
- La ficha 360 ayuda a entender el comportamiento del cliente.

| Punto | Estado | Observación |
|---|---|---|
| Cartera carga correctamente | Pendiente | |
| Clientes frecuentes aparecen | Pendiente | |
| Clientes con deuda aparecen | Pendiente | |
| Ficha 360 muestra datos útiles | Pendiente | |

---

## Validación de permisos

| Usuario | Debe acceder | No debe acceder |
|---|---|---|
| oper_demo | Crear cliente básico, buscar cliente | Configuración avanzada |
| sales_demo | Crear, editar y revisar clientes | Roles y permisos |
| super_demo | Revisar cartera y seguimiento | Configuración crítica |
| gerencia_demo | Ver indicadores y ficha comercial | Edición operativa innecesaria |
| conta_demo | Ver clientes con deuda | Cambiar datos comerciales si no corresponde |
| readonly_demo | Consultar si está permitido | Crear, editar o borrar clientes |

---

## Capturas necesarias

Guardar capturas en:

- ~/Projects/eco-agua-workspace/screenshots/clientes/

Capturas sugeridas:

| Archivo | Pantalla |
|---|---|
| clientes-01-lista.png | Lista de clientes |
| clientes-02-formulario.png | Crear o editar cliente |
| clientes-03-busqueda.png | Búsqueda de cliente |
| clientes-04-cartera.png | Cartera de clientes |
| clientes-05-ficha360.png | Ficha 360 |
| clientes-06-cliente-con-deuda.png | Cliente con deuda |

Para agregar una imagen al Wiki:

![Lista de clientes](images/clientes-01-lista.png)

---

## Problemas encontrados

| Fecha | Usuario | Problema | Estado | Observación |
|---|---|---|---|---|
| Pendiente | - | Completar durante pruebas | Pendiente | |

---

## Mejoras posibles

| Prioridad | Mejora | Motivo |
|---|---|---|
| Alta | Mejorar ficha 360 del cliente | Permite entender historial, deuda y recompra |
| Alta | Alertas de clientes sin recompra | Ayuda a recuperar ventas |
| Alta | Botón rápido de WhatsApp | Facilita seguimiento |
| Media | Etiquetas de cliente | Ayuda a clasificar clientes frecuentes, restaurantes o mayoristas |
| Media | Mapa o zona de reparto | Útil para logística |
| Media | Ranking de clientes | Ayuda a gerencia y ventas |

