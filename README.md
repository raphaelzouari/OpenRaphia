# Raphia

Raphia est un assistant personnel avec une interface en français. Il utilise un modèle de langage local via [Ollama](https://ollama.com/). Le projet est composé de fichiers HTML, CSS et JavaScript natifs : aucune compilation ni dépendance Node.js n'est requise.

## Prérequis

- Un ordinateur sous Windows, macOS ou Linux.
- [Python 3](https://www.python.org/downloads/) pour lancer le serveur web local.
- [Ollama](https://ollama.com/download) et un modèle compatible installé sur l'ordinateur.
- Un navigateur récent. La reconnaissance vocale dépend des fonctionnalités disponibles dans le navigateur.

## Installation

1. Installez Ollama depuis [ollama.com/download](https://ollama.com/download).
2. Ouvrez un terminal et téléchargez le modèle utilisé par défaut :

   ```sh
   ollama pull qwen3:4b
   ```

   Ce modèle demande plusieurs gigaoctets d'espace disque. Vous pouvez choisir un autre modèle compatible et le sélectionner ensuite dans les réglages de Raphia.

3. Vérifiez que le modèle est disponible :

   ```sh
   ollama list
   ```

   Ollama démarre généralement automatiquement après son installation. Si nécessaire, lancez-le avec :

   ```sh
   ollama serve
   ```

4. Téléchargez ou clonez ce dépôt, puis ouvrez un terminal dans le dossier du projet.
5. Démarrez le serveur web local :

   ```sh
   python3 -m http.server 8000
   ```

   Sous Windows, la commande peut être `python -m http.server 8000`.

6. Ouvrez [http://localhost:8000/](http://localhost:8000/) dans votre navigateur.
7. Dans Raphia, ouvrez **Réglages**, vérifiez l'adresse `http://localhost:11434` et le nom du modèle `qwen3:4b`, puis sélectionnez **Tester la connexion**.

Pour arrêter le serveur web, revenez au terminal et faites `Ctrl+C`. Ollama doit rester lancé pendant l'utilisation de l'assistant.

## Utilisation

- Écrivez un message dans le champ en bas de l'écran et appuyez sur **Entrée** ou sur le bouton d'envoi.
- Pour utiliser la voix, autorisez l'accès au micro dans le navigateur, activez l'écoute et dites **« Raphia »**, puis votre demande.
- Le bouton de lecture vocale active ou désactive la lecture des réponses, si la synthèse vocale est disponible.
- Le profil de découverte est facultatif. Les informations choisies sont conservées dans le stockage local du navigateur ; elles ne sont ajoutées au contexte de l'assistant qu'après consentement.

## Solution de secours en ligne

Si Raphia ne fonctionne pas sur votre appareil, [ouvrez ChatGPT avec un contexte de dépannage prérempli](https://chatgpt.com/?q=Je%20n%27arrive%20pas%20%C3%A0%20faire%20fonctionner%20Raphia%2C%20un%20assistant%20local%20utilisant%20Ollama%20%28http%3A%2F%2Flocalhost%3A11434%29%20et%20le%20mod%C3%A8le%20qwen3%3A4b%2C%20servi%20localement%20sur%20http%3A%2F%2Flocalhost%3A8000.%20Aide-moi%20%C3%A0%20diagnostiquer%20le%20probl%C3%A8me%20avec%20des%20%C3%A9tapes%20simples.%20Mon%20probl%C3%A8me%20%3A%20), puis décrivez votre problème à la suite du texte prérempli. Le message n'est pas envoyé automatiquement. ChatGPT est un service distinct : contrairement à Raphia configuré avec Ollama, les échanges ne sont pas traités uniquement sur votre ordinateur. Consultez les conditions et les paramètres de confidentialité du service avant d'y partager des informations personnelles.

## Dépannage

### Raphia ne se connecte pas à Ollama

- Vérifiez qu'Ollama fonctionne et que l'adresse dans **Réglages** est `http://localhost:11434`.
- Vérifiez que le nom du modèle correspond à un modèle installé avec `ollama list`.
- Si le modèle est absent, installez-le avec `ollama pull qwen3:4b`, ou sélectionnez dans les réglages un autre modèle présent.
- Utilisez l'adresse du site `http://localhost:8000` et non `file://` en ouvrant directement le fichier HTML.
- Si le navigateur signale un problème d'accès réseau ou CORS, vérifiez la configuration d'Ollama et que son origine autorise `http://localhost:8000`.

### Le micro ne fonctionne pas

La reconnaissance vocale utilise l'API Web Speech du navigateur, qui n'est pas prise en charge partout. Autorisez le micro et essayez un navigateur compatible. Le microphone peut fonctionner par l'intermédiaire d'un service du navigateur : seul le modèle de conversation est exécuté localement par Ollama.

## Données et limites actuelles

La météo, les communications, les notifications, la lecture musicale et le planning sont des données d'exemple définies dans `dashboard-data.js`. Les raccourcis Maison et Musique ne commandent pas encore de services externes. L'interface de vision est un aperçu ; elle ne constitue pas une intégration complète à un service de vision.

L'historique de conversation est utilisé pendant la session de l'assistant. Les notes et le profil facultatif sont stockés dans le navigateur. Pour les effacer, utilisez **Effacer les notes** dans le panneau Notes et **Effacer mes informations** dans **Réglages**, ou effacez les données du site dans le navigateur.
