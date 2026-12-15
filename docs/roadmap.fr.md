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

**Prévu : rêver dans la reconstruction**

Étudié le 15 déc. 2026, pas encore construit. Le banc d'essai ne dispose pour l'instant que de la réactivation pendant le sommeil profond ; le système actuel a une étape de rêve simple qui réévalue les expériences à forte charge émotionnelle et les enregistre avec l'origine « rêve », jamais comme fait. Le plan suit les deux formes de traitement nocturne du cerveau : le sommeil profond rejoue et consolide, le sommeil paradoxal recombine, s'exerce et atténue les émotions.

| Composant | Modèle dans le cerveau | Plan |
| --- | --- | --- |
| Commutateur des phases de sommeil | pont (pons) du tronc cérébral | cycles de 90 minutes, part de sommeil paradoxal croissante vers le matin ; signal d'alarme coupé, contrôle logique atténué, toutes les actions bloquées (pas d'outils, pas de messages) |
| Générateur de rêves | hippocampe et cortex pendant le sommeil paradoxal | des fragments d'expériences récentes et anciennes sont recombinés en une scène qui traverse tous les composants ; l'intensité émotionnelle baisse, le contenu reste ; les situations rares et difficiles sont répétées ; seuls les petits composants apprennent, toujours en mélange avec des souvenirs réels ; les rêves ne sont jamais enregistrés comme faits, la plupart sont oubliés |
| Emplacement pour les images | cortex visuel, stimulé depuis le tronc cérébral pendant le sommeil paradoxal | un emplacement pour des codes d'image, rempli le jour par la caméra et la nuit par le rêve, par la même voie ; les souvenirs gardent des codes courts au lieu d'images de caméra |
| Protection contre les cauchemars | ajout propre | si une émotion ne diminue pas en trois nuits, le rêve répète une meilleure issue |

Évaluation : d'abord en mode fantôme (calcule sans effet), puis comparaison sur les situations rares et sur la résonance émotionnelle du matin.

Petit essai préliminaire, pas une mesure sur Anima : réseau jouet sur des chiffres manuscrits de 8×8 pixels, 20 exécutions, même nombre d'étapes d'apprentissage par nuit. Des images de rêve recombinées et partiellement masquées au lieu de la simple réactivation ont fait passer la reconnaissance d'une classe rare de 53 % à 62–65 % et celle d'images à moitié masquées de 46 % à 58 % ; la précision globale a peu changé (de 83 % à 84 %). Des rêves sans souvenirs réels mélangés ont réduit la précision globale.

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
