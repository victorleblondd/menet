# Menet — proposition de nouveau site pour la commune

Proposition de nouveau site pour la commune de Menet (Cantal, 15400), sur le modèle du site de
[Saint-Bonnet-de-Condat](https://saint-bonnet-de-condat.fr/), publiée avec GitHub Pages :
https://victorleblondd.github.io/menet/

La commune a déjà un site officiel, [menet.fr](https://www.menet.fr/). Tant que la mairie n'a pas adopté
la proposition (`proposition: true` dans `_config.yml`), chaque page affiche un bandeau « Proposition de nouveau
site » qui renvoie vers le site officiel actuel (`site_officiel_actuel`), le site n'est pas référencé par les
moteurs de recherche et les mentions légales sont au nom de l'auteur de la proposition.

GitHub construit le site automatiquement (Jekyll) à chaque modification de la branche `main`.
Aucune installation n'est nécessaire.

## Sources des contenus

- Les avis et les informations pratiques publiés par la mairie (26 novembre 2026 : coupure d'eau rue du Lac, pavillon à louer à l'écoquartier ; juin 2026 : coordonnées).
- Le site actuel de la commune (menet.fr) : horaires d'ouverture au public, rendez-vous de décembre 2026, permanence France Services, déchets, agence postale et bibliothèque, école, salles municipales, associations, commerces, histoire, église, petit patrimoine, lac, chemin des pierres, labels, hébergements, randonnée de la vallée du Violon.
- L'annuaire de l'administration Service-Public (fiche modifiée le 19 novembre 2026) : coordonnées de la mairie.
- Le Répertoire national des élus (version du 20 novembre 2026) et les résultats officiels des municipales de 2026 : le conseil municipal ; la base nationale des intercommunalités (Banatic) : les groupements dont la commune est membre.
- L'Insee (population légale 2023), l'API Découpage administratif (superficie, communes voisines), l'IGN (altitude du bourg, au point de la mairie : 706 m) et l'annuaire de l'éducation (écoles de Menet et de Valette, collège de Riom-ès-Montagnes).
- La base Mérimée (église Saint-Pierre, PA00093549, classée le 1er septembre 1922) et Wikipédia (géographie, histoire, manoir de Fosse, altitudes la plus basse et la plus haute).
- L'office de tourisme Destination Haut Cantal (fiches du puy de Menoire et du chemin des pierres sculptées, bureau de Riom-ès-Montagnes), Gîtes de France (gîte de la Fage), le site du village vacances du lac de Menet et l'affiche de Cantal Habitat (pavillon à louer).
- La communauté de communes du Pays Gentiane (France Services), la pharmacie Santé et Montagnes et VigiEau (sécheresse, consulté le 1er décembre 2026).

## À confirmer avec la mairie

- **Horaires de la mairie** : le site reprend ceux du site de la commune (lundi et vendredi 9 h – 12 h et 14 h 30 – 16 h 30 ;
  mardi et jeudi 9 h – 12 h ; mercredi matin en télétravail, donc fermée au public). L'annuaire Service-Public indique aussi
  une ouverture le mercredi, de 9 h à 12 h.
- **Courriel** : le site reprend mairie.menet@orange.fr (fiche « Infos pratiques » de la mairie, mentions légales de menet.fr,
  Banatic) ; l'annuaire Service-Public donne secretariat@menet.fr.
- **Orthographe des noms des élus** : le Répertoire national des élus les donne en majuscules, sans accents (par exemple VAISSIERE, SEROUDE).
- Horaires de l'agence postale (mardi – samedi, 9 h – 12 h) et de la déchetterie (indiqués par la commune), tarifs des salles,
  transport à la demande (jours et transporteur), associations actives, hébergements.

## Ajouter un avis « Infos & Alertes »

1. Ouvrir `_data/infos_alertes.yml` et copier le modèle (en tête du fichier) **tout en haut de la liste** :
   date, type (`alerte` ou `info`), thème (`eau`, `travaux` ou `vie`), titre, résumé, et le texte de l'avis.
2. Si l'avis est une affiche : déposer le PDF dans le dossier `documents/infos-alertes/`, nommé
   `AAAA-MM-JJ-sujet-court.pdf` (sans accents ni espaces), et indiquer son nom dans le champ `pdf`.

L'avis apparaît alors sur la page Infos & Alertes et sur l'accueil.
Une alerte récente s'affiche aussi en bandeau rouge sur l'accueil pendant 3 jours
(ou jusqu'à la date indiquée dans `bandeau_jusquau`).

**Affiche disponible en ligne (image ou PDF) :** au lieu de déposer le fichier, ajouter une ligne
`adresse  documents/infos-alertes/AAAA-MM-JJ-sujet.pdf` dans `outils/fichiers-a-recuperer.txt`.
GitHub télécharge le fichier, convertit une image en PDF A4 et l'ajoute au site
(`.github/workflows/recuperer-fichiers.yml`). Plusieurs images séparées par `|` donnent un PDF de plusieurs pages.
Les affiches où figurent des personnes restent en texte, sans PDF.

## Ajouter une séance du conseil municipal

Ouvrir `_data/elus.yml` et remplacer `seances: []` par la séance (modèle dans le fichier) : date, date affichée
et points de l'ordre du jour. Les séances suivantes s'ajoutent **en tête de la liste**. Elles apparaissent sur la
page Conseil municipal (`/conseil-municipal/#seances`).

## Ajouter un rendez-vous à l'agenda

Ouvrir `_data/agenda.yml` et ajouter le rendez-vous à sa place, dans l'ordre chronologique : date, date de fin
(facultative), date affichée, titre, détail et lieu (facultatifs). Les six prochains rendez-vous s'affichent sur
l'accueil (la rubrique n'apparaît que s'il y en a), tous sur la page Vie locale ; un rendez-vous passé disparaît
tout seul le lendemain. Quand la liste est vide, elle s'écrit `[]`.

## Ajouter un document à l'affichage légal

1. Déposer le PDF dans le dossier `documents/affichage-legal/`, nommé `AAAA-MM-JJ-sujet-court.pdf`
   (ou ajouter son adresse dans `outils/fichiers-a-recuperer.txt`).
2. Ouvrir `_data/affichage_legal.yml` et copier le modèle **en tête de la liste `documents`** :
   date de publication, type (`compte-rendu`, `deliberation`, `proces-verbal`, `convocation`,
   `arrete-municipal`, `arrete-prefectoral` ou `divers`), numéro (facultatif), titre, nom du PDF.

Les filtres par type et par année apparaissent dès le premier document. Les années proposées se règlent
dans le même fichier (`annees`) ; le filtre « Année » n'apparaît qu'à partir de deux années.

## Sécheresse

Les encadrés « Sécheresse » (pages Infos & Alertes et Vie pratique) se règlent dans `_data/secheresse.yml` :
`actif: true` avec le niveau et l'arrêté en vigueur (d'après vigieau.gouv.fr), `actif: false` quand les
restrictions sont levées (situation au 1er décembre 2026).

## Publier une version (Release)

Pour marquer une version importante, ajouter un fichier `outils/versions/vX.Y.Z.md`
(par exemple `v1.0.0.md`) : titre, commit marqué, puis les notes.
GitHub crée alors la Release correspondante (`.github/workflows/publier-version.yml`).

## Modifier les informations

| À modifier | Fichier |
|---|---|
| Adresse, téléphone, courriel, horaires de la mairie | `_data/mairie.yml` |
| Maire, adjoints, conseillers, séances du conseil | `_data/elus.yml` |
| Rendez-vous | `_data/agenda.yml` |
| Menu principal | `_data/navigation.yml` |
| Bandeau d'annonce temporaire de l'accueil (texte, dernier jour d'affichage) | `_data/annonce.yml` |
| Encadrés « Sécheresse » (afficher ou masquer, niveau, arrêté) | `_data/secheresse.yml` |
| Pages | `mairie.html`, `vie-pratique.html`, `vie-locale.html`, `decouvrir.html`… |
| Apparence | `assets/css/site.css` (augmenter le numéro `?v=` dans `_includes/head.html` à chaque changement) |
| Proposition / site adopté par la commune | `_config.yml` (`proposition`, `site_officiel_actuel`) |

## Le jour où la mairie adopte le site

1. Dans `_config.yml`, passer `proposition` à `false` (le bandeau disparaît, le site devient référençable
   et les mentions légales passent au nom de la commune).
2. Avec un nom de domaine (au nom de la mairie) : ajouter un fichier `CNAME`
   contenant le domaine, mettre `url` sur `https://le-domaine.fr` et `baseurl` sur `""`, puis configurer la zone DNS
   (comme pour Saint-Bonnet-de-Condat).

## Organisation

- `_layouts/` : gabarits communs des pages
- `_includes/` : éléments réutilisés (avis, agenda, horaires, icônes, dates en français)
- `assets/images/` : photos (bourg, église, pont sur la Sumène) et blason du Cantal
- `documents/infos-alertes/` : avis en PDF
- `documents/affichage-legal/` : documents de l'affichage légal en PDF

## Crédits

- Photographie du bourg : Olivier, [Flickr, via Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Menet.jpg), licence CC BY 2.0, image réduite.
- Photographie de l'église Saint-Pierre : Père Igor, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Menet_%C3%A9glise_(2).JPG), licence CC BY-SA 3.0, image réduite.
- Photographie d'un pont sur la Sumène : Tournasol7, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Bridge_over_the_Sumene_river_in_Menet_(1).jpg), licence CC BY 4.0, image réduite.
- Blason du Cantal : dessin de Gretaz et contributeurs (Wikimedia Commons), licence CC BY-SA 3.0, image adaptée.
