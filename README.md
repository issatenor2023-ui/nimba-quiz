# Nimba Quiz

Générateur de QCM **hors ligne** à partir d'un fichier PDF. Une seule page HTML, aucune dépendance externe, aucun serveur : tout est traité dans le navigateur.

**Application en ligne :** https://issatenor2023-ui.github.io/nimba-quiz/

## Fonctionnalités

- Chargement d'un PDF par glisser-déposer ou sélection de fichier
- Génération de 10 à 40 questions à **4 réponses**, dont **une seule correcte**
- Trois types de questions : texte à trous, donnée chiffrée, vérification d'affirmation
- Aperçu du QCM avec **réorganisation des questions** (glisser-déposer ou flèches ↑ ↓), suppression, mélange
- Quiz interactif : correction immédiate, phrase source et numéro de page, score, temps, révision des erreurs
- **Export du QCM en fichier HTML autonome** (à partager avec des élèves, ouvrable dans n'importe quel navigateur)
- Export du QCM et du corrigé en texte
- Reprise automatique du dernier QCM en cours

## Utilisation

1. Télécharger `index.html`
2. L'ouvrir dans un navigateur (Chrome, Safari, Firefox, Edge)
3. Déposer un PDF, choisir le nombre de questions, générer
4. Réorganiser les questions si besoin, puis lancer le quiz

Aucune connexion internet n'est requise, y compris pour la lecture du PDF : le moteur d'extraction (PDF.js, Apache 2.0) est intégré au fichier.

## Limites

- Les PDF **scannés** (images sans couche de texte) ne contiennent pas de texte exploitable : un message le signale.
- La génération est déterministe et fondée sur l'analyse du texte (pas de modèle de langage en ligne). Elle est optimisée pour des documents rédigés : cours, fiches, rapports, articles.
- Les PDF protégés par un mot de passe ne peuvent pas être ouverts.

## Structure

- `index.html` — application complète (interface, moteur PDF.js, moteur de génération de QCM)

## Licence

Usage libre. PDF.js est distribué sous licence Apache 2.0 (Mozilla Foundation).
