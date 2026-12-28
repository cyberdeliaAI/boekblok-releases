# Usar la línea de comandos

[Índice](README.md) · [English](../7-command.md) · [Nederlands](../nl/7-command.md) · [Deutsch](../de/7-command.md) · [Français](../fr/7-command.md) · **Español**

Boekblok incluye una herramienta de línea de comandos para Terminal y para scripts. En una instalación estándar se encuentra en `/Applications/Boekblok.app/Contents/MacOS/boekblok`.

El ejemplo crea un libro, lo comprueba y exporta dos ediciones. Cree primero la carpeta `ebooks`. Si Terminal no encuentra el comando `boekblok`, use la ruta completa.

```
boekblok new "The Harbour" --from harbour.docx --author "A. Writer"
boekblok check "The Harbour"
boekblok build "The Harbour" --profile universal --profile kindle --out ebooks
```

| Comando | Función |
|---|---|
| `new` | Crea un libro a partir de un archivo Word, EPUB o Markdown, una carpeta o un archivo ZIP. |
| `check` | Enumera los problemas y con `--epub` comprueba también un EPUB ya creado. |
| `build` | Genera los libros electrónicos, vuelve a abrirlos y los comprueba. |
| `accept` | Acepta un aviso e indica el motivo. |
| `info` | Muestra los datos del libro. |
| `diff` | Compara dos libros desde el punto de vista del lector. |
| `exports` | Indica qué se ha exportado y qué ediciones hay que actualizar. |
| `pack`, `unpack` | Empaqueta el libro en un archivo o extrae su contenido. |

Añada `--help` para consultar la ayuda de cada comando. La mayoría admite `--json` para obtener datos legibles por otros programas. `build` solo devuelve el código 0 si se han creado, comparado y comprobado todos los archivos con EPUBCheck.

---

[← Markdown de un vistazo](6-markdown.md) · [Índice](README.md) · [Funciones rápidas de teclado →](8-keys.md)
