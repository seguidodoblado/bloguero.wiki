# Interfaz de usuario

## Pantalla de login

Una única pantalla centrada con el nombre de la aplicación y un botón **Conectar con Google**. Si ya
hay un token guardado de una sesión anterior, Bloguero se salta esta pantalla y conecta solo en segundo
plano (con una pantalla de carga breve mientras tanto); si el token falló o no hay ninguno, vuelve aquí
con un mensaje de error.

## Ventana principal

La cabecera muestra el nombre de la app y, a la derecha, un botón de menú («Menú principal», icono de
tres líneas) con dos entradas:

- **Preferencias**: un selector de Idioma (Sistema/Español/English) y otro de Tema (Sistema/Claro/Oscuro),
  que siguen el del sistema por defecto. Los cambios se guardan en `~/.config/bloguero/settings.json` y se
  aplican reiniciando la aplicación.
- **Acerca de Bloguero**: la ventana «Acerca de» estándar de GNOME. En *Acerca de* aparecen el logotipo, la
  versión, la descripción, el enlace al repositorio y el aviso estándar de licencia de GTK (GPL-3.0 o
  posterior, con enlace al texto completo); en *Créditos*, la autoría (con el correo como enlace), los
  servicios de terceros (Blogger/Google y Catbox) y, con la interfaz en inglés, quién tradujo la interfaz.

Debajo, la ventana está dividida en dos paneles:

### Panel izquierdo

- **Selector de blog**: desplegable con todos los blogs de tu cuenta de Google.
- **Filtros de estado**: tres botones (Publicadas / Borradores / Programadas), activos por defecto, que
  filtran la lista sin volver a pedir nada al servidor.
- **Lista de entradas** del blog y los estados seleccionados.

### Panel derecho (editor)

- **Título** y **Etiquetas** (separadas por comas).
- **Programar publicación**: casilla + selector de fecha y hora (calendario emergente). Si está
  activo, el botón «Publicar» pasa a llamarse «Programar».
- **Cuerpo**, con una barra de formato enriquecido justo encima del área de texto:

  | Botón | Acción |
  |---|---|
  | Negrita / Cursiva / Subrayado / Tachado | Aplica el formato al texto seleccionado |
  | H | Alterna el título de la línea entre H1, H2 y texto normal |
  | Lista con viñetas / Lista numerada / Lista de tareas | Convierte las líneas seleccionadas en lista; en la de tareas cada elemento lleva una casilla (☐/☑) que se marca con un clic |
  | Cita | Aplica sangría de cita a las líneas seleccionadas |
  | `<>` (icono de terminal) | Marca el texto seleccionado como código |
  | Enlace | Abre un cuadro para la URL y la aplica al texto seleccionado |
  | Color de texto | Abre el selector de color del sistema |
  | Insertar imagen | Sube una imagen (JPG, JPEG, PNG o GIF, hasta 200 MB) a Catbox e inserta `<img>` en el cursor con vista previa local |

  Mientras no hay ninguna entrada seleccionada ni texto escrito, el cuerpo muestra el icono de la
  aplicación centrado, a modo de estado vacío.

  Al hacer clic en una imagen ya insertada se abre un popover con su tamaño (Pequeña, Grande, Extra
  grande u Original), su alineación (Izquierda, Centro o Derecha, con botones de icono), un campo de
  pie de foto y otro de texto alternativo; los cambios se aplican al momento. La vista previa de cada
  imagen subida se conserva en la caché local, así que sigue viéndose al reabrir la entrada sin
  conexión.

- **Botones de acción**: *Nueva entrada*, *Guardar borrador*, *Publicar* (o *Programar*, *Volver a
  borrador* si la entrada ya está publicada o programada) y *Borrar* (pide confirmación siempre).

## Aviso de sin conexión

Si no hay red (o el inicio de sesión falla por un problema de conexión), aparece una franja encima de la
lista avisando de que se están mostrando datos guardados localmente. La aplicación sigue siendo
utilizable: puedes seguir viendo y editando entradas en caché, aunque guardar en Blogger requiere
conexión.

Si lo que falta es la sesión (no hay token guardado, por ejemplo tras borrarlo) pero hay datos en la caché, la
franja dice «No has iniciado sesión» y lleva un botón **Conectar con Google** para iniciar sesión sin salir de la
ventana (desde la 0.1.9). Si el intento falla por falta de red, el botón sigue ahí para reintentarlo.

Ver también: [Guía de uso](es-01-5-guia-uso).
