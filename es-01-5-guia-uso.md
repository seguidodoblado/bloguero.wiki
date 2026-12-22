# Guía de uso

## Primer arranque

1. Pulsa **Conectar con Google**.
2. Se abre tu navegador para el consentimiento OAuth. Si el proyecto de Google Cloud está en modo
   *Testing*, verás un aviso de "Google no ha verificado esta app": pulsa en **Avanzado** → **Ir a
   Bloguero** para continuar (es normal y esperado, ver
   [Instalación y configuración](es-01-4-instalacion-configuracion)).
3. Al volver a la aplicación, se carga el primer blog de tu cuenta con sus entradas. En los siguientes
   arranques, Bloguero se conecta solo: no hace falta repetir este paso.

## Elegir blog y filtrar

Usa el desplegable superior para cambiar de blog (si tienes más de uno). Los tres botones debajo
(Publicadas / Borradores / Programadas) filtran la lista; puedes desactivar cualquiera para ocultar ese
estado.

## Crear una entrada nueva

1. Pulsa **Nueva entrada** (limpia el editor si tenías otra entrada abierta).
2. Escribe el título, las etiquetas (separadas por comas) y el cuerpo, usando la barra de formato para
   negrita, listas, enlaces, **imágenes**, etc.
3. **Guardar borrador** la guarda en Blogger como borrador (puedes seguir editándola más tarde).
4. **Publicar** la publica de inmediato. Si marcaste **Programar publicación** con una fecha futura, el
   mismo botón (ahora llamado **Programar**) la deja programada en vez de publicarla ya.

## Insertar imágenes

Pulsa el botón **Insertar imagen** de la barra de formato y elige un archivo JPG, JPEG, PNG o GIF (hasta
200 MB). La imagen se sube a [Catbox](https://catbox.moe/) en segundo plano y se inserta en el cursor como
etiqueta `<img>` con vista previa local inmediata. Ten en cuenta que las imágenes subidas quedan alojadas
en un servicio externo y sujetas a sus condiciones de uso; si abres una entrada que ya contenía imágenes
externas, se muestra un marcador compacto sin descargarlas automáticamente.

Haz clic en cualquier imagen ya insertada para abrir sus ajustes: tamaño (Pequeña, Grande, Extra grande u
Original), alineación (Izquierda, Centro o Derecha —la imagen queda rodeada de texto en el blog, aunque no
en el editor—), pie de foto y texto alternativo. La vista previa de cada imagen subida se guarda en la
caché local, así que se sigue viendo al reabrir la entrada sin conexión.

## Editar una entrada existente

Selecciónala en la lista: el editor se rellena con su contenido. Los cambios se guardan localmente al
instante mientras escribes (ver [Especificaciones técnicas](es-01-3-especificaciones-tecnicas)), pero no
se suben a Blogger hasta que pulses **Guardar borrador** o **Publicar**.

## Volver a borrador

Si una entrada está publicada o programada, el botón «Publicar» se sustituye por **Volver a borrador**:
la despublica y la deja editable como borrador de nuevo.

## Borrar una entrada

El botón **Borrar** siempre pide confirmación antes de actuar. El borrado es inmediato y definitivo en
Blogger: no hay papelera.

## Si la entrada cambió en Blogger mientras la editabas

Al guardar, si alguien (o tú mismo desde otro sitio) editó esa misma entrada en Blogger después de que la
abrieras aquí, aparece un diálogo con ambas versiones resumidas para elegir: usar la versión de Blogger
(descarta tus cambios locales) o mantener la tuya (sobrescribe la de Blogger).

## Trabajo sin conexión

Sin conexión, la aplicación sigue mostrando la lista y el contenido guardados en la caché local, y
cualquier edición se conserva igualmente. Guardar en Blogger (borrador, publicar, borrar...) requiere
conexión; si lo intentas sin ella, se avisa y los cambios quedan a salvo en el equipo para cuando vuelvas
a tener red.

Ver también: [Interfaz de usuario](es-01-2-interfaz-usuario), [Solución de problemas](es-01-7-solucion-problemas).
