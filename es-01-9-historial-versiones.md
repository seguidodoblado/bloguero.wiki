# Historial de versiones

Este es un resumen de los hitos principales. El detalle completo está en
[`CHANGELOG.md`](https://github.com/seguidodoblado/bloguero/blob/main/CHANGELOG.md) del repositorio.

## Versión actual: 0.1.14 (2026-12-05)

Un cambio solo de formato (negrita, cita, enlace, color…) ya se guarda en la caché local: antes se perdía al cerrar sin haber escrito nada. El repositorio añade pruebas automáticas de la interfaz, en un job propio de la CI.

## 0.1.13 (2026-11-17)

Las tildes ya no quedan flotando en los campos de texto con `GTK_IM_MODULE=ibus` (se usa el método de entrada integrado de GTK, así que dentro de Bloguero no funcionan los motores de IBus que componen caracteres). Los documentos del repositorio pasan a ser un único fichero en español e inglés.

## 0.1.12 (2026-11-06)

Corrige la sincronización con más de 10 entradas: la segunda página de resultados fallaba, la aplicación se quedaba en «Sin conexión» mostrando solo la caché, y los borradores nuevos o los cambios hechos en la web no aparecían. Los borradores borrados en la web también se quitan ya de la caché local. Los errores quedan registrados en `~/.cache/bloguero/bloguero.log`.

## 0.1.11 (2026-10-05)

«Programar publicación» vuelve a ser una casilla en lugar de un interruptor.

## 0.1.10 (2026-10-05)

Identificador de aplicación real (`io.github.seguidodoblado.Bloguero`, la forma que exige Flathub para proyectos
alojados en GitHub, en lugar de uno que suponía un dominio propio) y texto en inglés del código de conducta
corregido. No cambia ningún dato guardado.

## 0.1.9 (2026-10-05)

Si no hay sesión guardada pero sí datos en la caché, el aviso «No has iniciado sesión» lleva un botón **Conectar con
Google**; antes la aplicación mostraba los datos locales sin ofrecer cómo iniciar sesión. Se añade la política de
privacidad (`PRIVACY.md`, en español e inglés), enlazada desde los README.

## 0.1.8 (2026-10-04)

Empaquetado conforme a Debian: el `.deb` se instala en `/usr/share/bloguero` (antes en `/opt/bloguero`), con
`copyright`, `changelog` y páginas de manual en inglés y español, y pasa lintian sin errores. El menú de la
cabecera muestra iconos del sistema. El repositorio estrena integración continua (ruff, pytest y lintian) y un
despliegue que solo deja la release en borrador si el CI pasa.

## 0.1.7 (2026-10-04)

Ajusta la ventana «Acerca de»: usa la licencia GPL-3.0 o posterior estándar de GTK en lugar de un texto
propio, la autoría incluye el correo como enlace y el enlace al proyecto muestra la dirección del
repositorio. Con la interfaz en inglés se muestran además los créditos de traducción.

## 0.1.6 (2026-10-04)

Añade la ventana «Acerca de» estándar de GNOME, con tres vistas (Acerca de, Créditos y Licencia): versión,
autoría, enlace al proyecto y licencia GPL-3. Se abre desde un nuevo menú en la cabecera, que también
agrupa «Preferencias» (antes un botón de engranaje). Los textos nuevos están traducidos al inglés.

## 0.1.5 (2026-10-02)

Limpieza interna, sin cambios visibles: se elimina `ui/markdown_toolbar.py`, un módulo que la aplicación
no usaba.

## 0.1.4 (2026-10-01)

«Guardar borrador» deja de llevar una clase de estilo que Mint-Y no define: el botón se queda neutro,
«Publicar»/«Programar» siguen con el color de acción principal y «Borrar» en rojo.

## 0.1.3 (2026-10-01)

Los botones del editor se colorean según su peso: «Guardar borrador» y «Publicar»/«Programar» destacados,
«Nueva entrada» y «Volver a borrador» neutros, «Borrar» en rojo.

## 0.1.2 (2026-10-01)

El panel izquierdo (lista de entradas) ya no crece hasta la mitad de la ventana al maximizarla: todo el
espacio extra va al editor.

## 0.1.1 (2026-10-01)

Corrige dos problemas detectados tras publicar la 0.1.0:

- El botón "Aplicar y reiniciar" de Preferencias no reiniciaba la app instalada (se cerraba y había que
  volver a abrirla a mano); el idioma y el tema elegidos sí quedaban guardados correctamente.
- El interruptor de "Programar publicación" apenas se distinguía en tema oscuro (Mint-Y-Dark); pasa de
  casilla a interruptor.

## 0.1.0 (2026-10-01)

Primera versión funcional, con los seis hitos del blueprint original completados:

- **Login y datos**: autenticación OAuth de escritorio con libsecret, selector de blog, listado de
  entradas con filtros de estado (publicadas/borradores/programadas).
- **Edición**: crear, editar, publicar, volver a borrador y borrar (con confirmación) entradas; etiquetas
  y programación de publicación con fecha y hora.
- **Editor enriquecido (WYSIWYG)** nativo en GTK (negrita, cursiva, subrayado, tachado, títulos, listas,
  cita, código, enlaces, color de texto), con serialización directa a/desde el HTML de la API de Blogger
  — sin Markdown ni WebKit de por medio.
- **Caché local y trabajo sin conexión**: carga instantánea desde SQLite, cambios sin guardar
  persistidos al instante (`dirty`), detección de conflictos si la entrada cambió en Blogger desde otro
  sitio, y manejo correcto de errores de red sin crashear.
- **Internacionalización**: interfaz completa en español e inglés vía `gettext`, con flujo de extracción
  y compilación de traducciones documentado y reutilizable en otros proyectos.
- **Preferencias de idioma y tema**: selector Sistema/Español/English y Sistema/Claro/Oscuro, aplicados
  reiniciando la app.
- **Empaquetado**: `.deb` con dependencias resueltas vía `apt` (sin `pip` ni entorno virtual en tiempo de
  ejecución).

Ver también: [Solución de problemas](es-01-7-solucion-problemas).
