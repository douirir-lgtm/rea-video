# Super cerveau : passerelle personnelle vers des IA gratuites

Un connecteur Claude avec un seul outil, `consulter_ia`, qui pose une question à Gemini. GLM et Nemotron s'ajoutent si le secret facultatif `OPENROUTER_API_KEY` est posé.
La liste des modèles est fermée dans `src/index.js` : aucun modèle payant d'OpenRouter ne peut être appelé.
Gemini reste gratuit tant que la facturation n'est pas activée sur le projet Google de la clé.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/douirir-lgtm/rea-video/tree/main/passerelle-ia)

1. Toucher le bouton et remplir les deux secrets demandés (jamais dans ce dépôt).
2. Dans Claude : Connecteurs, Ajouter un connecteur personnalisé, adresse `https://<adresse du Worker>/mcp`, connexion « API key », envoi « Authorization: Bearer », avec le même code d'accès.

Sans code d'accès d'au moins 20 caractères, la passerelle refuse tout. Elle n'enregistre ni questions ni réponses, mais Google et OpenRouter les reçoivent : pas de donnée personnelle.

## Sans GitHub

Envoyer dans Cloudflare Pages (Create application, Drag and drop your files) un zip contenant `src/index.js` renommé `_worker.js`, ajouter les deux secrets, puis renvoyer le même zip pour les activer. L'adresse finit alors par `.pages.dev/mcp`.
