# Découvrir l'islam

*Application web pédagogique pour comprendre l'islam : croyances, pratiques, histoire, Coran, leçons, quiz, résumés, visuels et faits.*

Conçue par Mamour.

## Avertissement

Cette application a une **visée pédagogique et descriptive**. Elle présente les croyances et pratiques telles que les musulmans les décrivent, ainsi que les repères historiques admis par les historiens. Elle ne remplace ni l'enseignement d'un spécialiste ni la lecture des sources. Les passages du Coran sont donnés en **traduction du sens** : seul le texte arabe est considéré comme le Coran par les musulmans.

## Contenu de l'application

| Onglet | Lien direct | Contenu |
|---|---|---|
| Accueil | `#accueil` | Présentation, repères chiffrés, accès aux sections |
| Comprendre | `#comprendre` | 5 piliers de l'islam, 6 piliers de la foi, sources, courants, vie religieuse, glossaire |
| Histoire | `#histoire` | Barres des grandes périodes et frise chronologique filtrable (570 à aujourd'hui) |
| Coran | `#coran` | Structure, compilation, lectures, Al-Fātiḥa et Al-Ikhlāṣ en arabe et en français, versets clés, tableau des 114 sourates avec recherche et filtre |
| Leçons | `#lecons` | 8 leçons courtes avec « À retenir », progression mémorisée |
| Quiz | `#quiz` | 25 questions en 4 thèmes, correction expliquée, meilleur score |
| Résumés | `#resumes` | 6 fiches synthèse imprimables et 12 cartes mémoire |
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
- Hadiths : *Ṣaḥīḥ* d'al-Bukhārī et *Ṣaḥīḥ* de Muslim.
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
- Les polices (Amiri, Inter, Fraunces) viennent de Google Fonts ; hors ligne, des polices du système les remplacent.

## Historique des versions

- **1.0** (décembre 2026) : première version, 9 onglets.
