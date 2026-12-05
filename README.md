# Les textes de l'interface du clavier

Les 275 libellés des écrans de réglages de **Worldwide Keyboard
AI**, dans 422 locales.

Ils sont ici et pas dans l'APK parce qu'ils y pèseraient ~9 Mo de XML pour
des écrans qu'on ouvre rarement, et pas dans `clavier-langues` parce que ce
ne sont pas des données de langue : un dictionnaire et un libellé de bouton
n'ont ni la même source, ni le même cycle de vie, ni les mêmes relecteurs.

## Ce qu'il y a dedans

    catalogue.tsv          bcp47<TAB>fichier<TAB>taille<TAB>sha256<TAB>chaînes
    textes/<bcp47>.json    nom du libellé → texte

`textes/en.json` est la référence : toute clé absente d'une autre locale y
retombe. Le clavier lit le catalogue, télécharge le fichier de sa langue de
système, vérifie l'empreinte, et le garde à côté de ses données.

## Corriger une traduction

Un fichier, une locale, une clé par ligne : éditez `textes/<bcp47>.json` et
proposez la modification. Rien d'autre ne bouge — ni l'application, ni les
dictionnaires. La qualité annoncée pour chaque langue est dite dans
`traductions_de_linterface.md`, côté clavier : certaines sont écrites par un
locuteur, d'autres attendent une relecture, et le fichier le dit.

## Licence

MIT (voir `LICENSE`). C'est notre travail : aucune de ces phrases n'est
reprise d'un autre projet.
