# Editar un libro electrónico

[Índice](../README.md) · [English](../../2-text/6-ebook.md) · [Nederlands](../../nl/2-text/6-ebook.md) · [Deutsch](../../de/2-text/6-ebook.md) · [Français](../../fr/2-text/6-ebook.md) · **Español**

¿Solo conserva el EPUB o quiere renovar el diseño de una edición anterior? Arrastre el archivo a la ventana o elija **Crear un libro a partir de un manuscrito…**. Boekblok lee EPUB, Kobo EPUB, HTML, XHTML y HTMLZ. El original se conserva intacto.

## Revisar los capítulos propuestos

En los libros electrónicos antiguos, el número y el título del capítulo a veces ocupan dos líneas. Por ese motivo, una cita puede confundirse con un título. Desmarque la sugerencia para conservar las líneas y el énfasis originales. También puede modificar a la vez las sugerencias similares.

Si la maquetación es poco habitual, compare el inicio de un capítulo, una nota y un cambio de escena con el original. Consulte en el informe de importación qué pasajes conviene revisar.

## Seguir trabajando en Markdown

Revise los títulos, las notas y los cambios de escena. Elija **Guardar como Markdown…** y dé un nombre a la nueva carpeta. Abra el archivo `.md` en su editor. Si lo mueve, traslade también la carpeta `images`, donde se guarda la cubierta si existe como imagen independiente.

La copia respeta las opciones de importación. La vista previa sigue abierta para que pueda elegir también **Crear el libro**. Los datos de publicación y el diseño pertenecen al proyecto de Boekblok. Los cambios en la copia Markdown son independientes del proyecto.

## Qué se importa

- Los capítulos y las partes que figuran en el índice. Así se puede reconocer un título en letra grande aunque no tenga un estilo de título.
- Si todos los títulos tienen el mismo nivel, los numerados, como *Capítulo 1*, pueden marcar los capítulos. Los que quedan entre ellos se convierten en encabezados dentro del capítulo. El informe indica este cambio.
- Si una página solo contiene una imagen, su título se mantiene en el índice. Elija **Mostrar el título en la página** para mostrarlo también sobre la imagen.
- Notas, imágenes, tablas, listas, enlaces, poemas y cambios de escena.
- Título, autores, traductores y otros colaboradores, idioma, descripción, editorial y serie.
- La cubierta en formato JPEG o PNG.

## Qué se vuelve a crear

Boekblok vuelve a crear la portada interior, el índice y la numeración de capítulos y notas para mantenerlos al día. El tema determina los tipos y tamaños de letra, los colores y los adornos.

El ISBN, las fechas y los derechos de la edición anterior figuran en el informe de importación. Introduzca los de la nueva edición en **Detalles**.

## Espacios entre escenas

Un espacio inusual puede indicar un cambio de escena. Si se repite tras cada párrafo, probablemente sea parte del diseño. Boekblok compara los espacios del libro. Use **Interpretar los espacios en blanco como cambios de escena** para decidir cómo interpretarlos.

Abra un espacio para leer el texto anterior y posterior. Busque por capítulo o por palabras y consulte sus decisiones en **Mis decisiones**. La decisión individual tiene prioridad sobre el ajuste general.

## Si la importación falla

- *Protección.* Boekblok no abre libros con DRM. Si el libro es suyo, use el archivo que envió a la tienda.
- *Maquetación fija.* Los cómics y álbumes ilustrados suelen tener páginas fijas. Boekblok trabaja con texto que se adapta a la pantalla.
- *Una carpeta que parece un archivo.* Apple Books guarda algunos libros como carpetas. Solicite el archivo original o vuelva a exportar el libro.

Importe solo libros propios o que tenga permiso para editar.

## Una versión más reciente

Para comparar una versión nueva del mismo EPUB, elija **Nueva versión del archivo de texto…**. Solo se comparan el texto y las imágenes. Los datos del libro y la cubierta se mantienen.

---

[← Incorporar una nueva versión del texto](5-new-version.md) · [Índice](../README.md) · [Diseño →](../3-look/1-design.md)
