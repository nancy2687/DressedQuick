# DressedQuick

DressedQuick est une application web de gestion de garde-robe en cours de développement. Le projet propose une interface pour consulter des vêtements, rechercher des pièces selon plusieurs critères et préparer des recommandations adaptées à la météo locale.

**Démo :** https://nancy2687.github.io/DressedQuick/

## Fonctionnalités

- Page d'accueil avec choix de langue.
- Interface disponible en français, anglais, allemand, espagnol et chinois.
- Consultation de la météo par géolocalisation ou saisie d'une ville.
- Affichage de la température et de la prévision via les API Open-Meteo.
- Catalogue initial de vêtements fourni dans `vetement.json`.
- Affichage des vêtements avec leur photo, leur type, leur marque et leur taille.
- Maquettes d'interface pour les filtres, les états des vêtements, le mode photo, les recommandations et l'ajout manuel.

> L'application est un prototype en cours de création. Certaines interfaces sont présentes, mais toutes les interactions ne sont pas encore reliées au JavaScript.

## Technologies

- HTML5
- CSS3
- JavaScript
- JSON
- API de géocodage Open-Meteo
- API de prévisions météo Open-Meteo

Le projet ne nécessite aucun framework, aucune dépendance npm et aucune clé API.

## Lancer le projet

Cloner le dépôt :

```bash
git clone https://github.com/nancy2687/DressedQuick.git
cd DressedQuick
```

Ouvrir ensuite `index.html` dans un navigateur. Pour charger correctement `vetement.json`, il est recommandé de lancer un serveur local :

```bash
python3 -m http.server 8000
```

Puis ouvrir http://localhost:8000/.

## Structure du projet

```text
.
├── index.html          # Page d'accueil et choix de langue
├── français.html       # Interface principale en français
├── anglais.html        # Interface en anglais
├── allemand.html       # Interface en allemand
├── espagnol.html       # Interface en espagnol
├── chinois.html        # Interface en chinois
├── style.css           # Mise en page et thème responsive
├── script_accueil.js   # Redirection vers la page de langue choisie
├── script.js           # Météo et chargement du catalogue
├── vetement.json       # Données des vêtements
└── images/             # Photos du catalogue
```

## Données du catalogue

Les vêtements sont décrits dans `vetement.json` avec notamment :

- le type ;
- la couleur ;
- la marque ;
- la taille ;
- la longueur ;
- la forme ;
- les saisons associées ;
- une photo.

## Fonctionnement de la météo

Lorsqu'elle est disponible, la géolocalisation du navigateur permet d'envoyer la latitude et la longitude aux API Open-Meteo. Si l'autorisation est refusée ou échoue, l'utilisateur peut saisir le nom d'une ville pour effectuer une recherche géographique puis récupérer la météo.

## Améliorations prévues

- Finaliser les recommandations de tenues selon la météo et la saison.
- Relier entièrement les filtres au catalogue.
- Ajouter la gestion persistante des états des vêtements.
- Finaliser l'ajout manuel et l'ajout par photo.
- Corriger et harmoniser les pages dans chaque langue.
- Ajouter des tests et des mécanismes de gestion des erreurs réseau.
