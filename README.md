# Raphia

Interface personnelle responsive en HTML, CSS et JavaScript natifs. L'accueil présente le tableau de bord Paris ; l'orbe, l'onde et les libellés reflètent les états de l'assistant. Les commandes et l'historique continuent d'utiliser le traitement local et Ollama déjà présents dans `assistant.html` (requête non-streamée `POST /api/chat`).

## Lancer

1. Installer [Ollama](https://ollama.com/download) et télécharger un modèle, par exemple `ollama pull qwen3:4b`.
2. Démarrer Ollama (`ollama serve` si nécessaire).
3. Dans le dépôt, lancer `python3 -m http.server 8000`.
4. Ouvrir `http://localhost:8000/` (ou directement `/assistant.html`), puis choisir **Réglages → Tester la connexion**.

Les informations de météo, communications, notifications, lecture et planning sont des exemples dans `dashboard-data.js`, prêtes à être remplacées par des API. L'aperçu d'écran et les raccourcis Maison/Musique ne sont pas reliés à des services externes. La reconnaissance du micro utilise l'API vocale du navigateur et nécessite une activation explicite ; le traitement audio dépend du navigateur. Le profil facultatif reste stocké dans le navigateur et n'est ajouté au contexte qu'avec consentement. La requête de langage reste locale à Ollama.