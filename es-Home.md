# Bloguero

Aplicación de escritorio (GTK 4 + PyGObject, interfaz en español e inglés) para gestionar un blog de
Blogger: entradas, borradores, programación y un editor visual enriquecido, todo sin pasar por el
navegador.

---

## 🚀 Visión general

Bloguero inicia sesión con tu cuenta de Google (cliente OAuth propio, creado por ti en Google Cloud) y te
deja listar, crear, editar, publicar y borrar entradas de cualquiera de tus blogs. Guarda una caché local
en SQLite para cargar al instante y seguir trabajando sin conexión, y avisa si una entrada cambió en
Blogger desde otro sitio antes de dejarte sobrescribirla. Es una herramienta personal: no hay servidor ni
cuenta compartida, todo ocurre en tu equipo con tus propias credenciales.

---

## 🌟 Características principales

- **Editor enriquecido (WYSIWYG)** nativo en GTK: negrita, cursiva, subrayado, tachado, títulos, listas
  (con viñetas, numeradas y de tareas), cita, código, enlaces, color de texto e **imágenes** (subidas a
  Catbox, con tamaño, alineación y pie de foto ajustables) — sin depender de WebKit ni de Markdown.
- **Programación de publicación**: elige fecha y hora; Blogger publica la entrada él mismo al llegar el
  momento.
- **Caché local y trabajo sin conexión**, con detección de conflictos si la entrada cambió en otro sitio.
- **Filtros de estado** (publicadas / borradores / programadas) y selector de blog si tienes varios.
- **Interfaz en español e inglés**, con el flujo de traducción documentado para añadir más idiomas, e
  **idioma y tema (claro/oscuro) configurables** desde Preferencias.

---

## 📘 Documentación

1. [Descripción del producto](es-01-1-descripcion-producto)
2. [Interfaz de usuario](es-01-2-interfaz-usuario)
3. [Especificaciones técnicas](es-01-3-especificaciones-tecnicas)
4. [Instalación y configuración](es-01-4-instalacion-configuracion)
5. [Guía de uso](es-01-5-guia-uso)
6. [Estructura de archivos](es-01-6-estructura-archivos)
7. [Solución de problemas](es-01-7-solucion-problemas)
8. [Glosario](es-01-8-glosario)
9. [Historial de versiones](es-01-9-historial-versiones)

---

## 🛠️ Primeros pasos

1. **Google Cloud**: crea tu cliente OAuth antes de nada, es obligatorio — ver
   [Instalación y configuración](es-01-4-instalacion-configuracion).
2. **Instalación**: el resto de la instalación, en la misma página.
3. **Uso básico**: consulta la [Guía de uso](es-01-5-guia-uso).

---

## 🤝 Contribuir

El proyecto es personal, pero el código es público. Los informes de fallos y las propuestas pueden
abrirse como [issues en GitHub](https://github.com/seguidodoblado/bloguero/issues).

---

## 📄 Licencia

Este proyecto se distribuye bajo la GNU General Public License, versión 3 o posterior (`COPYING` en el repositorio).

---

## ❓ ¿Necesitas ayuda?

1. Consulta [Solución de problemas](es-01-7-solucion-problemas).
2. Revisa el [Glosario](es-01-8-glosario) para los términos técnicos.
3. Abre un issue en el repositorio si no encuentras respuesta.

---

## 📅 Historial de versiones

Consulta [Historial de versiones](es-01-9-historial-versiones) o el `CHANGELOG.md` completo del
repositorio.

---

**Última actualización**: 2026-12-22
