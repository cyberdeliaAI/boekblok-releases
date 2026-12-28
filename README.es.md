<p align="center"><img src="images/hero-es.png" alt="Boekblok · Del manuscrito al libro electrónico. El editor y la vista previa de lectura en un Mac."></p>

[English](README.md) · [Nederlands](README.nl.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **Español**

<p align="center"><b><a href="https://github.com/cyberdeliaAI/boekblok-releases/releases/tag/v0.3.0">Descargar 0.3.0</a></b> &nbsp;·&nbsp; <b><a href="manual/es/README.md">Leer el manual</a></b> &nbsp;·&nbsp; <b><a href="https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-es.epub">Manual en EPUB</a></b> &nbsp;·&nbsp; <b><a href="https://boekblok.app/es/">boekblok.app</a></b></p>

Cree un libro electrónico en su Mac a partir de un documento de Word, un archivo Markdown o texto sin formato. También puede importar un archivo EPUB, Kobo EPUB o HTML, editarlo y publicar una nueva edición.

Antes de importar, abra el [Inspector de libros](manual/es/2-text/6-ebook.md) para ver los capítulos que ha detectado Boekblok. Revise cada cambio de escena o guarde una copia en Markdown con las imágenes. Conserve el original. Si la maquetación es compleja, compare los capítulos, las notas y el formato con los del original.

**Cinco idiomas.** La aplicación, la ayuda, el libro de ejemplo y el manual están disponibles en inglés, neerlandés, alemán, francés y español. El idioma del libro se elige por separado.

## Descargar

Necesita macOS 14 o posterior. En el menú Apple, elija *Acerca de este Mac* para saber qué chip o procesador tiene. Abra la imagen de disco y arrastre Boekblok a la carpeta Aplicaciones. Las dos versiones están firmadas y han superado la verificación de Apple.

| Mac | Boekblok 0.3.0 |
|---|---|
| Apple silicon | [Boekblok_0.3.0_mac-arm64.dmg](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok_0.3.0_mac-arm64.dmg) |
| Intel | [Boekblok_0.3.0_mac-x64.dmg](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok_0.3.0_mac-x64.dmg) |

**[Homebrew](https://brew.sh/)**

```sh
brew install --cask cyberdeliaAI/apps/boekblok
```

Si Homebrew le pide que confirme que confía en el cask, [revise primero su contenido](https://github.com/cyberdeliaAI/homebrew-apps/blob/main/Casks/boekblok.rb). Para autorizar solo Boekblok, ejecute `brew trust --cask cyberdeliaAI/apps/boekblok` y repita la instalación.

**Actualizar a la versión 0.3.0** · Haga primero una copia de seguridad de sus proyectos. En la versión 0.2.0, elija **Boekblok → Buscar actualizaciones…**. Si usa la versión 0.1.0, instale la nueva versión manualmente. Si instaló la aplicación con Homebrew, ejecute `brew upgrade --cask cyberdeliaAI/apps/boekblok`.

## Un libro, tres espacios de trabajo

### Escribir

Edite el texto junto a la vista previa. Añada notas, tablas, cartas, poemas e imágenes. Para editar un archivo Markdown en Boekblok, cópielo en el proyecto. Si vincula el original, Boekblok lo abrirá en modo de solo lectura. Modifíquelo en su editor habitual.

![Lista de capítulos, texto de «La inspectora» y vista previa del mismo capítulo en un lector electrónico.](images/write-es.webp)

### Diseño

[Pruebe los doce temas](https://boekblok.app/es/#themes) o compárelos en Boekblok con su propio texto. La versión 0.3.0 incorpora Folio, Catedral, Salón, Noir, Atlas y Soneto. Descubra cómo se ven los inicios de capítulo y los cambios de escena en un lector electrónico, un teléfono o una tableta.

![Seis variantes del título de capítulo con el tema Puerto junto a la vista previa enmarcada en un lector electrónico.](images/design-es.webp)

### Publicar

Revise la cubierta, los detalles del libro y la accesibilidad. Exporte un EPUB para Apple Books, Kobo y otras tiendas, una edición para Kindle o ambas. Las notas al pie permanecen en su capítulo y las notas finales se agrupan al final del libro. Un enlace permite volver al pasaje correspondiente.

![En Publicar aparecen los detalles del libro, la cubierta y la revisión de accesibilidad junto al texto y la vista previa.](images/checks-es.webp)

## Cuatro comprobaciones para su libro

1. **Manuscrito.** Mientras escribe, Boekblok le avisa si faltan imágenes, se omite un nivel de encabezado o hay notas sin llamada en el texto.
2. **Requisitos de las tiendas.** Boekblok comprueba el tamaño de los archivos y las dimensiones de la cubierta y busca precios y enlaces a otras tiendas. Cada tienda decide si acepta el libro.
3. **Comparación del texto.** Boekblok vuelve a abrir cada EPUB y compara el texto con el del proyecto. Revise también el formato y el destino de los enlaces.
4. **EPUBCheck.** El validador integrado funciona sin conexión. Si detecta un error, se conserva la última exportación válida. Si el informe indica que no se ejecutó EPUBCheck, compruebe el archivo antes de enviarlo a una tienda.

**Su libro electrónico está listo** significa que ni la comparación del texto ni EPUBCheck han detectado errores. Guarde el informe de cada edición y abra el libro en un dispositivo de lectura antes de publicarlo.

![El informe de exportación muestra los resultados del EPUB para todas las tiendas y de la edición Kindle.](images/publish-es.webp)

<details>
<summary><b>Cómo probamos Boekblok</b></summary>

- Ejecutamos más de 3.500 pruebas automatizadas.
- Comprobamos con EPUBCheck libros de ejemplo creados con los doce temas.
- Probamos la accesibilidad de las páginas exportadas con axe-core. Cinco preguntas le ayudarán a evaluar los aspectos que requieren una revisión manual.
- Simulamos interrupciones y falta de espacio en el disco en cada paso del proceso de guardado.
- Creamos las cinco ediciones del [manual](manual/es/README.md) con Boekblok y comprobamos cada una con EPUBCheck.

</details>

## El manual

<a href="manual/es/README.md"><img src="images/manual-es.jpg" width="145" align="right" alt="Manual de Boekblok"></a>

¿Ya tiene el manuscrito? Empiece por *[Un libro en una tarde](manual/es/1-start/2-afternoon.md)*.

- **[Leer el manual en línea](manual/es/README.md)**
- **[Descargar el manual en formato EPUB](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-es.epub)**

Las cinco ediciones en formato EPUB

[English](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual.epub) · [Nederlands](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-nl.epub) · [Deutsch](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-de.epub) · [Français](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-fr.epub) · [Español](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-es.epub)

<br clear="right">

## Información útil

- **El manuscrito se queda en su Mac.** Puede trabajar sin conexión y sin crear una cuenta.
- **Actualizaciones.** Al iniciarse y después una vez al día, Boekblok busca actualizaciones en GitHub. GitHub recibe su dirección IP, la versión de la aplicación, el nombre del sistema operativo y el tipo de procesador. En **Ajustes** puede desactivar **Buscar actualizaciones automáticamente**.
- **Solo libros electrónicos.** Boekblok no genera archivos para imprenta ni PDF. Aún no admite los sistemas de escritura de derecha a izquierda.
- **Usted escribe el texto.** Boekblok no incluye un generador de texto.

## Preguntas

Consulte el [manual](manual/es/README.md) o [haga su pregunta en GitHub](https://github.com/cyberdeliaAI/boekblok-releases/issues). Los mensajes son públicos. No incluya contraseñas, datos personales ni fragmentos de su manuscrito.

## Licencia

Puede utilizar Boekblok de forma gratuita tanto para uso personal como profesional en tantos ordenadores como desee. El código fuente es cerrado. No está permitido vender la aplicación, modificarla ni distribuirla públicamente. Sus textos y sus libros electrónicos le pertenecen. Los siguientes archivos contienen las condiciones completas y las licencias de terceros. [License.txt](License.txt) · [Third-Party Notices.txt](<Third-Party Notices.txt>)
