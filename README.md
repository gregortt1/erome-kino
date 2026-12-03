# EroMe — plugin para Kino

Plugin de [Kino](https://github.com/kinotvapp/kino-light) que trae los vídeos públicos de
[es.erome.com](https://es.erome.com) a la app.

## Qué hace

- **Inicio** con 7 filas: Populares, Nuevos, Hetero, Hentai, Latinas, MILF, Amateur. Las filas se
  guardan diez minutos: Inicio abre al instante y, si el sitio falla, muestra la última copia.
- **Explorar** (pantalla propia, Kino 0.9.74+): buscador, pestañas de categoría y una rejilla de
  carátulas que pide la página siguiente al llegar al final. Al volver, la pantalla abre en la
  última categoría o búsqueda.
  La búsqueda general de Kino no muestra nada de EroMe; desde aquí se busca en todo el sitio.
- **Etiquetas**: la hoja del botón de filtro agrupa las etiquetas del plugin (prácticas, cuerpo,
  aspecto, orientación, nacionalidad) y cada una busca en todo el sitio.
- **Historial**: las últimas cinco búsquedas quedan en una línea deslizable debajo del buscador.
- **Sorpréndeme**: el botón flotante abre un álbum al azar de lo que hay en pantalla.
- **Pulsación larga** en una carátula: reproducir o abrir, copiar el enlace y abrirlo en el
  navegador.
- **Ver más** en cada fila, 36 álbumes por página.
- **Álbum de un vídeo** → película. **Álbum con varios** → serie, un capítulo por vídeo.
- Cada título muestra **autor, visitas, número de vídeos y etiquetas**.
- Reproduce el MP4 de mejor calidad disponible y permite descargarlo.

Las etiquetas salen de las palabras clave del título del álbum, buscadas como principio de palabra
(«asian» ya no entra en «caucasian», «teen» no entra en «sixteen»). EroMe no tiene un endpoint de
etiquetas, así que un título sin palabras clave puede salir sin ninguna.

## Requisitos

- **Kino 0.9.54 o superior.**
- Código 18+ desbloqueado en **Ajustes ▸ Control parental**. Con el código bloqueado las filas salen
  vacías: todo el contenido va marcado como adulto.

## Instalación

1. **Ajustes ▸ Plugins ▸ Agregar**.
2. Escribe `Gregortt1/erome-kino`.
3. Acepta los permisos (`erome.com` y `*.erome.com`).
4. Desbloquea el código 18+.

## Ajustes del plugin

En **Ajustes ▸ EroMe**:

- **Dominio** — `es.erome.com` o `www.erome.com`.
- **Etiquetas en la sinopsis** — activado por defecto.
- **Columnas** — 2, 3 o 4 carátulas por fila en el teléfono; la tablet y el televisor muestran una o
  dos más.

## La pantalla «Explorar»

- Kino dibuja su propia barra para una pantalla completa (el título del manifest y su botón de
  cerrar). El plugin **no** añade un `AppBar`: `mergeWithKinoBar` pide apiVersion 19 y, sin él, el
  AppBar propio se apilaba debajo (dos barras y dos aspas). El nombre de la pantalla se cambia en
  `enhancements.14.screen.label` de `kino-plugin.json`.
- Las categorías son un `TabBar`. `Chip` no es un nodo de Kino: se descartaba con «unknown widget»
  y por eso no se veía ninguna.
- El cuerpo va dentro de un `Scaffold` para que la pantalla tenga altura acotada. Dentro de un
  scroll la lista se dibuja plana y cada carátula toma el alto de su miniatura; esa era la rejilla
  despareja. Con la altura acotada, `ListView` con `flex` es perezosa y pide más con
  `onEndReached`.
- Antes de que `open` responda se dibujan seis `skeleton` con forma de tarjeta, no un círculo.
- El buscador usa `label` sin `hint` (los dos textos se pisaban en la misma caja) y el icono del
  final necesita las tres piezas: `trailingIcon`, `trailingLabel` y `onTrailingTap`.
- En el televisor el foco arranca en la primera carátula; si no, caía en el buscador y abría el
  teclado.
- Las carátulas que trae el sitio son cuadradas y la tarjeta de Inicio las recorta en 2:3: es el
  encuadre de la app, no del plugin. Una tarjeta propia con imagen 1:1 se vería igual con el candado
  18+ puesto: la API del plugin no expone si está desbloqueado, así que las carátulas van con la
  tarjeta de Kino, que sí filtra.

## Nota

Plugin de uso personal. No aparece en la tienda de Kino. El repositorio se mantiene público porque
Kino lee los archivos sin credenciales y un repo privado no se puede instalar.
La pantalla "Explorar" requiere Kino 0.9.74 o superior; en versiones anteriores el plugin funciona
normalmente por las filas de Inicio y la búsqueda integrada ("Ver más").
