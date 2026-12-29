# Les textes de l'interface du clavier

Les 285 libellés des écrans de réglages de **Worldwide Keyboard
AI**, dans 490 locales.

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

## Les 53 traductions automatiques

**Où :** [`textes/_traduction_machine.tsv`](textes/_traduction_machine.tsv) —
tag, nom de la langue, date, nombre de libellés, note.

53 locales sur 490 ont leur interface traduite **à la machine**, livrées le
2026-12-28. Elles sont en ligne et servent : décision du 2026-12-29, on les
laisse telles quelles.

Chacune était un **moignon** — 5 libellés sur 285, le reste tombant sur
l'anglais — sans corpus assez fourni ni langue parente assez proche pour un
secours régional. La machine était la seule façon de leur donner une
interface dans leur langue.

Les 285 libellés sont là, donc l'interface est complète. **Aucun locuteur ne
les a relues.** Une relecture humaine remplace `textes/<tag>.json` ET retire
la ligne du fichier de trace — les deux, sinon la trace ment.

Les 53 : ada amu atj bal bsq bug car cav cax cbs chr cni crk cso ctu ddn dje
dyo dz emk emp esu gbo gub hch ikt iu jiv kpe kss ktu kwi mad maj mak maz men
mic mix nv ojb oto sas ses sms srr tar tca ter thv ttq txu xav
