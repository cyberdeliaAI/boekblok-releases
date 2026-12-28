# Preparar el texto en Markdown

[Índice](../README.md) · [English](../../2-text/2-markdown.md) · [Nederlands](../../nl/2-text/2-markdown.md) · [Deutsch](../../de/2-text/2-markdown.md) · [Français](../../fr/2-text/2-markdown.md) · **Español**

Markdown es texto sin formato con unos pocos signos. Un `#` al inicio de una línea indica un título y los asteriscos indican cursiva. Puede escribir en Obsidian, iA Writer, Kladje o cualquier editor de texto. Al final del manual encontrará una guía rápida.

## Archivo, carpeta o ZIP

En un archivo único, cada título de nivel `#` inicia un capítulo. Si reserva `#` para las partes y `##` para los capítulos o si el primer título corresponde al libro, indíquelo en **Niveles de título**.

En una carpeta, cada archivo se convierte en un capítulo y cada subcarpeta en una parte. Boekblok ordena los nombres de modo que el 2 aparezca antes del 10. Para fijar otro orden, cree un archivo `book.md` que solo contenga una lista de enlaces a los capítulos en el orden deseado. También puede importar la carpeta comprimida en ZIP.

Los archivos como `README.md` y las carpetas de notas aparecen sin marcar. Selecciónelos si forman parte del libro.

## Copiar o vincular

- **Copiar los archivos al libro** — edite la copia en Boekblok o en la carpeta del libro con su editor.
- **Usar los archivos en su ubicación actual** — siga escribiendo en su editor. Cada vez que guarde los cambios, Boekblok actualizará el texto y la vista previa. En Boekblok, los archivos vinculados son de solo lectura.

En caso de duda, elija la copia. Puede incorporar los archivos vinculados más adelante con **Reunir los archivos en el libro…**.

## Obsidian y Pandoc

Boekblok reconoce enlaces de Obsidian como `[[nota]]`, comentarios entre `%%` y extensiones de Pandoc. Revise la variante detectada en **Markdown**.

---

[← Preparar un manuscrito de Word](1-word.md) · [Índice](../README.md) · [Escribir →](3-writing.md)
