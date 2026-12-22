# Descripción del producto

## ¿Qué es?

Bloguero es una aplicación de escritorio para Linux (GTK 4 + PyGObject) que gestiona un blog de Blogger
sin pasar por el navegador: iniciar sesión, listar entradas, crear/editar/publicar/borrar, programar
publicaciones y trabajar sin conexión, todo desde una única ventana. Está pensada para uso personal: no
tiene servidor propio, cada usuario crea su propio cliente OAuth en Google Cloud y las credenciales se
guardan en el equipo local (libsecret), nunca en un servidor de terceros.

## Público objetivo

Personas con un blog en Blogger que prefieren un editor de escritorio nativo —con caché local, trabajo
sin conexión y un editor visual (WYSIWYG)— a escribir directamente en blogger.com.

## Problema que resuelve

El editor web de Blogger necesita conexión permanente, no guarda nada localmente y no avisa si una
entrada cambió en otro sitio mientras la estabas editando. Bloguero:

- Carga la lista de entradas al instante desde una caché SQLite local, y la refresca en segundo plano.
- Conserva los cambios sin guardar aunque cierres la aplicación o se corte la conexión.
- Avisa si la entrada cambió en Blogger desde otro sitio antes de dejarte sobrescribirla.
- Permite programar la publicación con fecha y hora, en vez de tener que estar presente para publicar.
- Ofrece un editor enriquecido nativo en GTK (negrita, cursiva, listas, enlaces, color de texto,
  imágenes subidas a Catbox…) sin necesidad de escribir HTML a mano.

## Qué NO hace

- No gestiona comentarios ni páginas estáticas de Blogger.
- No aloja imágenes por sí mismo ni descarga automáticamente imágenes externas al abrir entradas: para
  subir una imagen usa el servicio externo [Catbox](https://catbox.moe/), ya que la API de Blogger no
  ofrece ningún endpoint para subirlas.
- No tiene servidor propio ni comparte credenciales entre usuarios: cada persona necesita su propio
  proyecto de Google Cloud y su propio cliente OAuth (ver
  [Instalación y configuración](es-01-4-instalacion-configuracion)).
- No traduce el contenido de las entradas: la interfaz está disponible en español e inglés, pero lo que
  escribes en el cuerpo se publica tal cual.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas), [Glosario](es-01-8-glosario).
