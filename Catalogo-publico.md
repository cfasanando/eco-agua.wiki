# Catalogo publico

## ¿Para qué sirve?

El catálogo público permite mostrar los productos, promociones, blog y datos de contacto del negocio sin que el cliente tenga que iniciar sesión.

Sirve para:

- Mostrar productos disponibles.
- Mostrar detalle de cada producto.
- Mostrar promociones activas.
- Llevar al cliente a WhatsApp.
- Mostrar contenido del blog.
- Mejorar la presentación comercial del negocio.
- Ayudar al posicionamiento en buscadores.

---

## Usuarios que deben probar este módulo

| Usuario | Rol | Objetivo de prueba |
|---|---|---|
| Visitante sin login | Publico | Validar experiencia del cliente |
| admin_demo | ADMIN | Validar configuración general |
| mkt_demo | ADMIN_MKT | Validar contenido comercial |
| marketing_demo | ROLE_MARKETING | Validar promociones y contenido |
| gerencia_demo | ADMIN_PRINC | Revisar presentación comercial |

---

## Rutas o pantallas relacionadas

| Pantalla | Ruta probable | Uso |
|---|---|---|
| Portada pública | / | Página inicial |
| Portal público | /portal | Entrada comercial |
| Catálogo | /catalogo | Lista de productos |
| Detalle de producto | /catalogo/producto/{id} | Información del producto |
| Blog público | /blog | Lista de entradas |
| Detalle de blog | /blog/{slug} | Contenido de blog |
| Robots | /robots.txt | SEO básico |
| Sitemap | /sitemap.xml | SEO básico |

Nota: las rutas deben confirmarse durante la prueba real en navegador.

---

## Acciones principales

| Acción | Quién debería poder hacerla | Resultado esperado |
|---|---|---|
| Ver portada | Visitante | Página carga correctamente |
| Ver catálogo | Visitante | Productos visibles |
| Filtrar productos | Visitante | Lista cambia correctamente |
| Abrir producto | Visitante | Detalle visible |
| Usar botón WhatsApp | Visitante | Abre conversación |
| Ver promociones | Visitante | Promociones activas visibles |
| Ver blog | Visitante | Entradas publicadas visibles |
| Validar SEO | admin_demo, marketing_demo | Robots y sitemap disponibles |

---

## Flujo de prueba 1: portada pública

Usuario recomendado:

- Visitante sin login

Pasos:

1. Abrir el navegador sin iniciar sesión.
2. Entrar a la portada pública.
3. Revisar logo, título, mensaje principal y botones.
4. Revisar si carga rápido.
5. Revisar si se entiende qué vende el negocio.
6. Probar en pantalla de celular si es posible.

Resultado esperado:

- La portada carga sin login.
- El mensaje comercial es claro.
- Los botones principales funcionan.
- El diseño se ve bien en escritorio y móvil.

| Punto | Estado | Observación |
|---|---|---|
| Página carga sin login | Pendiente | |
| Diseño claro | Pendiente | |
| Botones funcionan | Pendiente | |
| Se ve bien en móvil | Pendiente | |

---

## Flujo de prueba 2: catálogo de productos

Usuario recomendado:

- Visitante sin login

Pasos:

1. Entrar a /catalogo.
2. Revisar lista de productos.
3. Probar filtros si existen.
4. Abrir detalle de un producto.
5. Revisar imagen, precio, descripción y botón WhatsApp.

Resultado esperado:

- Los productos aparecen correctamente.
- Los filtros funcionan si están disponibles.
- El detalle del producto es claro.
- WhatsApp abre con mensaje útil.

| Punto | Estado | Observación |
|---|---|---|
| Catálogo carga correctamente | Pendiente | |
| Productos visibles | Pendiente | |
| Filtros funcionan | Pendiente | |
| Detalle de producto carga | Pendiente | |
| Botón WhatsApp funciona | Pendiente | |

---

## Flujo de prueba 3: promociones públicas

Usuario recomendado:

- mkt_demo
- marketing_demo
- Visitante sin login

Pasos:

1. Entrar con mkt_demo.
2. Crear o activar una promoción.
3. Salir o abrir navegador incógnito.
4. Entrar al catálogo público.
5. Verificar si la promoción aparece.
6. Desactivar la promoción.
7. Revisar que ya no aparezca si corresponde.

Resultado esperado:

- Las promociones activas se muestran.
- Las promociones inactivas no se muestran.
- El cliente entiende la oferta.

| Punto | Estado | Observación |
|---|---|---|
| Promoción activa aparece | Pendiente | |
| Promoción inactiva no aparece | Pendiente | |
| Texto de promoción claro | Pendiente | |
| Producto relacionado correcto | Pendiente | |

---

## Flujo de prueba 4: blog público

Usuario recomendado:

- mkt_demo
- marketing_demo
- Visitante sin login

Pasos:

1. Entrar con mkt_demo.
2. Crear una entrada de blog.
3. Publicarla si existe ese estado.
4. Abrir blog público.
5. Revisar listado.
6. Abrir detalle.
7. Revisar título, texto e imagen.

Resultado esperado:

- El blog aparece públicamente.
- El detalle carga correctamente.
- El contenido ayuda a vender o informar.

| Punto | Estado | Observación |
|---|---|---|
| Blog público carga | Pendiente | |
| Entrada aparece en listado | Pendiente | |
| Detalle carga correctamente | Pendiente | |
| Contenido se ve ordenado | Pendiente | |

---

## Flujo de prueba 5: SEO básico

Usuario recomendado:

- admin_demo
- marketing_demo

Pasos:

1. Abrir /robots.txt.
2. Abrir /sitemap.xml.
3. Revisar título de la página.
4. Revisar descripción de la página.
5. Revisar que el catálogo tenga textos claros.

Resultado esperado:

- robots.txt carga.
- sitemap.xml carga.
- Las páginas tienen título entendible.
- Las descripciones ayudan al posicionamiento.

| Punto | Estado | Observación |
|---|---|---|
| robots.txt carga | Pendiente | |
| sitemap.xml carga | Pendiente | |
| Títulos correctos | Pendiente | |
| Descripciones correctas | Pendiente | |

---

## Validación de permisos

| Usuario | Debe acceder | No debe acceder |
|---|---|---|
| Visitante | Portada, catálogo, detalle, blog | Panel administrativo |
| mkt_demo | Administrar contenido comercial | Finanzas sensibles |
| marketing_demo | Promociones, blog, catálogo | Configuración técnica |
| admin_demo | Todo | - |
| readonly_demo | Consultar si corresponde | Editar contenido |

---

## Capturas necesarias

Guardar capturas en:

- ~/Projects/eco-agua-workspace/screenshots/catalogo-publico/

Capturas sugeridas:

| Archivo | Pantalla |
|---|---|
| catalogo-01-portada.png | Portada pública |
| catalogo-02-lista-productos.png | Catálogo |
| catalogo-03-filtros.png | Filtros del catálogo |
| catalogo-04-detalle-producto.png | Detalle de producto |
| catalogo-05-whatsapp.png | Botón WhatsApp |
| catalogo-06-promociones.png | Promociones visibles |
| catalogo-07-blog.png | Blog público |
| catalogo-08-mobile.png | Vista móvil |

Para agregar una imagen al Wiki:

![Catalogo publico](images/catalogo-02-lista-productos.png)

---

## Problemas encontrados

| Fecha | Usuario | Problema | Estado | Observación |
|---|---|---|---|---|
| Pendiente | - | Completar durante pruebas | Pendiente | |

---

## Mejoras posibles

| Prioridad | Mejora | Motivo |
|---|---|---|
| Alta | Mejorar filtros tipo tienda online | Facilita encontrar productos |
| Alta | Mejorar detalle de producto | Ayuda a vender por WhatsApp |
| Alta | Agregar imágenes reales de productos | Da más confianza |
| Media | Agregar productos relacionados | Aumenta ventas |
| Media | Agregar recetas o consejos por producto | Mejora contenido comercial |
| Media | Mejorar SEO por producto | Ayuda a aparecer en buscadores |

