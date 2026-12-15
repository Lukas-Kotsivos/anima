# Feuille de route

[English](roadmap.md) · [Deutsch](roadmap.de.md) · [Español](roadmap.es.md) · **Français** · [Русский](roadmap.ru.md) · [Retour au README](../README.fr.md)

1. Système central : caractère, mémoire, état émotionnel, temps libre, latence ; reconstruction sur le modèle du cerveau dans le banc d'essai, puis bascule. *En cours.*
2. Voix et perception : messages vocaux et lecture à voix haute, ouïe avec ton de la voix, plus tard conversation libre comme un appel ; images, vue avec caméra, musique. *En cours.*
3. Version pour d'autres PC et cartes graphiques. *Prévu.*
4. Apprentissage durable à partir de l'expérience sans perte d'un caractère stable. *Objectif de recherche.*
5. Intégration dans une plateforme robotique. *Objectif à long terme.*

**Prochaines étapes**

- essayer la reconstruction en conversation réelle et la comparer au système actuel
- mesurer les directions émotionnelles pour la version plus petite du modèle
- choisir une meilleure reconnaissance vocale pour l'ouïe
- tester en conversation réelle le mode sommeil et la vérification avant le premier mot ; mesurer les directions émotionnelles élan, attachement à l'utilisateur et fatigue
- test des messages vocaux avec un vrai microphone, puis conversation libre comme un appel téléphonique
- capteurs de température et de puissance, passage automatique à un modèle plus petit en cas de surcharge
- version pour d'autres PC et cartes graphiques (voir ci-dessous)

**Prévu : conversation libre comme un appel téléphonique**

Écouter et répondre sans appuyer sur un bouton, avec détection des pauses et des tours de parole, de brefs sons d'écoute et des interruptions. Le code existe déjà mais reste désactivé pour l'instant ; les messages vocaux sont d'abord éprouvés au quotidien.

**Prévu : version pour d'autres PC**

| Point | Plan |
| --- | --- |
| Configuration minimale | 32 Go de RAM, 12 Go de mémoire graphique ; cartes de 8 Go seulement avec avertissement |
| Détection | automatique au premier démarrage, cinq niveaux d'équipement : base, plus de mémoire graphique (16 Go), tout sur la carte graphique (24 Go), précision maximale, Mac à partir de 48 Go |
| Cartes graphiques | Nvidia, AMD, Apple ; Intel à titre expérimental |
| Systèmes d'exploitation | Linux, Windows, macOS |
| Émotions | la prise en charge des vecteurs de pilotage fait partie de llama.cpp officiel ; aucune compilation spécifique nécessaire |
| Capacités | une page « Ce qu'Anima a le droit de faire » avec un interrupteur pour chaque capacité, y compris le navigateur isolé |
| Utilisation | chaque réglage avec une courte explication, une page d'aide et une visite guidée |
