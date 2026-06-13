# Problemas conocidos

Esta página sirve para registrar errores, comportamientos extraños, pantallas que no cargan, problemas de permisos o mejoras detectadas durante las pruebas.

La idea es no perder ningún detalle mientras se prueba el sistema módulo por módulo.

---

## Estados sugeridos

| Estado | Significado |
|---|---|
| Pendiente | Detectado, aún no revisado |
| En revisión | Se está analizando |
| Corregido | Ya fue solucionado |
| No reproducible | No se pudo repetir el error |
| Mejora futura | No es bug, pero conviene mejorarlo |
| Bloqueante | Impide usar una función importante |

---

## Prioridades sugeridas

| Prioridad | Cuándo usarla |
|---|---|
| Alta | Rompe ventas, login, pagos, stock, permisos o datos importantes |
| Media | Dificulta el uso, pero existe alternativa |
| Baja | Detalle visual, texto, orden o mejora menor |

---

## Registro general de problemas

| Fecha | Módulo | Usuario usado | Problema | Prioridad | Estado | Observación |
|---|---|---|---|---|---|---|
| Pendiente | General | - | Completar durante pruebas | Media | Pendiente | - |

---

## Problemas por permisos

Usar esta tabla cuando un usuario ve algo que no debería ver, o cuando no puede entrar a una pantalla que sí le corresponde.

| Fecha | Usuario | Rol | Pantalla | Problema | Estado | Observación |
|---|---|---|---|---|---|---|
| Pendiente | - | - | - | Completar durante pruebas | Pendiente | - |

---

## Problemas por módulo

### Ventas y pedidos

| Fecha | Usuario | Problema | Estado | Observación |
|---|---|---|---|---|
| Pendiente | - | Completar durante pruebas | Pendiente | - |

### Clientes

| Fecha | Usuario | Problema | Estado | Observación |
|---|---|---|---|---|
| Pendiente | - | Completar durante pruebas | Pendiente | - |

### Finanzas y contabilidad

| Fecha | Usuario | Problema | Estado | Observación |
|---|---|---|---|---|
| Pendiente | - | Completar durante pruebas | Pendiente | - |

### Marketing

| Fecha | Usuario | Problema | Estado | Observación |
|---|---|---|---|---|
| Pendiente | - | Completar durante pruebas | Pendiente | - |

### Catálogo público

| Fecha | Usuario | Problema | Estado | Observación |
|---|---|---|---|---|
| Pendiente | - | Completar durante pruebas | Pendiente | - |

### Logística y almacén

| Fecha | Usuario | Problema | Estado | Observación |
|---|---|---|---|---|
| Pendiente | - | Completar durante pruebas | Pendiente | - |

### Producción

| Fecha | Usuario | Problema | Estado | Observación |
|---|---|---|---|---|
| Pendiente | - | Completar durante pruebas | Pendiente | - |

### Recursos humanos

| Fecha | Usuario | Problema | Estado | Observación |
|---|---|---|---|---|
| Pendiente | - | Completar durante pruebas | Pendiente | - |

### Configuración del sistema

| Fecha | Usuario | Problema | Estado | Observación |
|---|---|---|---|---|
| Pendiente | - | Completar durante pruebas | Pendiente | - |

---

## Formato recomendado para reportar un problema

Cuando encuentres un error, registra mínimo:

| Dato | Ejemplo |
|---|---|
| Usuario usado | oper_demo |
| Rol | OPERARIO |
| Módulo | Ventas y pedidos |
| Pantalla | Nuevo pedido |
| Acción | Guardar pedido |
| Error | Pantalla blanca o no guarda |
| Resultado esperado | Debe guardar el pedido |
| Prioridad | Alta |
| Captura | screenshots/ventas/error-nuevo-pedido.png |

---

## Reglas para registrar problemas

1. Anotar el usuario exacto usado.
2. Anotar el módulo exacto.
3. Anotar qué acción se estaba haciendo.
4. Tomar captura si es posible.
5. Indicar si el error bloquea el trabajo.
6. No mezclar bugs con mejoras.
7. Si es mejora, moverlo al Backlog de mejoras.

