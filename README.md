# 🌊 Abyss Diving
![alt text](./app/assets/icon.png "Title")
## Projet Abyss – Ordinateur de plongée

**Équipe :** Arno Tribolet, Nathan Füllemann, Mathéo Lopez  
**Durée :** 3 semaines  
**Objectif :** Concevoir un ordinateur de plongée permettant de plonger en toute sécurité.

---

## 📖 Documentation

### 🔹 API
- [Documentation API](./docs/API/api.md)

### 🔹 Application mobile
- [Bluetooth & synchronisation](./docs/APP/bluetooth.md)
- [Présentation de l’application](./docs/APP/readme.md)

### 🔹 Base de données
- [Description de la base de données](./docs/database/db.md)
- Diagramme entité-association :  
  ![Database](./docs/database/database.png)
- Diagramme de classes :  
  ![Diagramme classes](./docs/database/diagram_class.png)

### 🔹 Mockups
- [Présentation des maquettes](./docs/mockup/mockup.md)
- 📱 Mockups téléphone : [mockup/phone](./docs/mockup/phone)  
- 💻 Mockups ordinateur : [mockup/computer](./docs/mockup/computer)

### 🔹 Schémas & Architecture
- [Algorithme de décompression](s./docs/algo_decompression.md)
- [Architecture générale](./docs/architecture.md)  
  ![Architecture](./docs/Architecture.png)
- [Choix techniques](./docs/technical_choices.md)
- Diagramme d’intégration :  
  ![Integration](./docs/schema/integration.png)
- Shema montage électrique:  [Shema](./docs/shema_montage.pdf)

---
## Architecture du projet

![](./Architecture.png)

### Ordinateur de plongée

L'ordinateur est composé d'un Raspberry Pi et les capteurs y sont connectés. Il y aura un capteur de profondeur, de température, un magnetometre connectés en I2C au Raspberry Pi. Puis des boutons et un écran pour la navigation dans les menus et l'affichage des données.

### App

L'ordinateur peut se connecter à une application mobile via Bluetooth. Cette application permet de voir et modifier les paramètres, télécharger et afficher les logs des plongées et de vérifier s'il y a des mises à jour et les installer sur l'ordinateur.

### Server

Ce serveur est un serveur de mises à jour. Il contiendra uniquement la dernière version et les informations la concernant.

### Database

Cette base de données dans le cloud permet de se connecter avec n'importe quel appareil pour stocker et accéder aux logs des plongées.
## Choix techniques

### Hardware

### Raspberry Pi

Nous avons choisi d’utiliser un Raspberry Pi Zero 2 W comme cœur de notre ordinateur de plongée. Ce choix s’explique par plusieurs raisons techniques :

- Puissance de calcul suffisante : le Raspberry Pi Zero 2 W intègre un processeur quad-core capable de gérer simultanément les calculs de décompression, l’affichage en temps réel des informations et la communication sans fil, sans risque de saturation.

- Connectivité : il dispose d’une interface Bluetooth intégrée, ce qui simplifie la synchronisation des plongées avec un smartphone et l’export des données vers l'application, sans nécessiter de module supplémentaire.

- Compatibilité logicielle : grâce à son environnement Linux, il est possible d’utiliser des bibliothèques logicielles existantes (gestion des capteurs via I²C/SPI, interface graphique, stockage des données, etc.), ce qui accélère le développement.

- Écosystème riche : le Raspberry Pi possède une documentation abondante, ce qui est utile pour le developpement rapide.

- Consommation faible : le modèle Zero 2 W a une consommation énergétique faible tout en ayant une puissance de calcul suffisante, compatible avec une alimentation sur batterie 18650, ce qui permet plusieurs heures d’autonomie.

- Compacité : son petit format permet une intégration facile dans un boîtier étanche à fixer sur le poignet du plongeur.

Nous la programmation du Raspberry Pi, nous utiliserons Python car il existe des librairies relativement facile à utiliser pour communiquer avec les capteurs via I2C.

### Capteur de pression (profondeur)

Nous avons retenu un capteur barométrique haute précision MS5837.

- Plage de mesure adaptée : jusqu’à 30 bar selon le modèle, ce qui permet de couvrir la plongée loisir et technique (jusqu'à 290m de profondeur).

- Précision élevée : résolution de l’ordre du centimètre.

- Interface I²C : simplifie l’intégration avec le Raspberry Pi et permet d’utiliser plusieurs capteurs en parallèle si nécessaire.

- Faible consommation : adapté à une utilisation sur batterie.

- Capteur de température : le capteur MS5837 fait aussi office de thermomètre, ce qui simplifie et réduit le nombre de capteurs nécessaire.

### Batterie

Le système est alimenté par une batterie Li-ion 18650 de 3500 mAh.

- Capacité suffisante : autonomie estimée entre 3 et 5 heures selon la charge.

- Format standard : facilement remplaçable et rechargeable.

### Ecran

Nous avons choisi un écran graphique rectangulaire avec interface I²C.

- Disponibilité : l'écran a été choisi car il était disponnible au MakeLab et répondait à nos besoins.

- Lisibilité : affichage clair des données essentielles (profondeur, temps, NDL, compas).

- Compacité : format adapté pour un boîtier portable à fixer sur le poignet du plongeur.

- Faible consommation : technologie TFT basse consommation, pour préserver l’autonomie.

- Programmabilité : compatible avec des bibliothèques graphiques déjà existantes.

## Landing page
Site web Html avec tailwind pour se passer du CSS. Le site est fourni par un serveur web express nodejs simple qui le publie en ligne sur le port 3000.

## Application mobile

Nous avons choisi de développer une application mobile pour Android et iOS en **React Native**

### Technologie

* **Framework choisi** : React Native (JavaScript/TypeScript).

  * Développement cross-platform (Android + iOS).

* **Librairies principales** :

  * `react-native-ble-plx` pour la gestion du Bluetooth Low Energy (BLE).
  * `react-navigation` pour la navigation entre les écrans.
  * `redux-toolkit` ou `zustand` pour la gestion d’état global.
### Fonctionnalités principales

1. **Connexion et synchronisation**

   * Connexion Bluetooth Low Energy (BLE) avec le Raspberry Pi Zero 2 W.
   * Transfert sécurisé des données de plongée.
   * Vérification d’intégrité après transfert.

2. **Gestion des plongées**

   * Historique des plongées stocké
   * Affichage des statistiques clés :

     * profondeur max, durée totale, NDL, température, etc.
   * Graphiques interactifs (ex : courbe de profondeur, température).

3. **Enrichissement des plongées**

   * Ajout de photos, notes, localisation GPS.
   * Gestion des informations du binôme et de l’équipement.

4. **Synchronisation cloud**

   * API REST (backend Node.js/Express) communiquant avec PostgreSQL.
   * Upload des plongées et des photos.
   * Multi-device : accès aux plongées depuis n’importe quel smartphone connecté.

### Architecture logicielle

* **Pattern MVVM** (Model – View – ViewModel) pour séparer la logique et l’affichage.
* **Sécurité** :
  * Connexion chiffrée BLE.
  * Communication HTTPS avec le cloud.
  * Authentification JWT (token) pour la V2.

## Base de données
Base de donnée choisis PostgressSQL car simple à prendre en main. Elle prend en compte les champs JSON/JSONB ce qui nous permet d’avoir des champs semi-structurés si besoin (par exemple pour stocker des données capteurs).
## Cloud
Il nous faut un hébergement cloud containerisé car facile à déployer, scalable, pas besoin de gérer l’infrastructure lourde et en plus permet d’accéder partout aux plongées enregistrées et synchroniser avec l’appli mobile.
## Interaction entre les différents composants
![interaction](./schema/integration.png "Title")
Description détaillée du flux de données
### Phase 1 : Stockage local pendant la plongée
L'ordinateur Abyss fonctionne de manière totalement autonome :
- Enregistrement des mesures en temps réel dans sa mémoire locale
- Calculs des statistiques de sécurité (NDL, décompression)
- Logging de toutes les alertes avec leur niveau de gravité
- Aucune dépendance réseau ou Bluetooth pendant la plongée

### Phase 2 : Calcul des statistiques finales
À la fin de la plongée, l'ordinateur :

- Calcule les statistiques complètes (profondeur moyenne, etc.)
- Génère le résumé de plongée avec tous les événements
- Prépare les données pour la synchronisation

### Phase 3 : Synchronisation Bluetooth
Le plongeur connecte son téléphone à l'ordinateur :

- Connexion automatique via Bluetooth quand l'app mobile s'ouvre
- Transfer complet de toutes les données de plongée
- Vérification d'intégrité des données transférées
- Stockage local sur le téléphone pour consultation hors-ligne

### Phase 4 : Enrichissement via l'application mobile
Le plongeur peut enrichir ses données :

- Ajout de photos prises pendant ou après la plongée
- Saisie d'informations contextuelles (lieu exact, conditions)
- Ajout de notes personnelles et informations sur le binôme
- Saisie des détails d'équipement utilisé

### Phase 5 : Synchronisation cloud
L'application mobile synchronise avec le cloud :

- Stockage des images dans un service de stockage dédié
- Sauvegarde complète de l'historique de plongée
- Synchronisation multi-appareils possible

## Workflow
 Le workflow se partage en 2 parties. Le firmware et l'application mobile.
 
### CI/CD Firmware

Le déploiement est automatisé via GitHub Actions et se déclenche :

- **Sur push vers `main`** : Déploiement complet
- **Sur push vers `feature/**`** : Tests uniquement
- **Uniquement si les fichiers dans `firmware/`** sont modifiés

#### Pipeline CI/CD

1. **Tests et Qualité** :
   - Vérification du formatage avec Black
   - Linting avec Flake8
   - Exécution des tests avec Pytest

2. **Build et Déploiement** (uniquement sur `main`) :
   - Téléchargement des dépendances pour ARM (Raspberry Pi)
   - Construction du package wheel
   - Création de l'archive de déploiement
   - Upload via FTP vers le serveur

3. **Déploiement sur le Raspberry**
   -  À ce stade, le déploiement se fait manuellement. À terme, il sera géré par l'application. 

### CI/CD Application mobile

Le déploiement est entièrement automatisé via GitHub Actions :

#### Déclenchement
- **Push sur `main`** : Build et déploiement complet
- **Push sur `feature/**`** : Tests et validation uniquement
- **Condition** : Modifications dans le dossier `app/`

#### Étapes du Pipeline

##### 1. **Tests & Qualité** (sur toutes les branches)
```yaml
- Installation des dépendances Node.js
- Linting avec ESLint
- Exécution des tests unitaires Jest
```

##### 2. **Build Android** (uniquement sur `main`)
```yaml
- Setup Node.js LTS + Java JDK 17
- Installation des dépendances
- Build APK de production (./gradlew assembleRelease)
- Déploiement automatique via FTP
```
##### 3. **Déploiement sur Android**
   -  À ce stade, le déploiement se fait manuellement. À terme, il sera géré par l'application.

#### Variables d'environnement du pipeline
```yaml
NODE_VERSION: 'lts/*'    # Version Node.js LTS
W_DIRECTORY: './app'     # Répertoire de travail
```

## ✨ Fonctionnalités

### 1. Mesures et affichage en temps réel
- Profondeur actuelle & maximale
- Temps de plongée écoulé
- Limite de non-décompression (NDL)
- Vitesse de remontée (alerte en cas de remontée trop rapide)
- Changement de gaz respiratoire (air, nitrox)
- Température de l’eau

### 2. Gestion de la sécurité
- Alertes visuelles et/ou sonores
- Paliers de décompression si la NDL est dépassée
- Temps de surface minimum avant plongée suivante
- Temps minimum avant de prendre l’avion

### 3. Navigation
- Compas numérique intégré

### 4. Historique et suivi
- Sauvegarde automatique des plongées
- Consultation directe sur l’ordinateur
- Synchronisation via Bluetooth avec l’application mobile

### 5. Interface et ergonomie
- Jauge de batterie
- Écran lisible sous l’eau
- Boutons utilisables avec des gants
- Menus intuitifs

### 6. Extensions (optionnel / avancé)
- **Air Integration** : mesure de la pression de la bouteille via un capteur sans fil

---

## 📚 Glossaire

- **NDL (No Decompression Limit)**: Le temps maximum qu’un plongeur peut rester à une certaine profondeur sans avoir besoin d’effectuer de paliers de décompression lors de la remontée. Un palier de sécurité est effectué à chaque plongée mais en cas d'urgence, il peut être omis. Passé ce temps NDL, la plongée passe d'une plongée récréative à une plongée technique.
  
- **Palier de décompression**: Arrêt d'une certaine durée à une certaine profondeur pendant la remontée, que le plongeur doit respecter. Dans la plongée récréative, le palier de décompression n'est pas obligatoire mais est réalisé pour éviter un accident de décompression. Il dure généralement de 3 à 5 minutes à 5 mètres de profondeur mais peut varier suivant la plongée effectuée. 
  
- **Accident de décompression**: Quand on plonge, la pression augmente et l’azote de l’air respiré se dissout dans le sang et les tissus. Lors de la remontée, si on remonte lentement, l’azote a le temps de s’éliminer progressivement par la respiration. Si on remonte trop vite ou si on dépasse la NDL sans faire les paliers, l’azote se libère brutalement et forme des bulles dans le corps.
Formes bénignes :
  - Douleurs articulaires et musculaires ("les bends").
  - Fatigue inhabituelle.
  - Démangeaisons, éruptions cutanées.
  - Formes graves :
     - Atteinte neurologique (vertiges, paralysies, troubles de la vision, perte de conscience).
     - Atteinte respiratoire (toux, essoufflement, douleur thoracique).
     - Atteinte circulatoire pouvant mener au décès.
- **Nitrox**: L'air est composé de 21% d'oxygène et 78% d'azote. Le Nitrox (aussi appelé EANx pour Enriched Air Nitrox) est un mélange respiratoire utilisé en plongée composé d’oxygène (O₂) en proportion plus élevée que l’air normal et d’azote (N₂) en proportion réduite (généralement de 32% à 40% d'oxygène). Réduire la part d’azote respiré apporte plusieurs avantages:
- Moins d’azote absorbé par le corps → donc moins de risque d’accident de décompression.
- NDL plus longues (limites de non-décompression augmentées) → on peut rester plus longtemps à une certaine profondeur qu’avec l’air.
- Moins de fatigue après la plongée (effet souvent ressenti par les plongeurs au Nitrox).
Mais il comporte aussi un désavantage majeur. En profondeur, une trop grande quantité d'oxygène devient toxic pour l'homme. C'est pour cela que chaque gaz à un MOD (Maximum Operating Depth). Plus la proportion d'oxygène est grande, plus le MOD est petit. 
- **MOD** (Maximum Operating Depth): La profondeur maximale à laquelle on peut utiliser un gaz respiratoire en toute sécurité sans risque de toxicité de l’oxygène. Quand on plonge avec de l’air ou du Nitrox, la pression partielle d’oxygène (PpO₂) augmente avec la profondeur.
Au-delà d’une certaine valeur (généralement 1,4 bar en plongée récréative, 1,6 bar en plongée technique), l’oxygène devient toxique pour le système nerveux.
Cela peut provoquer une crise hyperoxique sous l’eau → convulsions, perte de connaissance, noyade.
Le MOD définit donc une limite de profondeur à ne pas dépasser pour rester en sécurité.