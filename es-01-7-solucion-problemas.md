# Solución de problemas

## «Falta el cliente OAuth de escritorio en ~/.config/bloguero/client_secret.json»

No has creado (o no has colocado) el cliente OAuth de escritorio. Sigue los pasos de
[Instalación y configuración](es-01-4-instalacion-configuracion) para crearlo en Google Cloud Console y
guardarlo en esa ruta exacta.

## «El token guardado ya no es válido, inicia sesión de nuevo»

El refresh token dejó de funcionar. Las causas más comunes:

- El proyecto de Google Cloud está en modo *Testing* y han pasado más de 7 días desde el último login
  (limitación de Google, no de Bloguero). Publica la app en modo Producción para evitarlo (ver
  [Instalación y configuración](es-01-4-instalacion-configuracion)).
- Revocaste el acceso manualmente desde tu cuenta de Google.

En cualquier caso, Bloguero borra el token inválido solo y vuelve a la pantalla de login: pulsa
**Conectar con Google** de nuevo.

## Aviso de "Google no ha verificado esta app"

Es el aviso normal con una app de uso personal sin verificar, tanto en modo *Testing* como *En producción*.
Pulsa **Avanzado** → **Ir a Bloguero (no seguro)** para continuar. No hace falta pasar por la
verificación completa de Google para uso personal.

## Sin conexión y sin datos locales guardados

Aparece si nunca has iniciado sesión con éxito en este equipo (no hay nada en la caché todavía) y
además no hay red en este momento. Conéctate a Internet y pulsa **Conectar con Google**.

## El icono no aparece tras actualizar una instalación anterior

Reinstala el paquete para forzar el refresco de la caché de iconos:

```bash
sudo apt install --reinstall ./bloguero_<versión>_all.deb
```

## «GTK 4/PyGObject no está instalado» (al ejecutar desde el código fuente)

```bash
sudo apt install python3-gi gir1.2-gtk-4.0
```

## La vista no refleja un cambio reciente en Blogger

La lista se refresca en segundo plano al cambiar de blog o de filtro, y tras cualquier acción de
guardado. Si editaste la misma entrada desde otro sitio, al intentar guardar aquí aparecerá el diálogo de
conflicto (ver [Guía de uso](es-01-5-guia-uso)) en vez de sobrescribir en silencio.

## Las tildes quedan flotando en los campos de texto

Con IBus 1.5.29 y GTK4 la tecla muerta no se confirmaba y la tilde se quedaba suelta. Desde la próxima
versión, si la sesión usa `GTK_IM_MODULE=ibus`, Bloguero usa el método de entrada integrado de GTK, que
compone bien las teclas muertas. Contrapartida: dentro de Bloguero no funcionan los motores de IBus que
componen caracteres (japonés, chino, coreano…).

## Error al subir una imagen

El botón de insertar imagen muestra el motivo exacto: formato no admitido (solo JPG, JPEG, PNG o GIF),
tamaño superior a 200 MB, fallo al leer el archivo local o fallo de conexión/respuesta de
[Catbox](https://catbox.moe/) (servicio externo, fuera del control de Bloguero). En cualquier caso, la
entrada no se modifica: puedes reintentarlo.

## Otras limitaciones conocidas

- No hay gestión de comentarios ni de páginas estáticas de Blogger.
- El enlace del editor enriquecido pide la URL en un cuadro aparte; no hay autocompletado ni validación
  de que la URL exista.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas), [Glosario](es-01-8-glosario).
