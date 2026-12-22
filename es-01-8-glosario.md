# Glosario

**Blogger API v3**
: API REST oficial de Google para gestionar blogs, entradas, páginas y comentarios de Blogger. Es la
única vía por la que Bloguero habla con Blogger: no hay scraping ni acceso no oficial.

**Cliente OAuth de escritorio**
: Credencial (`client_secret.json`) creada en Google Cloud Console, específica de cada usuario, que
identifica a Bloguero ante Google para el flujo de autenticación. No se distribuye con la aplicación:
cada persona crea la suya.

**Flujo *loopback***
: Método de autenticación OAuth para apps de escritorio: el navegador del sistema se abre para el
consentimiento y el código de autorización se recibe en `http://localhost:<puerto>` de vuelta. Sustituyó
al antiguo método de copiar y pegar el código manualmente (OOB), ya retirado por Google.

**Refresh token**
: Credencial de larga duración que permite renovar el acceso sin pedir login de nuevo cada vez. Se
guarda en libsecret, nunca en un archivo.

**Modo *Testing* (Google Auth Platform)**
: Estado por defecto de la pantalla de consentimiento OAuth en Google Cloud. El refresh token caduca a
los 7 días mientras la app esté en este modo. Pasar a "Producción" (sin verificación completa, válido
para uso personal) elimina esa caducidad.

**`dirty`**
: Marca en la caché local que indica que una entrada tiene cambios sin guardar en Blogger. Mientras está
activa, un refresco en segundo plano no sobrescribe el contenido local con el del servidor.

**WYSIWYG**
: *What You See Is What You Get*: el editor de Bloguero aplica el formato visualmente mientras escribes
(negrita se ve en negrita, no como `**texto**`), en vez de usar una sintaxis de marcado como Markdown.

**`Gtk.TextTag`**
: Mecanismo nativo de GTK para aplicar formato (negrita, color, tamaño…) a tramos de texto dentro de un
`Gtk.TextBuffer`. El editor enriquecido de Bloguero construye el HTML final a partir de estas etiquetas,
sin pasar por un motor de renderizado HTML externo.

**Entrada programada (`scheduled`)**
: Entrada con una fecha de publicación futura (`publishDate`). Blogger la publica automáticamente él
mismo al llegar esa fecha; no requiere que Bloguero esté abierto en ese momento.

**Conflicto**
: Situación en la que la fecha `updated` de una entrada en el servidor no coincide con la que tenías
cuando la abriste, señal de que cambió en otro sitio mientras la editabas. Bloguero avisa antes de
sobrescribir en vez de guardar en silencio.

**Catbox**
: Servicio externo de alojamiento de archivos (`catbox.moe`) usado por Bloguero para subir imágenes
(JPG, JPEG, PNG y GIF, hasta 200 MB) e insertarlas mediante su URL pública en una etiqueta `<img>`.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas).
