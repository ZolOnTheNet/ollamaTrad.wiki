Bienvenu au wiki de ollamaTrad  |  Welcome to the ollamaTrad wiki! 

L'objectif est double :
* avoir un programme qui permet de traduire des fichiers json ayant des structures que produit l'export BTFG [[https://github.com/DjLeChuck/foundryvtt-babele-translation-files-generator]] en utilisant ollama (avec le modèle aya) ou des solutions gratuites comme avec Deepl

* utiliser les llm pour générer à 98% le code (Y a des choses qui comprends pas, alors qu'une petite modif dans le code le fait très bien !). Ici, claude code...



# OllamaTrad

OllamaTrad est une application Python de traduction intelligente utilisant plusieurs fournisseurs d'IA (Ollama, OpenAI, Mistral, Anthropic, DeepL). Elle permet de traduire et gérer des fichiers JSON complexes avec un format spécial .got.json qui conserve l'original, les traductions, l'historique et l'état de validation.

# 🌟 Fonctionnalités principales

## Interface graphique moderne
il existe aussi une partie CLI (ligne de commande), mais elle n'est pas mis en avant actuellement

* Formulaire de traduction : Édition multi-lignes avec auto-ajustement de hauteur
* Arbre JSON : Navigation hiérarchique avec code couleur par état de validation
* Recherche dans l'arbre : Recherche en temps réel avec navigation entre occurrences (< et >)
* Chat contextuel : Dialogue direct avec l'IA pour améliorer les traductions
* Traduction par lot : Sélection de champs et traduction en masse
* Boutons DeepL intelligents : Affichage du coût en caractères avant traduction

## Support multi-providers IA

* Ollama : Modèles locaux (gratuit)
* OpenAI : GPT-3.5, GPT-4, etc.
* Mistral AI : Mistral Large, etc.
* Anthropic : Claude 3 (Sonnet, Opus, Haiku)
* DeepL : Traduction professionnelle (gratuit jusqu'à 500K caractères/mois)

## Gestion avancée des traductions

* Validation : Marquer les traductions comme validées (protégées contre la retraduction)
* Historique : Rollback pour annuler les modifications
* Amélioration IA : Baguette magique pour améliorer une traduction existante
* Détection HTML : Préservation automatique des balises HTML
* Traduction partielle : Garder une partie de la traduction IA
