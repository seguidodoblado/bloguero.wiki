# Historial de versiones

Este es un resumen de los hitos principales. El detalle completo está en
[`CHANGELOG.md`](https://github.com/seguidodoblado/bloguero/blob/main/CHANGELOG.md) del repositorio.

## Versión actual: 0.1.1 (2026-10-01)

Corrige dos problemas detectados tras publicar la 0.1.0:

- El botón "Aplicar y reiniciar" de Preferencias no reiniciaba la app instalada (se cerraba y había que
  volver a abrirla a mano); el idioma y el tema elegidos sí quedaban guardados correctamente.
- El interruptor de "Programar publicación" apenas se distinguía en tema oscuro (Mint-Y-Dark); pasa de
  casilla a interruptor.

## 0.1.0 (2026-10-01)

Primera versión funcional, con los seis hitos del blueprint original completados:

- **Login y datos**: autenticación OAuth de escritorio con libsecret, selector de blog, listado de
  entradas con filtros de estado (publicadas/borradores/programadas).
- **Edición**: crear, editar, publicar, volver a borrador y borrar (con confirmación) entradas; etiquetas
  y programación de publicación con fecha y hora.
- **Editor enriquecido (WYSIWYG)** nativo en GTK (negrita, cursiva, subrayado, tachado, títulos, listas,
  cita, código, enlaces, color de texto), con serialización directa a/desde el HTML de la API de Blogger
  — sin Markdown ni WebKit de por medio.
- **Caché local y trabajo sin conexión**: carga instantánea desde SQLite, cambios sin guardar
  persistidos al instante (`dirty`), detección de conflictos si la entrada cambió en Blogger desde otro
  sitio, y manejo correcto de errores de red sin crashear.
- **Internacionalización**: interfaz completa en español e inglés vía `gettext`, con flujo de extracción
  y compilación de traducciones documentado y reutilizable en otros proyectos.
- **Preferencias de idioma y tema**: selector Sistema/Español/English y Sistema/Claro/Oscuro, aplicados
  reiniciando la app.
- **Empaquetado**: `.deb` con dependencias resueltas vía `apt` (sin `pip` ni entorno virtual en tiempo de
  ejecución).

Ver también: [Solución de problemas](es-01-7-solucion-problemas).
