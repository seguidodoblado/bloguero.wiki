# Especificaciones técnicas

## Autenticación

OAuth 2.0 de escritorio (flujo *loopback*: Google abre el navegador del sistema y recibe el código en
`http://localhost:<puerto>`), con el scope `https://www.googleapis.com/auth/blogger`. El refresh token se
guarda en libsecret a través de `keyring`, nunca en un archivo en claro. Si el token guardado deja de ser
válido (`invalid_grant`/`RefreshError`), se borra automáticamente y la aplicación vuelve a la pantalla de
login.

Mientras el consentimiento OAuth esté en modo *Testing* en Google Cloud, el refresh token caduca a los 7
días, sea cual sea el uso que se le dé a la aplicación — es una limitación de Google, no de Bloguero. Publicar la app (*En producción*, sin verificación) la elimina. Qué datos
trata la aplicación y dónde los guarda está en la [política de privacidad](https://github.com/seguidodoblado/bloguero/blob/main/PRIVACY.md).

## Cliente de la API de Blogger (v3)

`BloggerClient` (`api.py`) envuelve `google-api-python-client`:

- `list_my_blogs()` — `blogs().listByUser(userId="self")`.
- `list_posts(blog_id, statuses)` — `posts().list()`, paginado, con `fetchBodies=True` para traer el HTML
  completo de cada entrada en el listado.
- `get_post(blog_id, post_id)` — `posts().get(..., view="AUTHOR")`; el `view=AUTHOR` es necesario para
  poder leer borradores y entradas programadas por su ID (sin él, la API devuelve 404 para cualquier cosa
  que no esté publicada).
- `create_post` / `update_post` / `publish_post` (admite `publish_date` para programar) / `revert_post` /
  `delete_post`.
- Reintentos automáticos con espera creciente (hasta 3 intentos) ante errores 429 y 5xx.

## Editor enriquecido (WYSIWYG)

`RichTextEditor` (`ui/rich_text.py`) es un `Gtk.TextView` con formato aplicado mediante `Gtk.TextTag` —
sin motor HTML externo ni WebKit. Serializa en ambas direcciones:

- **A HTML** (`buffer_to_html`): recorre el buffer línea a línea (usando `get_slice()` para conservar los
  anclajes de imagen), detecta las etiquetas de bloque (título, cita, lista) y, dentro de cada línea, los
  tramos con etiquetas en línea (negrita, cursiva, subrayado, tachado, código, enlace, color) e imágenes
  (`Gtk.TextChildAnchor` serializado a `<img src="...">`), generando el HTML anidado correspondiente.
- **Desde HTML** (`html_to_buffer`): un `HTMLParser` de la biblioteca estándar recorre las etiquetas
  (`<strong>`, `<em>`, `<u>`, `<s>`, `<code>`, `<a href>`, `<span style="color:...">`, `<img>`,
  `<h1>`/`<h2>`, `<blockquote>`, `<ul>`/`<ol>`/`<li>`) y va aplicando los `Gtk.TextTag` correspondientes
  (o creando anclajes `Gtk.TextChildAnchor` para las imágenes) mientras inserta el texto. El espacio en
  blanco puramente estructural entre etiquetas (indentado de un HTML "bonito") se ignora para no insertar
  saltos de línea falsos.

El HTML que entra y sale de este editor es exactamente el que espera y devuelve la API de Blogger: no hay
Markdown de por medio en ningún punto del flujo de guardado.

## Subida de imágenes (Catbox)

`catbox.py` sube imágenes directamente a `https://catbox.moe/user/api.php` mediante una petición `POST`
`multipart/form-data` (`reqtype=fileupload`, `fileToUpload`, `User-Agent: Bloguero`), siguiendo el mismo
modelo que Telegraph Writer:

- Admite únicamente **JPG, JPEG, PNG y GIF**, hasta **200 MB**.
- La subida se ejecuta en un hilo en segundo plano (`threading.Thread`) para no congelar la interfaz;
  mientras dura, el botón de insertar imagen queda desactivado y se muestra «Subiendo imagen…».
- Al completarse, se inserta `<img src="https://files.catbox.moe/...">` (sin el nombre local del archivo
  en `alt`) en la posición del cursor, mostrando la miniatura con `Gtk.Picture` a partir del archivo local.
- Las imágenes que ya venían en el HTML de Blogger se muestran como un marcador compacto (`Imagen: ...`)
  sin descargarlas automáticamente desde servidores externos.
- `imagecache.py` guarda una copia reducida (lado mayor 1024 px, PNG) de cada imagen subida en
  `~/.cache/bloguero/images/<hash de la URL>.png`, indexada por la URL de Catbox. Al reabrir una entrada,
  esa copia se usa como miniatura sin tocar la red; solo las imágenes sin copia local (por ejemplo, las
  que ya traía la entrada desde Blogger) muestran el marcador.
- Al hacer clic en una imagen insertada se abre un popover (reutilizable entre imágenes) para ajustar su
  tamaño (Pequeña 320 px, Grande 640 px —la del tamaño por defecto—, Extra grande 1024 px u Original, sin
  redimensionar), alineación (izquierda/centro/derecha, con `float` en el HTML de salida para que el
  texto la rodee en el blog, no en el editor) y un pie de foto (se serializa como la tabla
  `tr-caption-container` que usa Blogger) y texto alternativo (`alt`). El popover cuelga del `Gtk.TextView`,
  no de la imagen, y la posición del clic (no el área completa del `Gtk.TextChildAnchor`) decide si se abre
  el menú de la imagen o se coloca el cursor.

## Caché local y trabajo sin conexión

SQLite (`store.py`), tablas `blogs` y `posts` (columnas: `id`, `blog_id`, `title`, `labels`, `status`,
`html`, `updated`, `dirty`). Comportamiento:

- La lista se pinta al instante desde la caché al arrancar, y se refresca en segundo plano contra la API.
- Cada cambio en el editor (título, etiquetas o cuerpo, incluido un cambio solo de formato) de una entrada ya existente marca `dirty=1` y
  persiste el contenido en la caché local al momento, sin esperar a pulsar «Guardar».
- Si el refresco en segundo plano trae una versión más reciente del servidor para una entrada marcada
  `dirty`, se conservan los cambios locales en vez de sobrescribirlos.
- Antes de guardar una entrada existente, se compara la fecha `updated` que tenías cuando la abriste con
  la actual en el servidor; si difieren, se avisa con un diálogo y se puede elegir qué versión conservar.

## Programación de publicación

No existe un endpoint separado para "programar": se llama a `posts().publish()` con el parámetro
`publishDate` en el futuro, y Blogger pone la entrada en estado `SCHEDULED` y la publica automáticamente
él mismo cuando llega esa fecha — no requiere que Bloguero (ni el ordenador) esté encendido en ese
momento.

## Internacionalización (i18n)

`gettext`, dominio `bloguero`. El código fuente usa español como idioma de origen (los propios `msgid`
son el texto en español); el catálogo de traducción (`po/en.po`) solo hace falta para el resto de
idiomas. Ver [Instalación y configuración](es-01-4-instalacion-configuracion) para cómo compilarlo.

## Preferencias (idioma y tema)

`settings.py` lee y escribe `~/.config/bloguero/settings.json` (idioma e `dark_mode`, ambos `None` por
defecto = seguir al sistema). Al arrancar, `app.py` aplica el idioma guardado fijando la variable de
entorno `LANGUAGE` antes de `i18n.install()`, y el tema guardado con `Gtk.Settings` antes de construir la
ventana; `theme.py` deriva el nombre del tema GTK claro/oscuro preservando el acento del usuario (p. ej.
`Mint-Y-Orange` ↔ `Mint-Y-Dark-Orange`). Como toda la interfaz usa iconos simbólicos, no hace falta
sustituir iconos de color por su equivalente en oscuro.

Ambos ajustes requieren reiniciar la aplicación para aplicarse del todo. El botón "Aplicar y reiniciar"
de `ui/preferences.py` lanza un proceso nuevo de verdad (desde `/proc/self/exe`, no `sys.executable`: el
lanzador instalado hace `exec -a bloguero python3 ...`, que renombra `argv[0]` y engañaría a
`sys.executable`) y cierra el actual con `Gtk.Application.quit()`, en vez de un exec-in-place — así se
evita que el proceso reaparecido se vea a sí mismo como una instancia secundaria de la app ya registrada.

## Menú de la cabecera y «Acerca de»

`ui/window.py` construye el botón de menú de la cabecera (`Gtk.MenuButton`, icono `open-menu-symbolic`) con
un `Gio.Menu` de dos entradas que activan acciones del grupo `win`: `preferences` (abre
`ui/preferences.py`) y `about`. La acción `about` presenta un `Gtk.AboutDialog` estándar con el nombre, la
versión (`__version__`), el logotipo del tema (`bloguero`), la descripción, el enlace al repositorio, la
autoría y el copyright. La licencia usa el tipo predefinido `Gtk.License.GPL_3_0` (GPL-3.0 o posterior, la misma que declara
`pyproject.toml`), sin texto propio: GTK muestra su aviso estándar con un enlace al texto completo. La
autoría se pasa como `"Nombre <correo>"` y GTK convierte el correo en un enlace. También se añade una
sección de créditos «Servicios de terceros» con Blogger (Google) y Catbox (subida de imágenes). Los créditos de traducción
usan `translator_credits=_("translator-credits")`: es una cadena más del catálogo, y cada `po/<idioma>.po`
pone en su `msgstr` a sus traductores, uno por línea (separados por `\n`) y con `<correo>` opcional. Si un
idioma no la traduce (el español, que es el idioma de origen y no tiene catálogo), GTK oculta la sección.
Los textos pasan por `_()` y están traducidos en `po/en.po`.

Ver también: [Estructura de archivos](es-01-6-estructura-archivos), [Glosario](es-01-8-glosario).
