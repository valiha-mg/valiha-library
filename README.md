# Bibliothèque de la valiha

Accords, airs et leçons de la valiha, dans un format ouvert. Ce contenu
alimente l'application Valiha. Il reste libre et lisible sans elle : une leçon
est un fichier MIDI standard et un petit fichier JSON.

Le format exact des fichiers est décrit dans [`FORMAT.md`](FORMAT.md)
(format version 1.2).

## Contenu

| Dossier | Contenu |
|---|---|
| `lessons/` | Les leçons. Une leçon est un dossier. `lessons/index.json` donne le parcours : l'ordre des leçons. |
| `tunings/` | Les accords. Un fichier par type de valiha : note et main de chaque corde. `valiha-16` : valiha en Do. `valiha-16-sol` : valiha en Sol (les cordes fa montées d'un demi-ton). |

Prévu ensuite : les sons de vraies valiha (chaque corde enregistrée une par
une, un dossier par instrument) et les transcriptions du répertoire.

## Une leçon

Un dossier `lessons/<id>/` de deux fichiers :

1. `song.mid` : l'air, en fichier MIDI ;
2. `lesson.json` : titre, consigne, accord visé, tempo, découpage en
   passages, auteur, source, licence.

Les 10 leçons de départ sont produites par `tools/make-lessons.mjs` du dépôt
de code `valiha` (`npm run lessons`). Pour les changer, modifiez ce script,
pas les fichiers.

## Proposer une leçon

Pas besoin de savoir programmer. La marche à suivre est dans
[`FORMAT.md`](FORMAT.md), rubrique « Contribute a lesson ».

## Utilisation par l'application

L'application lit ces fichiers tels quels, comme des fichiers statiques :

- en développement, dans le dossier `../valiha-library` voisin du dépôt de
  code ;
- en ligne, sur https://valiha-mg.github.io/valiha-library/ ;
- hors ligne, dans une copie gardée dans l'application. `npm run sync`, dans
  le dépôt de code, met cette copie à jour depuis la bibliothèque.

## Crédits

Chaque enregistrement, accord, air et leçon porte le nom de son auteur, du
joueur et du facteur de l'instrument quand ils sont connus. Un contenu sans
source, sans licence connue ou sans accord de son auteur n'entre pas dans la
bibliothèque.

## Licence

Creative Commons Attribution, Partage dans les mêmes conditions 4.0
(CC BY-SA 4.0), texte complet dans `LICENSE`. Vous pouvez copier, modifier et
diffuser ce contenu, à condition de citer les auteurs et de garder la même
licence.
