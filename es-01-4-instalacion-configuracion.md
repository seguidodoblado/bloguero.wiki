# Instalación y configuración

## 1. Proyecto en Google Cloud (obligatorio)

Blogger no ofrece una app pública: cada persona necesita su propio cliente OAuth de escritorio.

1. Crea un proyecto en [Google Cloud Console](https://console.cloud.google.com/projectcreate) y activa
   la **Blogger API** (biblioteca de APIs).
2. Configura la pantalla de consentimiento OAuth: tipo **Externos** (una cuenta personal normal no puede
   usar el tipo "Interno", que requiere Google Workspace), con tu propia cuenta como usuario de prueba, y
   añade el scope `https://www.googleapis.com/auth/blogger`.
3. Crea un cliente OAuth de tipo **App de escritorio** y descarga el JSON de credenciales.
4. Guárdalo como `~/.config/bloguero/client_secret.json`.

Mientras el consentimiento esté en modo *Testing* (el estado por defecto), el token caduca a los 7 días;
para uso estable, publica la app desde "Público" → "Publicar app" en Google Auth Platform (aceptando a
mano el aviso de "app no verificada", ya que no es necesaria la verificación completa de Google para uso
personal).

## 2. Paquete DEB (recomendado)

```bash
git clone https://github.com/seguidodoblado/bloguero.git
cd bloguero
./build-deb.sh
sudo apt install ./bloguero_<versión>_all.deb
```

`apt` resuelve las dependencias de tiempo de ejecución automáticamente: GTK 4/PyGObject, los clientes de
Google (`python3-googleapi`, `python3-google-auth`, `python3-google-auth-oauthlib`), `python3-keyring`,
`python3-markdown` y `python3-html2text`. No hace falta `pip` ni un entorno virtual para usar la
aplicación ya instalada. El paquete instala el código en `/usr/share/bloguero` (hasta la 0.1.7, en
`/opt/bloguero`), con su `copyright`, el `changelog` y las páginas de manual en inglés y español
(`man bloguero`).

## 3. Entorno de desarrollo

PyGObject no se instala bien con `pip` en un entorno virtual aislado; hace falta heredar los paquetes del
sistema:

```bash
sudo apt install python3-gi gir1.2-gtk-4.0 gettext
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

Ejecutar desde el código fuente:

```bash
python -m bloguero.app
```

## 4. Comprobaciones (para contribuir)

```bash
pytest
ruff check .
./build-deb.sh && lintian --fail-on error ../bloguero_<versión>_all.deb
```

El CI de GitHub ejecuta esas mismas comprobaciones (los tests bajo `xvfb-run`, porque algunos crean widgets de
GTK) y construye el `.deb`. Al subir una etiqueta `vX.Y.Z`, el workflow CD ejecuta el CI sobre ese commit y, solo si
pasa, comprueba que la etiqueta coincide con `debian/changelog` y deja la release en borrador con ese mismo `.deb`
(no lo vuelve a construir), las notas y su SHA-256, para que la revises y la publiques desde GitHub.

## 5. Traducciones

```bash
./i18n-extract.sh   # regenera po/bloguero.pot y actualiza po/*.po con las cadenas nuevas
# traduce a mano las cadenas nuevas o marcadas "fuzzy" en po/<idioma>.po
./i18n-compile.sh   # compila a .mo
LANGUAGE=en python -m bloguero.app   # probarlo
```

`build-deb.sh` ya llama a `i18n-compile.sh` automáticamente antes de empaquetar; no hace falta compilar a
mano antes de generar el `.deb`. Más detalle en [`po/README.md`](https://github.com/seguidodoblado/bloguero/blob/main/po/README.md)
del repositorio.

Ver también: [Guía de uso](es-01-5-guia-uso), [Estructura de archivos](es-01-6-estructura-archivos),
[Solución de problemas](es-01-7-solucion-problemas).
