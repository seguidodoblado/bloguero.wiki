# Instalación y configuración

## 1. Proyecto en Google Cloud (obligatorio)

Blogger no ofrece una app pública: **cada persona necesita su propio proyecto de Google Cloud y su propio
cliente OAuth de escritorio**. Bloguero no lleva ninguno incluido, así que el archivo de credenciales
(`client_secret.json`) es siempre imprescindible. Los pasos 1 a 4 se hacen una sola vez; el 5 es opcional pero
recomendable.

1. Crea un proyecto en [Google Cloud Console](https://console.cloud.google.com/projectcreate) y activa
   la **Blogger API** (biblioteca de APIs).
2. Configura la pantalla de consentimiento OAuth (Google Auth Platform): tipo **Externos** (una cuenta
   personal normal no puede usar el tipo "Interno", que requiere Google Workspace), con tu correo como contacto
   y como usuario de prueba, y añade el scope `https://www.googleapis.com/auth/blogger` (el de administrar
   Blogger, no el `.readonly`).
3. Crea un cliente OAuth de tipo **App de escritorio** y pulsa **Descargar JSON**. El secreto del cliente solo
   se muestra al crearlo, así que descarga el archivo en ese momento.
4. Guárdalo con ese nombre exacto y protégelo:

   ```bash
   mkdir -p ~/.config/bloguero
   mv ~/Descargas/client_secret_*.json ~/.config/bloguero/client_secret.json
   chmod 600 ~/.config/bloguero/client_secret.json
   ```

   Si falta, Bloguero lo avisa al intentar conectar; ver
   [Solución de problemas](es-01-7-solucion-problemas).
5. **Publica la app (opcional, recomendado).** Publicar es un paso aparte y **no sustituye al archivo
   JSON**: solo evita que el token caduque. Mientras el consentimiento esté en modo *Testing* (el estado por
   defecto), el token caduca a los 7 días y hay que iniciar sesión de nuevo. Para uso estable, en Google Auth
   Platform → "Público" pulsa **Publicar app**. Tras publicar, ya no hace falta el usuario de prueba. La app
   queda en producción **sin verificar**: al iniciar sesión verás el aviso de "Google no ha verificado esta
   aplicación" y se acepta con **Avanzado** → **Ir a Bloguero (no seguro)**. No hace falta enviarla a verificar:
   es una app de uso personal con tu propio cliente.

Si ya tenías sesión iniciada cuando publicaste, el token anterior sigue caducando a los 7 días: cierra sesión
(o borra el token del llavero) y conecta de nuevo para obtener uno nuevo.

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

Un `pytest` normal nunca abre ventanas en tu escritorio ni toca tus datos: las pruebas de la interfaz
(`tests/gui/`) las lanza `tests/test_gui.py` en un proceso aislado, sin red y con servidor X, bus D-Bus y `HOME`
temporales. Necesitan además `xvfb`, `xauth`, `dbus-daemon` y poder crear espacios de nombres sin privilegios; si
falta algo se omiten (con `BLOGUERO_REQUIRE_GUI=1`, como en la CI, es un fallo).

El CI de GitHub ejecuta esas mismas comprobaciones (los tests bajo `xvfb-run`, porque algunos crean widgets de
GTK, y las pruebas de la interfaz en un job propio) y construye el `.deb`. Al subir una etiqueta `vX.Y.Z`, el workflow CD ejecuta el CI sobre ese commit y, solo si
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
