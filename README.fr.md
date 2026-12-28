<p align="center"><img src="images/hero-fr.png" alt="Boekblok · Du manuscrit au livre numérique. Le texte et l’aperçu de lecture côte à côte sur Mac."></p>

[English](README.md) · [Nederlands](README.nl.md) · [Deutsch](README.de.md) · **Français** · [Español](README.es.md)

<p align="center"><b><a href="https://github.com/cyberdeliaAI/boekblok-releases/releases/tag/v0.3.0">Télécharger 0.3.0</a></b> &nbsp;·&nbsp; <b><a href="manual/fr/README.md">Lire le manuel</a></b> &nbsp;·&nbsp; <b><a href="https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-fr.epub">Manuel au format EPUB</a></b> &nbsp;·&nbsp; <b><a href="https://boekblok.app/fr/">boekblok.app</a></b></p>

Sur Mac, créez un livre numérique à partir d’un document Word, d’un fichier Markdown ou de texte brut. Vous pouvez aussi importer un fichier EPUB, Kobo EPUB ou HTML pour le retravailler et en publier une nouvelle édition.

Avant l’importation, l’[Inspecteur du livre](manual/fr/2-text/6-ebook.md) affiche les chapitres repérés par Boekblok. Examinez chaque changement de scène ou enregistrez une copie au format Markdown avec les images. Conservez l’original. Si la mise en page est complexe, comparez en particulier les chapitres, les notes et la mise en forme avec l’original.

**Cinq langues.** L’application, l’aide, le livre d’exemple et le manuel sont disponibles en anglais, néerlandais, allemand, français et espagnol. Vous choisissez la langue du livre séparément.

## Télécharger

Il vous faut macOS 14 ou une version ultérieure. Dans le menu Pomme, choisissez *À propos de ce Mac* pour connaître la puce ou le processeur de votre Mac. Ouvrez l’image disque et faites glisser Boekblok dans le dossier Applications. Les deux versions sont signées et ont été vérifiées par Apple.

| Mac | Boekblok 0.3.0 |
|---|---|
| Apple silicon | [Boekblok_0.3.0_mac-arm64.dmg](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok_0.3.0_mac-arm64.dmg) |
| Intel | [Boekblok_0.3.0_mac-x64.dmg](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok_0.3.0_mac-x64.dmg) |

**[Homebrew](https://brew.sh/)**

```sh
brew install --cask cyberdeliaAI/apps/boekblok
```

Si Homebrew vous demande de confirmer que vous faites confiance au cask, [consultez d’abord son contenu](https://github.com/cyberdeliaAI/homebrew-apps/blob/main/Casks/boekblok.rb). Pour n’autoriser que Boekblok, exécutez `brew trust --cask cyberdeliaAI/apps/boekblok`, puis relancez l’installation.

**Mise à jour vers la version 0.3.0** · Sauvegardez vos projets au préalable. Dans la version 0.2.0, choisissez **Boekblok → Rechercher des mises à jour…**. Si vous utilisez la version 0.1.0, installez la nouvelle version manuellement. Pour une installation via Homebrew, exécutez `brew upgrade --cask cyberdeliaAI/apps/boekblok`.

## Un livre, trois espaces de travail

### Écrire

Modifiez le texte tout en suivant le résultat dans l’aperçu. Ajoutez des notes, des tableaux, des lettres, des poèmes et des images. Pour modifier un fichier Markdown dans Boekblok, copiez-le dans le projet. Si vous liez le fichier d’origine, il s’ouvre en lecture seule dans Boekblok. Modifiez-le dans votre éditeur habituel.

![La liste des chapitres, le texte du chapitre « L’inspectrice » et l’aperçu de ce chapitre sur une liseuse.](images/write-fr.webp)

### Mise en page

[Essayez les douze thèmes](https://boekblok.app/fr/#themes) ou comparez-les dans Boekblok avec votre propre texte. La version 0.3.0 en propose six nouveaux, Folio, Cathédrale, Salon, Noir, Atlas et Sonnet. Voyez comment les débuts de chapitre et les changements de scène se présentent sur une liseuse, un téléphone ou une tablette.

![Six variantes du titre de chapitre dans le thème Port, à côté de l’aperçu encadré par une liseuse.](images/design-fr.webp)

### Publier

Vérifiez la couverture, les informations sur le livre et l’accessibilité. Créez un EPUB pour Apple Books, Kobo et les autres librairies, une édition pour Kindle ou les deux à la fois. Les notes de bas de page restent avec leur chapitre. Les notes de fin sont regroupées à la fin du livre. Un lien permet de revenir au passage annoté.

![La vue Publier affiche les détails du livre, la couverture et la vérification de l’accessibilité à côté du texte et de l’aperçu.](images/checks-fr.webp)

## Quatre vérifications pour votre livre

1. **Manuscrit.** Pendant la rédaction, Boekblok signale notamment les images manquantes, les sauts de niveau dans les titres et les notes sans appel.
2. **Exigences des librairies.** Boekblok vérifie la taille des fichiers et les dimensions de la couverture, puis repère les prix et les liens vers d’autres librairies. Chaque librairie décide si elle accepte le livre.
3. **Comparaison du texte.** Boekblok rouvre chaque EPUB et compare son texte à celui du projet. Vérifiez aussi vous-même la mise en forme et la destination des liens.
4. **EPUBCheck.** Cet outil intégré fonctionne hors ligne. En cas d’erreur, la dernière exportation réussie est conservée. Si le rapport indique qu’EPUBCheck n’a pas été exécuté, vérifiez le fichier avant de le transmettre à une librairie.

**Votre livre numérique est prêt** signifie que la comparaison du texte et EPUBCheck n’ont détecté aucune erreur. Conservez le rapport de chaque édition et ouvrez le livre sur un appareil de lecture avant de le publier.

![Le rapport d’exportation présente les résultats de l’EPUB destiné à toutes les librairies et de l’édition Kindle.](images/publish-fr.webp)

<details>
<summary><b>Comment nous testons Boekblok</b></summary>

- Nous effectuons plus de 3 500 tests automatisés.
- Nous vérifions avec EPUBCheck des livres d’exemple créés avec chacun des douze thèmes.
- Nous testons l’accessibilité des pages exportées avec axe-core. Cinq questions vous guident pour les points qui exigent un examen manuel.
- Nous simulons une interruption et un disque plein à chaque étape de l’enregistrement.
- Nous créons les cinq éditions du [manuel](manual/fr/README.md) avec Boekblok et vérifions chacune avec EPUBCheck.

</details>

## Le manuel

<a href="manual/fr/README.md"><img src="images/manual-fr.jpg" width="145" align="right" alt="Le manuel de Boekblok"></a>

Votre manuscrit est prêt ? Commencez par *[Un livre en un après-midi](manual/fr/1-start/2-afternoon.md)*.

- **[Lire le manuel en ligne](manual/fr/README.md)**
- **[Télécharger le manuel au format EPUB](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-fr.epub)**

Les cinq éditions au format EPUB

[English](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual.epub) · [Nederlands](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-nl.epub) · [Deutsch](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-de.epub) · [Français](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-fr.epub) · [Español](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-es.epub)

<br clear="right">

## À savoir

- **Votre manuscrit reste sur votre Mac.** Vous pouvez travailler hors ligne sans créer de compte.
- **Mises à jour.** Au démarrage, puis une fois par jour, Boekblok recherche les mises à jour sur GitHub. GitHub reçoit votre adresse IP, la version de l’application, le nom du système d’exploitation et le type de processeur. Dans **Réglages**, vous pouvez désactiver **Rechercher automatiquement les mises à jour**.
- **Livres numériques uniquement.** Boekblok ne produit ni fichiers pour l’impression ni PDF. Les écritures de droite à gauche ne sont pas encore prises en charge.
- **Vous rédigez votre texte.** Boekblok ne comporte pas de générateur de texte.

## Questions

Consultez le [manuel](manual/fr/README.md) ou [posez votre question sur GitHub](https://github.com/cyberdeliaAI/boekblok-releases/issues). Ces messages sont publics. N’y indiquez ni mot de passe, ni données personnelles, ni extrait de votre manuscrit.

## Licence

Vous pouvez utiliser Boekblok gratuitement à titre personnel ou professionnel sur autant d’ordinateurs que vous le souhaitez. Le code source est fermé. Vous ne pouvez ni vendre l’application, ni la modifier, ni la redistribuer publiquement. Vos textes et vos livres numériques vous appartiennent. Les conditions complètes et les licences des composants tiers figurent dans les fichiers suivants. [License.txt](License.txt) · [Third-Party Notices.txt](<Third-Party Notices.txt>)
