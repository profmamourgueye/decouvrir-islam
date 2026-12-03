# Découvrir l'islam

*Application web pédagogique pour comprendre l'islam : croyances, rites, Coran expliqué, mémorisation, prophètes, histoire, leçons, quiz, résumés, visuels et faits.*

Conçue par Mamour.

## Avertissement

Cette application a une **visée pédagogique et descriptive**. Elle présente les croyances et pratiques telles que les musulmans les décrivent, ainsi que les repères historiques admis par les historiens. Elle ne remplace ni l'enseignement d'un spécialiste ni la lecture des sources. Les passages du Coran sont donnés en **traduction du sens** : seul le texte arabe est considéré comme le Coran par les musulmans.

## Contenu de l'application

| Onglet | Lien direct | Contenu |
|---|---|---|
| Accueil | `#accueil` | Présentation, repères chiffrés, accès aux sections |
| Comprendre | `#comprendre` | 5 piliers de l'islam, 6 piliers de la foi, sources, courants, vie religieuse, glossaire |
| Rites | `#rites` | Les 5 statuts (obligatoire, recommandé…), petite et grande ablution, ablution sèche, prière pas à pas, oublis dans la prière ; obligations comparées des 4 écoles ; moyens mnémotechniques |
| Coran | `#coran` | Structure, compilation, versets clés, 14 sourates expliquées (arabe, translittération, traduction, explication, contexte de révélation), tableau des 114 sourates |
| Mémoriser | `#memoriser` | 10 techniques de mémorisation, programme « nouveau, récent, ancien », entraîneur : lecture, premier mot, mots masqués, verset suivant, compteur de récitations |
| Prophètes | `#prophetes` | 13 récits (Adam, Nūḥ, Hūd, Ṣāliḥ, Ibrāhīm, Yūsuf, Mūsā, Dāwūd, Sulaymān, Ayyūb, Yūnus, ʿĪsā, Muḥammad) avec anecdotes et références, liste des 25 prophètes |
| Histoire | `#histoire` | Grandes périodes et frise filtrable de 570 à aujourd'hui, dont l'islam en Afrique de l'Ouest et au Sénégal |
| Leçons | `#lecons` | 8 leçons courtes avec « À retenir », progression mémorisée |
| Quiz | `#quiz` | 48 questions en 6 thèmes (bases, rites, Coran, prophètes, histoire, pratique), correction expliquée, meilleur score |
| Résumés | `#resumes` | 10 fiches synthèse imprimables (dont ablutions, prière, statuts, islam au Sénégal) et 20 cartes mémoire |
| Visuels | `#visuels` | Infographies : piliers, prières, étapes du Hajj, sourates par période, dynasties |
| Faits | `#faits` | 15 faits sourcés, tirage au hasard |

Fonctions principales : thème clair ou sombre, affichage adapté au téléphone, impression des fiches, aucune installation ni compte nécessaire.

## Fichiers à déposer

```
index.html   ← l'application (tout est inclus dans ce fichier)
.nojekyll    ← fichier vide, facultatif
README.md    ← ce document
```

## Mise en ligne sur GitHub Pages

1. Sur GitHub, cliquer sur **New repository**. Nom proposé : `decouvrir-islam`. Visibilité : **Public** (GitHub Pages est gratuit pour les dépôts publics). Cliquer sur **Create repository**.
2. Dans le dépôt, cliquer sur **Add file → Upload files**, déposer les 3 fichiers dézippés, puis **Commit changes**. Le fichier `.nojekyll` peut être masqué sur l'ordinateur (il commence par un point) ; il est facultatif.
3. Aller dans **Settings → Pages**. Sous *Build and deployment*, choisir **Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**.
4. Attendre 1 à 2 minutes. Le lien a la forme : `https://<identifiant>.github.io/decouvrir-islam/`
5. Liens directs vers un onglet : `https://<identifiant>.github.io/decouvrir-islam/#quiz`, `…/#coran`, etc.
6. Sur téléphone : ouvrir le lien puis « Ajouter à l'écran d'accueil » pour l'utiliser comme une application.

## Mettre à jour

Redéposer le nouveau `index.html` sous le même nom (Add file → Upload files → Commit changes). Le site se met à jour en 1 à 2 minutes.

## Variante en ligne de commande

```bash
git init
git add index.html README.md .nojekyll
git commit -m "Version 1.0"
git branch -M main
git remote add origin https://github.com/<identifiant>/decouvrir-islam.git
git push -u origin main
```

Puis activer **Settings → Pages** comme ci-dessus.

## Référentiels et sources

- Le Coran, édition dite « du Caire » (1924) pour la numérotation (114 sourates, 6 236 versets) et le classement mecquois / médinois.
- Traductions françaises du sens : Muhammad Hamidullah ; Denise Masson. Vérification conseillée sur [quran.com](https://quran.com/fr) ou [tanzil.net](https://tanzil.net).
- Hadiths : *Ṣaḥīḥ* d'al-Bukhārī et *Ṣaḥīḥ* de Muslim ; *Jāmiʿ* d'al-Tirmidhī.
- Droit (fiqh) : al-Akhḍarī, *Mukhtaṣar* ; Ibn ʿĀshir, *al-Murshid al-muʿīn* (école malikite) ; ʿAbd al-Raḥmān al-Jazīrī, *al-Fiqh ʿalā l-madhāhib al-arbaʿa* (comparaison des écoles).
- Exégèse : Ibn Kathīr, *Tafsīr* et *Qiṣaṣ al-anbiyāʾ* ; al-Ṭabarī, *Tafsīr* ; al-Wāḥidī, *Asbāb al-nuzūl*.
- *Encyclopaedia of Islam*, Brill.
- Pew Research Center : *The Future of the Global Muslim Population* (2011), *The Changing Global Religious Landscape* (2017).
- Hugh Kennedy, *The Prophet and the Age of the Caliphates*.
- Ira Lapidus, *A History of Islamic Societies*.
- UNESCO (Tombouctou, Djenné, calligraphie arabe, Année internationale de la lumière 2015).

## Limites

- Les dates des débuts de l'islam viennent de sources rédigées un à deux siècles après les faits ; elles sont données comme approximatives.
- Les pourcentages (sunnites, chiites) et effectifs sont des estimations.
- Le classement mecquois / médinois de certaines sourates fait débat entre savants.
- Les traductions sont des traductions du sens, rédigées d'après les traductions de référence ; elles ne reproduisent pas mot pour mot une traduction publiée.
- Le module Rites suit d'abord l'école malikite et signale les principales divergences ; il ne remplace pas l'avis d'un imam ou d'un enseignant pour une question personnelle.
- Le texte arabe des sourates (lecture de Ḥafṣ) doit être vérifié sur un mushaf ; les translittérations sont simplifiées et ne remplacent pas l'écoute d'un récitateur.
- Les contextes de révélation viennent de récits dont l'authenticité varie ; les divergences sont indiquées.
- Les polices (Amiri, Inter, Fraunces) viennent de Google Fonts ; hors ligne, des polices du système les remplacent.

## Historique des versions

- **1.0** (2 décembre 2026) : première version, 9 onglets.
- **1.1** (3 décembre 2026) : onglets Rites, Mémoriser et Prophètes ; sourates expliquées ; histoire de l'islam en Afrique de l'Ouest ; quiz, fiches et cartes enrichis.
