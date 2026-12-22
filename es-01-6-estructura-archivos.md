# Estructura de archivos

## Datos de usuario

- **Credenciales OAuth** (cliente de escritorio descargado de Google Cloud): `~/.config/bloguero/client_secret.json`.
- **Refresh token**: libsecret (Secret Service), vía `keyring` — nunca en disco en claro.
- **Preferencias** (idioma y tema): `~/.config/bloguero/settings.json`.
- **Caché**: `~/.cache/bloguero/bloguero.db` (SQLite; blogs, entradas, estado `dirty`).
- **Vistas previas de imágenes**: `~/.cache/bloguero/images/` (una copia PNG reducida de cada imagen subida a Catbox, indexada por el hash de su URL).
- **Registro de errores**: `~/.cache/bloguero/bloguero.log` (rotado, 200 KB; solo el tipo de error y su traza, sin el contenido de las entradas ni credenciales).

## Código fuente (repositorio)

```
src/bloguero/
├── __init__.py        # __version__ y, si la sesión usa GTK_IM_MODULE=ibus, lo cambia a «simple» antes de arrancar GTK (tildes flotantes)
├── app.py              # Aplicación GTK (Gtk.Application), punto de entrada
├── auth.py              # OAuth de escritorio (loopback) + libsecret
├── api.py                # BloggerClient: cliente de la Blogger API v3
├── catbox.py             # Subida de imágenes a Catbox (JPG, JPEG, PNG, GIF; hasta 200 MB)
├── imagecache.py          # Vista previa local reducida de cada imagen subida, indexada por su URL de Catbox
├── models.py              # Blog, Post
├── store.py                # Caché SQLite (blogs, posts, dirty, mark_dirty, prune_posts)
├── logsetup.py              # Registro de errores en ~/.cache/bloguero/bloguero.log
├── convert.py               # HTML -> Markdown (solo para el diff legible del diálogo de conflictos)
├── settings.py               # Lee/escribe ~/.config/bloguero/settings.json (idioma, tema)
├── session.py                  # Qué pantalla se muestra al arrancar según haya token guardado y datos en la caché
├── theme.py                   # Deriva el nombre de tema GTK claro/oscuro preservando el acento
├── assets/
│   └── bloguero.svg          # Icono de la app, usado también como placeholder del cuerpo vacío
├── i18n/
│   └── __init__.py            # install() + _() (gettext, dominio "bloguero")
└── ui/
    ├── __init__.py             # paquete de la interfaz
    ├── window.py               # MainWindow: login/carga/vista principal, menú de la cabecera y «Acerca de», lógica de guardado/conflictos
    ├── login.py                 # Pantalla de login
    ├── post_list.py              # Selector de blog, filtros de estado, lista de entradas
    ├── editor.py                  # Título, etiquetas, programación, botones de acción
    ├── rich_text.py                # RichTextEditor: editor WYSIWYG (TextTag <-> HTML)
    └── preferences.py               # Ventana de Preferencias: idioma y tema, aplica reiniciando la app
```

## Pruebas y calidad

```
tests/                 # pytest: cliente de la API, Catbox, caché de imágenes, conversión, i18n, método de entrada, registro de errores, editor enriquecido, ajustes, caché, tema y pantalla de arranque
├── test_gui.py        # lanza las pruebas de la interfaz en un proceso aislado
└── gui/               # conftest.py (andamiaje), fakes.py (Blogger y llavero simulados) y test_flows.py
pyproject.toml         # dependencias, pytest (pythonpath=src) y ruff (línea de 100, Python 3.11)
.github/workflows/
├── ci.yml             # ruff, pytest (bajo xvfb), pruebas de la interfaz y .deb + lintian; también reutilizable (workflow_call)
└── cd.yml             # al subir una etiqueta vX.Y.Z: ejecuta el CI y, si pasa, publica en borrador el .deb del CI
```

## Empaquetado

```
build-deb.sh          # construye el .deb (comprueba que las versiones coincidan, compila i18n)
debian/                # control, rules, changelog, copyright, postinst, .desktop, launcher y páginas de manual (bloguero.1, bloguero.es.1)
i18n-extract.sh        # regenera po/bloguero.pot y actualiza po/*.po
i18n-compile.sh        # compila po/*.po a src/bloguero/i18n/<idioma>/LC_MESSAGES/*.mo
po/                     # po/bloguero.pot, po/en.po, po/README.md
```

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas).
