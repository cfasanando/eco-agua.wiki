# Marketing

## ¿Para qué sirve?

El módulo de marketing permite planificar, crear y revisar acciones comerciales para promocionar productos y mejorar la presencia del negocio.

Sirve para:

- Crear promociones.
- Administrar campañas.
- Publicar entradas de blog.
- Registrar ideas de contenido.
- Planificar publicaciones mensuales.
- Revisar acciones realizadas.
- Gestionar productos destacados.
- Apoyar el catálogo público y las ventas por WhatsApp.

---

## Usuarios que deben probar este módulo

| Usuario | Rol | Objetivo de prueba |
|---|---|---|
| admin_demo | ADMIN | Validar acceso completo |
| mkt_demo | ADMIN_MKT | Validar operación de marketing |
| marketing_demo | ROLE_MARKETING | Validar rol moderno de marketing |
| gerencia_demo | ADMIN_PRINC | Revisar resultados y campañas |
| readonly_demo | ROLE_READONLY | Validar consulta sin edición |

---

## Rutas o pantallas relacionadas

| Pantalla | Ruta probable | Uso |
|---|---|---|
| Marketing principal | /marketing/admin | Acceso general al módulo |
| Campañas | /marketing/admin/campaigns | Calendario o campañas |
| Ideas de contenido | /marketing/admin/ideas | Banco de ideas |
| Plan de publicaciones | /marketing/admin/publication-plan | Plan mensual |
| Estrategia marketing | /marketing/admin/strategy | Matriz o estrategia |
| Reporte de acciones | /marketing/admin/actions-report | Seguimiento de acciones |
| Testimonios | /marketing/admin/testimonials | Gestión de testimonios |
| Promociones | /admin/promotions | Promociones comerciales |
| Blog admin | /admin/blog | Entradas de blog |
| Catálogo público | /catalogo | Validación pública |

Nota: las rutas deben confirmarse durante la prueba real en navegador.

---

## Acciones principales

| Acción | Quién debería poder hacerla | Resultado esperado |
|---|---|---|
| Crear promoción | mkt_demo, marketing_demo, admin_demo | Promoción guardada |
| Editar promoción | mkt_demo, marketing_demo, admin_demo | Promoción actualizada |
| Publicar promoción | mkt_demo, marketing_demo, admin_demo | Promoción visible si está activa |
| Crear entrada de blog | mkt_demo, marketing_demo, admin_demo | Blog guardado |
| Ver blog público | visitante, mkt_demo, admin_demo | Entrada visible |
| Crear idea de contenido | mkt_demo, marketing_demo | Idea registrada |
| Crear plan mensual | mkt_demo, marketing_demo | Publicación planificada |
| Registrar acción realizada | mkt_demo, marketing_demo | Acción registrada |
| Revisar campañas | gerencia_demo, mkt_demo | Información visible |

---

## Flujo de prueba 1: crear promoción

Usuario recomendado:

- mkt_demo
- marketing_demo

Pasos:

1. Iniciar sesión.
2. Entrar a Promociones.
3. Crear una promoción nueva.
4. Completar nombre, descripción, fechas y estado.
5. Asociar producto si corresponde.
6. Guardar.
7. Revisar la lista de promociones.
8. Abrir el catálogo público.
9. Validar si la promoción aparece correctamente.

Resultado esperado:

- La promoción se guarda.
- Se puede editar.
- Si está activa, debe aparecer en el catálogo público o sección correspondiente.
- Si está inactiva, no debe mostrarse al cliente.

| Punto | Estado | Observación |
|---|---|---|
| Formulario carga correctamente | Pendiente | |
| Promoción guarda correctamente | Pendiente | |
| Promoción aparece en listado | Pendiente | |
| Promoción visible en público si aplica | Pendiente | |

---

## Flujo de prueba 2: crear blog

Usuario recomendado:

- mkt_demo
- marketing_demo

Pasos:

1. Iniciar sesión.
2. Entrar al administrador de blog.
3. Crear una entrada nueva.
4. Completar título, resumen y contenido.
5. Guardar.
6. Revisar listado de blog.
7. Abrir blog público.
8. Validar que la entrada se vea correctamente.

Resultado esperado:

- El blog se guarda correctamente.
- Se muestra en el administrador.
- Se muestra en la parte pública si está publicado.
- El contenido se ve ordenado y entendible.

| Punto | Estado | Observación |
|---|---|---|
| Formulario carga correctamente | Pendiente | |
| Blog guarda correctamente | Pendiente | |
| Blog aparece en listado admin | Pendiente | |
| Blog aparece en público | Pendiente | |

---

## Flujo de prueba 3: ideas y plan de publicaciones

Usuario recomendado:

- mkt_demo
- marketing_demo

Pasos:

1. Entrar a Ideas de contenido.
2. Crear una idea nueva.
3. Guardar.
4. Entrar al Plan de publicaciones.
5. Crear una publicación mensual.
6. Asociar producto, campaña o idea si corresponde.
7. Guardar.
8. Revisar si queda registrada en el plan.

Resultado esperado:

- La idea queda guardada.
- El plan mensual se registra correctamente.
- Marketing puede organizar publicaciones sin usar documentos externos.

| Punto | Estado | Observación |
|---|---|---|
| Idea guarda correctamente | Pendiente | |
| Plan carga correctamente | Pendiente | |
| Publicación guarda correctamente | Pendiente | |
| Información queda entendible | Pendiente | |

---

## Flujo de prueba 4: reporte de acciones

Usuario recomendado:

- mkt_demo
- marketing_demo
- gerencia_demo

Pasos:

1. Entrar a Reporte de acciones.
2. Registrar una acción realizada.
3. Indicar canal, fecha, objetivo o resultado.
4. Guardar.
5. Revisar el resumen.
6. Entrar con gerencia_demo.
7. Validar si gerencia puede revisar el avance.

Resultado esperado:

- Las acciones de marketing quedan registradas.
- Gerencia puede revisar qué se hizo.
- El módulo ayuda a medir esfuerzo comercial.

| Punto | Estado | Observación |
|---|---|---|
| Reporte carga correctamente | Pendiente | |
| Acción guarda correctamente | Pendiente | |
| Gerencia puede revisar | Pendiente | |
| Información sirve para seguimiento | Pendiente | |

---

## Validación de permisos

| Usuario | Debe acceder | No debe acceder |
|---|---|---|
| mkt_demo | Marketing, promociones, blog, campañas | Finanzas sensibles, roles críticos |
| marketing_demo | Marketing, contenido, catálogo | Configuración técnica |
| gerencia_demo | Revisar campañas y resultados | Edición operativa innecesaria |
| oper_demo | Catálogo o promociones visibles si corresponde | Administrar marketing |
| conta_demo | No necesita marketing operativo | Crear campañas o blog |
| readonly_demo | Consultar si está permitido | Crear, editar o borrar contenido |

---

## Capturas necesarias

Guardar capturas en:

- ~/Projects/eco-agua-workspace/screenshots/marketing/

Capturas sugeridas:

| Archivo | Pantalla |
|---|---|
| marketing-01-menu.png | Acceso al módulo |
| marketing-02-promociones.png | Lista de promociones |
| marketing-03-form-promocion.png | Formulario de promoción |
| marketing-04-blog.png | Administrador de blog |
| marketing-05-ideas.png | Banco de ideas |
| marketing-06-plan-publicaciones.png | Plan mensual |
| marketing-07-reporte-acciones.png | Reporte de acciones |
| marketing-08-catalogo-publico.png | Validación pública |

Para agregar una imagen al Wiki:

![Promociones](images/marketing-02-promociones.png)

---

## Problemas encontrados

| Fecha | Usuario | Problema | Estado | Observación |
|---|---|---|---|---|
| Pendiente | - | Completar durante pruebas | Pendiente | |

---

## Mejoras posibles

| Prioridad | Mejora | Motivo |
|---|---|---|
| Alta | Conectar promociones con catálogo público | Hace visible el trabajo de marketing |
| Alta | Mejorar vista de calendario de campañas | Ayuda a planificar por fechas |
| Alta | Agregar ayuda dentro de cada pantalla | Facilita uso por usuarios no técnicos |
| Media | Agregar estado de publicaciones | Permite saber si está pendiente, publicado o vencido |
| Media | Agregar métricas simples | Ayuda a medir resultados |
| Media | Generar ideas rápidas de contenido | Acelera publicaciones para redes |

