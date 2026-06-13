# Recursos humanos

## ¿Para qué sirve?

El módulo de recursos humanos permite administrar trabajadores, puestos, pagos, obligaciones y usuarios relacionados al personal del negocio.

Sirve para:

- Registrar trabajadores.
- Editar información del personal.
- Crear y administrar puestos.
- Registrar pagos al personal.
- Revisar obligaciones o descuentos.
- Controlar resumen mensual de pagos.
- Relacionar trabajadores con usuarios del sistema.

---

## Usuarios que deben probar este módulo

| Usuario | Rol | Objetivo de prueba |
|---|---|---|
| admin_demo | ADMIN | Validar acceso completo |
| rrhh_demo | ADMIN_RRHH | Validar operación de RRHH |
| hr_demo | ROLE_HR | Validar rol moderno de RRHH |
| gerencia_demo | ADMIN_PRINC | Revisar resumen de personal |
| readonly_demo | ROLE_READONLY | Validar consulta sin edición |

---

## Rutas o pantallas relacionadas

| Pantalla | Ruta probable | Uso |
|---|---|---|
| Personal | /admin/personnel | Gestión de trabajadores |
| Puestos | /admin/job-positions | Gestión de puestos |
| Pagos al personal | /admin/personnel-payments | Registro de pagos |
| Usuarios | /admin/users | Usuarios del sistema |
| Roles y permisos | /admin/roles-permissions | Permisos del sistema |
| Dashboard RRHH | /dashboard o /home | Widgets de RRHH |

Nota: las rutas deben confirmarse durante la prueba real en navegador.

---

## Acciones principales

| Acción | Quién debería poder hacerla | Resultado esperado |
|---|---|---|
| Crear trabajador | rrhh_demo, hr_demo, admin_demo | Trabajador guardado |
| Editar trabajador | rrhh_demo, hr_demo, admin_demo | Datos actualizados |
| Crear puesto | rrhh_demo, hr_demo, admin_demo | Puesto guardado |
| Registrar pago | rrhh_demo, hr_demo, admin_demo | Pago registrado |
| Revisar obligaciones | rrhh_demo, hr_demo, gerencia_demo | Información visible |
| Revisar usuarios | rrhh_demo, admin_demo | Usuarios visibles |
| Cambiar roles | admin_demo | Solo admin debe hacerlo |

---

## Flujo de prueba 1: crear trabajador

Usuario recomendado:

- rrhh_demo
- hr_demo

Pasos:

1. Iniciar sesión.
2. Entrar a Personal.
3. Crear trabajador nuevo.
4. Completar datos principales.
5. Asociar puesto si corresponde.
6. Guardar.
7. Buscar el trabajador creado.
8. Abrir o editar su ficha.

Resultado esperado:

- El trabajador se guarda correctamente.
- Se puede buscar.
- Se puede editar.
- El puesto queda asociado si aplica.

| Punto | Estado | Observación |
|---|---|---|
| Formulario carga correctamente | Pendiente | |
| Trabajador guarda correctamente | Pendiente | |
| Búsqueda funciona | Pendiente | |
| Puesto asociado correctamente | Pendiente | |

---

## Flujo de prueba 2: puestos de trabajo

Usuario recomendado:

- rrhh_demo
- hr_demo

Pasos:

1. Entrar a Puestos.
2. Crear puesto nuevo.
3. Completar nombre, descripción y datos necesarios.
4. Guardar.
5. Buscar el puesto.
6. Asociarlo a un trabajador.

Resultado esperado:

- El puesto se guarda correctamente.
- Se puede editar.
- El puesto queda disponible para trabajadores.

| Punto | Estado | Observación |
|---|---|---|
| Lista de puestos carga | Pendiente | |
| Puesto guarda correctamente | Pendiente | |
| Edición funciona | Pendiente | |
| Se puede asociar a trabajador | Pendiente | |

---

## Flujo de prueba 3: pagos al personal

Usuario recomendado:

- rrhh_demo
- hr_demo

Pasos:

1. Entrar a Pagos al personal.
2. Seleccionar trabajador.
3. Registrar monto.
4. Registrar fecha y concepto.
5. Guardar pago.
6. Revisar resumen mensual.
7. Validar si impacta en egresos o finanzas.

Resultado esperado:

- El pago se guarda correctamente.
- Aparece en el historial del trabajador.
- El resumen mensual se actualiza.
- Si está conectado con finanzas, debe reflejarse como egreso.

| Punto | Estado | Observación |
|---|---|---|
| Formulario de pago carga | Pendiente | |
| Pago guarda correctamente | Pendiente | |
| Resumen mensual actualiza | Pendiente | |
| Impacto financiero correcto | Pendiente | |

---

## Flujo de prueba 4: obligaciones y descuentos

Usuario recomendado:

- rrhh_demo
- hr_demo
- gerencia_demo

Pasos:

1. Entrar a obligaciones del trabajador si existe la opción.
2. Crear obligación o descuento.
3. Asociarla a un trabajador.
4. Registrar pago o liquidación.
5. Revisar saldo pendiente.
6. Revisar resumen.

Resultado esperado:

- La obligación queda registrada.
- Se puede pagar o descontar.
- El saldo queda claro.
- Gerencia puede revisar el estado.

| Punto | Estado | Observación |
|---|---|---|
| Obligación guarda correctamente | Pendiente | |
| Pago o descuento funciona | Pendiente | |
| Saldo se actualiza | Pendiente | |
| Resumen es claro | Pendiente | |

---

## Flujo de prueba 5: usuarios y roles desde RRHH

Usuario recomendado:

- rrhh_demo
- admin_demo

Pasos:

1. Entrar a Usuarios.
2. Revisar usuarios existentes.
3. Crear usuario si corresponde.
4. Asociar usuario a trabajador si aplica.
5. Revisar rol asignado.
6. Validar que RRHH no pueda dar permisos críticos si no corresponde.

Resultado esperado:

- Los usuarios se muestran correctamente.
- Los roles son claros.
- Solo admin debe cambiar permisos críticos.
- RRHH debe poder gestionar personal sin romper seguridad.

| Punto | Estado | Observación |
|---|---|---|
| Usuarios visibles | Pendiente | |
| Crear usuario funciona si aplica | Pendiente | |
| Rol visible y entendible | Pendiente | |
| Permisos críticos protegidos | Pendiente | |

---

## Validación de permisos

| Usuario | Debe acceder | No debe acceder |
|---|---|---|
| rrhh_demo | Personal, puestos, pagos, obligaciones | Finanzas sensibles si no corresponde |
| hr_demo | Personal, puestos, pagos, obligaciones | Roles críticos |
| gerencia_demo | Resumen de personal y pagos | Edición operativa innecesaria |
| oper_demo | No debería gestionar RRHH | Personal y pagos |
| conta_demo | Ver impacto financiero si corresponde | Editar trabajadores |
| readonly_demo | Consultar si está permitido | Crear, editar o borrar trabajadores |

---

## Capturas necesarias

Guardar capturas en:

- ~/Projects/eco-agua-workspace/screenshots/rrhh/

Capturas sugeridas:

| Archivo | Pantalla |
|---|---|
| rrhh-01-personal.png | Lista de personal |
| rrhh-02-form-trabajador.png | Crear o editar trabajador |
| rrhh-03-puestos.png | Lista de puestos |
| rrhh-04-pagos.png | Pagos al personal |
| rrhh-05-obligaciones.png | Obligaciones o descuentos |
| rrhh-06-usuarios.png | Usuarios relacionados |

Para agregar una imagen al Wiki:

![Personal](images/rrhh-01-personal.png)

---

## Problemas encontrados

| Fecha | Usuario | Problema | Estado | Observación |
|---|---|---|---|---|
| Pendiente | - | Completar durante pruebas | Pendiente | |

---

## Mejoras posibles

| Prioridad | Mejora | Motivo |
|---|---|---|
| Alta | Ficha completa del trabajador | Centraliza datos laborales |
| Alta | Resumen mensual de pagos más claro | Ayuda a controlar planilla interna |
| Alta | Conectar pagos con egresos | Evita duplicar registros |
| Media | Alertas de obligaciones pendientes | Mejora control de descuentos |
| Media | Historial laboral del trabajador | Facilita seguimiento |
| Media | Permisos separados para RRHH | Evita accesos indebidos |

