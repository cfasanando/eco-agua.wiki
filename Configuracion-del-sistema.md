# Configuracion del sistema

## ¿Para qué sirve?

El módulo de configuración permite administrar los parámetros generales del sistema, usuarios, roles, permisos, módulos activos y ajustes visuales o comerciales del negocio.

Sirve para:

- Administrar usuarios.
- Administrar roles.
- Administrar permisos.
- Activar o desactivar módulos.
- Configurar datos del negocio.
- Configurar parámetros visuales.
- Revisar perfiles de cliente o empresa.
- Controlar accesos sensibles del sistema.

---

## Usuarios que deben probar este módulo

| Usuario | Rol | Objetivo de prueba |
|---|---|---|
| admin | ADMIN | Validar acceso total |
| admin_demo | ADMIN | Validar configuración general |
| gerencia_demo | ADMIN_PRINC | Revisar configuración de alto nivel |
| owner_demo | ROLE_OWNER | Validar rol dueño |
| readonly_demo | ROLE_READONLY | Validar que no pueda modificar |

---

## Rutas o pantallas relacionadas

| Pantalla | Ruta probable | Uso |
|---|---|---|
| Configuración de plataforma | /admin/platform-settings | Parámetros generales |
| Usuarios | /admin/users | Gestión de usuarios |
| Roles y permisos | /admin/roles-permissions | Gestión de accesos |
| Módulos del sistema | /admin/system-modules | Activar o desactivar módulos |
| Perfiles de cliente | /admin/client-profiles | Perfiles comerciales |
| Dashboard widgets | /admin/dashboard-widgets | Configurar widgets por rol |
| Datos visuales del negocio | /admin/platform-settings | Logos, textos, colores o datos públicos |

Nota: las rutas deben confirmarse durante la prueba real en navegador.

---

## Acciones principales

| Acción | Quién debería poder hacerla | Resultado esperado |
|---|---|---|
| Crear usuario | admin_demo, owner_demo | Usuario guardado |
| Editar usuario | admin_demo, owner_demo | Usuario actualizado |
| Activar o desactivar usuario | admin_demo, owner_demo | Estado actualizado |
| Asignar rol | admin_demo, owner_demo | Rol aplicado correctamente |
| Revisar permisos | admin_demo, owner_demo | Permisos visibles |
| Cambiar permisos | admin_demo, owner_demo | Permisos guardados |
| Activar módulo | admin_demo, owner_demo | Módulo visible |
| Desactivar módulo | admin_demo, owner_demo | Módulo oculto o bloqueado |
| Cambiar parámetros públicos | admin_demo, owner_demo | Portal actualizado |

---

## Flujo de prueba 1: usuarios

Usuario recomendado:

- admin_demo
- owner_demo

Pasos:

1. Iniciar sesión.
2. Entrar a Usuarios.
3. Revisar usuarios existentes.
4. Crear usuario nuevo de prueba.
5. Asignar rol.
6. Guardar.
7. Cerrar sesión.
8. Iniciar sesión con el usuario creado.
9. Validar acceso según rol.

Resultado esperado:

- El usuario se crea correctamente.
- El usuario puede iniciar sesión.
- El rol asignado controla lo que puede ver.
- No debe acceder a módulos no permitidos.

| Punto | Estado | Observación |
|---|---|---|
| Lista de usuarios carga | Pendiente | |
| Usuario guarda correctamente | Pendiente | |
| Rol se asigna correctamente | Pendiente | |
| Login del usuario funciona | Pendiente | |
| Acceso respeta el rol | Pendiente | |

---

## Flujo de prueba 2: roles y permisos

Usuario recomendado:

- admin_demo
- owner_demo

Pasos:

1. Entrar a Roles y permisos.
2. Revisar lista de roles.
3. Seleccionar un rol no crítico.
4. Activar o desactivar un permiso de prueba.
5. Guardar.
6. Entrar con un usuario de ese rol.
7. Validar si el permiso cambió.
8. Revertir el cambio.

Resultado esperado:

- Los roles se muestran claramente.
- Los permisos se guardan correctamente.
- El acceso cambia según el permiso.
- Se puede revertir sin romper el sistema.

| Punto | Estado | Observación |
|---|---|---|
| Roles visibles | Pendiente | |
| Permisos visibles | Pendiente | |
| Cambio de permiso guarda | Pendiente | |
| Acceso cambia correctamente | Pendiente | |
| Se puede revertir | Pendiente | |

---

## Flujo de prueba 3: módulos activos

Usuario recomendado:

- admin_demo
- owner_demo
- gerencia_demo

Pasos:

1. Entrar a Módulos del sistema.
2. Revisar módulos activos.
3. Desactivar un módulo de prueba si es seguro.
4. Guardar.
5. Revisar menú lateral.
6. Validar que el módulo se oculte o bloquee.
7. Reactivar el módulo.
8. Validar que vuelva a aparecer.

Resultado esperado:

- Los módulos activos se muestran correctamente.
- Al desactivar un módulo, debe ocultarse o bloquearse.
- Al reactivar, debe volver a estar disponible.
- No debe romper el dashboard.

| Punto | Estado | Observación |
|---|---|---|
| Lista de módulos carga | Pendiente | |
| Desactivar módulo funciona | Pendiente | |
| Menú respeta el cambio | Pendiente | |
| Dashboard no se rompe | Pendiente | |
| Reactivar funciona | Pendiente | |

---

## Flujo de prueba 4: configuración visual y pública

Usuario recomendado:

- admin_demo
- owner_demo
- marketing_demo

Pasos:

1. Entrar a Configuración de plataforma.
2. Revisar nombre del negocio.
3. Revisar logo o imágenes.
4. Revisar textos públicos.
5. Cambiar un texto menor de prueba.
6. Guardar.
7. Abrir portal público.
8. Validar que el cambio se vea.
9. Revertir si solo era prueba.

Resultado esperado:

- La configuración se guarda.
- El portal público refleja los cambios.
- El sistema mantiene la identidad visual del negocio.

| Punto | Estado | Observación |
|---|---|---|
| Configuración carga | Pendiente | |
| Cambio guarda correctamente | Pendiente | |
| Portal público actualiza | Pendiente | |
| Se puede revertir | Pendiente | |

---

## Flujo de prueba 5: widgets del dashboard

Usuario recomendado:

- admin_demo
- owner_demo
- gerencia_demo

Pasos:

1. Entrar a configuración de widgets.
2. Seleccionar un rol.
3. Revisar widgets activos.
4. Activar o desactivar un widget de prueba.
5. Guardar.
6. Entrar con usuario del rol.
7. Revisar dashboard.
8. Revertir cambio.

Resultado esperado:

- Cada rol debe ver widgets útiles para su área.
- El dashboard no debe mostrar información sensible a roles básicos.
- La configuración debe guardarse correctamente.

| Punto | Estado | Observación |
|---|---|---|
| Configuración de widgets carga | Pendiente | |
| Widgets por rol visibles | Pendiente | |
| Cambio guarda | Pendiente | |
| Dashboard respeta cambio | Pendiente | |
| No muestra datos sensibles | Pendiente | |

---

## Validación de permisos

| Usuario | Debe acceder | No debe acceder |
|---|---|---|
| admin | Todo | - |
| admin_demo | Todo o casi todo | - |
| owner_demo | Configuración general y gerencial | - |
| gerencia_demo | Configuración de alto nivel si corresponde | Cambios técnicos peligrosos si no aplica |
| rrhh_demo | Usuarios si corresponde | Permisos críticos |
| oper_demo | No debería acceder | Configuración, roles, permisos |
| mkt_demo | Configuración pública si corresponde | Roles y permisos |
| conta_demo | Configuración financiera si corresponde | Configuración técnica |
| readonly_demo | Consultar si está permitido | Crear, editar o borrar configuración |

---

## Capturas necesarias

Guardar capturas en:

- ~/Projects/eco-agua-workspace/screenshots/configuracion/

Capturas sugeridas:

| Archivo | Pantalla |
|---|---|
| configuracion-01-platform-settings.png | Configuración de plataforma |
| configuracion-02-usuarios.png | Usuarios |
| configuracion-03-form-usuario.png | Crear o editar usuario |
| configuracion-04-roles-permisos.png | Roles y permisos |
| configuracion-05-modulos.png | Módulos del sistema |
| configuracion-06-widgets-dashboard.png | Widgets por rol |

Para agregar una imagen al Wiki:

![Usuarios](images/configuracion-02-usuarios.png)

---

## Riesgos importantes

| Riesgo | Cuidado |
|---|---|
| Cambiar permisos de ADMIN | Puede bloquear acceso completo |
| Desactivar módulos base | Puede ocultar pantallas necesarias |
| Cambiar configuración pública | Puede afectar portal del cliente |
| Borrar usuarios demo | Dificulta pruebas por rol |
| Cambiar contraseñas sin anotar | Puede impedir continuar pruebas |

---

## Reglas recomendadas

1. No probar cambios peligrosos con el usuario admin principal.
2. Usar admin_demo u owner_demo para pruebas.
3. Antes de cambiar permisos, tomar captura.
4. Después de probar, revertir cambios temporales.
5. No borrar roles existentes.
6. No borrar usuarios demo.
7. No mezclar pruebas de permisos con pruebas de ventas o finanzas.

---

## Problemas encontrados

| Fecha | Usuario | Problema | Estado | Observación |
|---|---|---|---|---|
| Pendiente | - | Completar durante pruebas | Pendiente | |

---

## Mejoras posibles

| Prioridad | Mejora | Motivo |
|---|---|---|
| Alta | Ayuda dentro de roles y permisos | Evita errores al configurar accesos |
| Alta | Botón para restaurar permisos por defecto | Reduce riesgo de bloquear usuarios |
| Alta | Confirmación antes de desactivar módulos | Evita ocultar módulos por accidente |
| Media | Historial de cambios de configuración | Permite auditar quién cambió qué |
| Media | Vista clara de permisos por usuario | Facilita pruebas |
| Media | Modo solo lectura para auditor | Evita cambios accidentales |

