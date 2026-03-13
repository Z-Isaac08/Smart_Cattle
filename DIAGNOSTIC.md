# Rapport de Diagnostic - Projet Smart Cattle

## 1. Vue d'ensemble du projet
Le projet "Smart Cattle" est un système de suivi intelligent des bovins composé de trois couches principales :
*   **Application Mobile (`smartcattle/`)** : Interface React Native (Expo).
*   **Backend Node.js (`smartcattle/backend/`)** : API Express gérant les données des capteurs et la communication temps réel (Socket.io).
*   **Intelligence Artificielle (`IA/`)** : Service de prédiction de santé basé sur Flask et Scikit-Learn.

## 2. Problèmes Identifiés

### Architecture et Intégration
*   **Isolation des composants** : L'application mobile affiche actuellement des données statiques ("Betty", "Zébu") et n'est pas connectée au backend Node.js.
*   **Fragmentation du Backend** : Le dossier `backend/` contient plusieurs points d'entrée (`Api.js`, `test.js`) et des sous-projets Redondants (`capteurs/`, `afficheurs/`).
*   **Communication IA** : Le service Flask (`IA/script.py`) est prêt à recevoir des données, mais aucun appel n'est effectué depuis le backend ou l'application mobile.

### Configuration et Maintenance
*   **URLs codées en dur** : Présence d'adresses IP locales (ex: `192.168.1.140`) dans le code frontend, ce qui casse la portabilité.
*   **Absence de variables d'environnement** : Manque de fichiers `.env` pour configurer les ports et les accès à la base de données MongoDB.
*   **Hygiène du dépôt** : Présence de fichiers temporaires Office (`.odt`, `~$...`) et de fichiers `.tmp` dans les dossiers de code.

### Problèmes Techniques
*   **Encodage** : Le fichier `IA/requirements.txt` était initialement encodé en UTF-16, empêchant sa lecture correcte par les outils standards de gestion de paquets Python.
*   **Dépendances** : Certains sous-projets (`afficheurs/`) ont des dépendances de presets Jest manquantes.

## 3. Actions Correctives Immédiates Effectuées
1.  **Nettoyage** : Suppression des fichiers temporaires et des documents Office inutiles.
2.  **Standardisation** : Conversion de `IA/requirements.txt` en UTF-8 textuel.
3.  **Configuration** : Ajout d'un modèle `smartcattle/backend/.env.example` pour documenter les variables nécessaires.
4.  **Validation IA** : Vérification de la capacité de chargement des modèles `model.pkl` et `scaler.pkl`.

## 4. Recommandations Futures
1.  **Centralisation** : Fusionner `Api.js` et la logique Socket.io dans un serveur backend unique et structuré.
2.  **Intégration Mobile** : Remplacer les données statiques dans `Home.js` par des appels vers le backend via une bibliothèque comme `axios`.
3.  **Portabilité** : Utiliser `Constants.expoConfig.extra` ou des variables d'environnement pour gérer les URLs des services selon l'environnement (dev/prod).
4.  **Dockerisation** : Créer un `docker-compose.yml` pour lancer simultanément MongoDB, le backend Node.js et le service IA Flask.
