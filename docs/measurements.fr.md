# Mesures et choix du modèle

[English](measurements.md) · [Deutsch](measurements.de.md) · [Español](measurements.es.md) · **Français** · [Русский](measurements.ru.md) · [Retour au README](../README.fr.md)

## Mesures

**Banc d'essai : délai jusqu'au premier mot (15 décembre 2026)**

<p align="center"><img src="../bilder/first-word-test-runs.fr.png" alt="Délai jusqu'au premier mot dans 17 essais" width="100%"></p>

*Méthode.* 17 essais de la même conversation scénarisée de 14 messages dans le style d'écriture de l'utilisateur, avec un pouce vers le bas après le message 6 et une demande qui lance une recherche sur internet. Chaque essai a travaillé sur une copie de la mémoire. On mesure le délai entre l'envoi d'un message et le premier mot visible dans la fenêtre de discussion. Sont montrés les messages 2 à 14 (n = 11 par essai, plus le message juste après le pouce vers le bas) ; le premier message après le démarrage (environ 8 à 10 s) n'est pas inclus. Des changements ont été faits entre les essais ; ceux-ci forment donc une suite d'étapes de développement, pas des répétitions. Modèle de langage : la version plus petite de Qwen 4 du banc d'essai sur Strata, système de test comme ci-dessous.

*Où passe le temps* (essai 15, messages 2 à 14) :

| Étape | Durée |
| --- | --- |
| interrompre le temps libre quand l'utilisateur tape | moins de 0,1 à 1 s |
| tous les composants cérébraux ensemble (lecture, émotions, mémoire, filtre, planificateur) | 0,13 à 0,4 s, dont le modèle de phrases 0,12 à 0,38 s et la logique cérébrale 12 à 15 ms |
| le modèle de langage lit la nouvelle partie de la conversation (environ 900 à 1 300 tokens) | 1,9 à 2,3 s |
| le modèle de langage écrit la réponse | 1 à 3 s (48 à 52 tokens/s) |
| vérifications (anglais, note, affirmations anticipées) | 1 à 4 ms |
| deuxième tentative, seulement si une vérification se déclenche (3 à 5 messages sur 14) | 3 à 5 s de plus |

Les principales causes des attentes antérieures étaient, dans l'ordre : la liste des outils était ajoutée à nouveau au contexte du temps libre à chaque interruption ; le moteur d'inférence avait trop peu de place pour garder les états antérieurs de la conversation ; le début fixe du contexte était relu à chaque réponse ; l'index des faits recalculait les entrées enregistrées ; les exemples d'affection n'étaient calculés qu'à la première utilisation. Les cinq sont corrigées. Restent ouverts le premier message après le démarrage et le temps de lecture restant, qui pourrait encore être réduit en conservant un état après chaque réponse.

**Banc d'essai : parole (16 décembre 2026, premières mesures)**

*Méthode.* Voix : Qwen3-TTS dans une implémentation C++ (Vulkan) sur la carte graphique du système de test. Facteur temps réel = temps de calcul divisé par la durée du son produit ; premier son = délai entre le texte d'un morceau et ses premiers échantillons audio. Fonctionnement complet : deux conversations parlées scénarisées d'environ 3 minutes chacune (voix synthétiques), avec modèle de langage, audition et voix en même temps. Premières mesures, pas encore répétées.

| Mesure | Résultat |
| --- | --- |
| voix, petit modèle (0,6B), facteur temps réel | 0,11 (environ 9 fois plus rapide que le temps réel) |
| voix, modèle plus grand (1,7B), facteur temps réel | 0,15 |
| premier son d'un morceau | 0,04 s |
| voix sur le processeur à la place (4 cœurs), facteur temps réel | 0,77 |
| premier mot en fonctionnement complet (2 essais) | 11 à 23 s, pas encore acceptable |

Cause du premier mot lent, d'après les mesures : avec voix, modèle de langage et audition ensemble, la mémoire graphique et la mémoire vive étaient pleines et le système utilisait le fichier d'échange ; le modèle de langage lisait alors le début de la conversation à environ 120 au lieu de 400 tokens/s. Travail en cours.

**Système de test**

| Élément | Caractéristiques |
| --- | --- |
| Processeur | AMD Ryzen 5 7600 (6 cœurs) |
| Mémoire | 32 Go DDR5 |
| Carte graphique | AMD Radeon RX 6700 XT, 12 Go |
| Stockage | SSD NVMe, PCIe |
| Système d'exploitation | Linux |
| Moteur d'inférence | llama.cpp (Vulkan) pour les résultats ci-dessous ; depuis le 8 décembre 2026 [Strata](https://github.com/Niko1221/Strata) (HIP), voir le [journal d'avancement](../PROGRESS.fr.md) |
| Modèle de langage | Qwen 4 35B-A3B, quantifié sur 4 bits |

**Résultats**

| Mesure | Qwen 4 35B-A3B | Modèle précédent |
| --- | --- | --- |
| Vitesse de génération, programme de test (modèle seul) | 36 à 44 tokens/s | |
| Vitesse de génération, programme de test avec Strata et prédiction de plusieurs tokens | 69 à 70 tokens/s | |
| Vitesse de génération, système Anima complet en conversation | médiane 28,9 tokens/s (28 réponses, 13,8 à 31,1) | médiane 8,3 tokens/s (16 réponses, 6,6 à 10,9) |
| Premier token, modèle chargé (programme de test) | 0,1 s | |
| Premier token, système Anima complet en conversation | médiane 1,1 s (34 réponses, 0,2 à 2,4 s) | médiane 0,7 s (29 réponses) |
| Première réponse après le démarrage | 1,5 à 1,7 s | |
| Temps de chargement du modèle | 3 s | |
| Retour du temps libre à la conversation | en attente | 1,8 s, avant optimisation 21 s |

**Méthode.** La vitesse de génération correspond au nombre de tokens écrits par seconde pendant une réponse, mesurée en mode conversation normal sans raisonnement étendu. « Modèle chargé » signifie que le modèle se trouve déjà en mémoire (démarrage à chaud) ; « première réponse après le démarrage » désigne la première réponse après le chargement (démarrage à froid). Les chiffres du programme de test proviennent d'un programme autonome qui ne charge que le modèle de langage ; chaque configuration a été mesurée sur plusieurs passages et le tableau indique la plage observée. Les chiffres du système complet proviennent du journal qu'Anima écrit pour chaque réponse en conversation réelle (Qwen 4 : conversations du 6 décembre 2026 ; modèle précédent : test final du 3 décembre 2026). Pour la vitesse, seules les réponses d'au moins 20 tokens comptent ; pour le premier token, seules les réponses sans appel d'outil. Dans le système complet, le pilotage émotionnel, la mémoire et d'autres composants tournent en parallèle ; l'écart avec le programme de test est encore à l'étude.

**Directions émotionnelles (Qwen 4)**

Chaque direction émotionnelle est mesurée à partir de paires d'exemples : le même message de l'utilisateur, une fois répondu avec cette émotion, une fois de façon neutre ou opposée. Les messages sont rédigés dans le style d'écriture réel de l'utilisateur, et aucun des exemples de comportement ne nomme l'émotion. Pour la validation, la direction est calculée sur une moitié des paires et testée sur l'autre.

| Source des exemples | Directions | Paires par direction | Concordance des moitiés | Réussite sur exemples non vus |
| --- | --- | --- | --- | --- |
| phrases avec des mots émotionnels | 3 | 50 | 0,93 à 0,94 | 100 % |
| comportement en conversation, face à une réponse neutre | 6 | 12 | 0,19 à 0,90 | 83 à 100 % |
| comportement en conversation, face à toutes les autres émotions ou à l'opposé | 10 | 16 | 0,46 à 0,84 | 89 à 100 % |

La concordance des moitiés est la similarité cosinus des deux directions partielles (1 signifie la même direction). Une réussite signifie que, pour une paire non utilisée dans le calcul, la direction distingue correctement la réponse émotionnelle de la réponse de comparaison. Pour chaque émotion, on cherche en outre sur 17 niveaux le pilotage le plus fort pour lequel les réponses restent claires et cohérentes ; ce niveau vaut 100 %. Le détecteur indiquant si l'utilisateur répond à Anima a reconnu 12 phrases de test sur 12 et 14 sur 14 sans fausse alerte.

**Historique du développement**

```mermaid
xychart-beta
    title "Vitesse de génération en conversation réelle (tokens par seconde, médiane)"
    x-axis ["03.12. modèle précédent", "04.12. Qwen 4, première intégration", "06.12. Qwen 4, système complet"]
    y-axis "tokens/s" 0 --> 35
    bar [8.3, 25.1, 28.9]
```

| Date | Étape | Mesuré |
| --- | --- | --- |
| 30.11.2026 | prototype : noyau, valeurs émotionnelles, mémoire, page de discussion, jeu de test de 25 questions | environ 17 réponses bonnes sur 25 |
| 01.12.2026 | origine de chaque souvenir, humeur sur plusieurs jours, réflexion propre pendant les pauses | réalisé |
| 02.12.2026 | modèle plus grand à mélange d'experts, parties du modèle depuis le SSD et la mémoire vive | 6,5 à 8,2 tokens/s |
| 03.12.2026 | refonte de la vitesse : lecture pendant la saisie, 16 Go du modèle fixés en mémoire vive | premier token 0,6 à 0,7 s ; 8,6 tokens/s ; 16 Go couvrent 98 % des appels d'experts |
| 03.12.2026 | émotions comme vecteurs de pilotage directement dans la pensée, échelle d'intensité | détection de l'attention 12 sur 12 |
| 04.12.2026 | Qwen 4 35B-A3B, vecteurs de pilotage pour Qwen 4 ajoutés à llama.cpp, espaces de travail séparés pour la conversation et le temps libre | 36 à 44 tokens/s ; retour du temps libre en 1,8 s au lieu de 21 s ; 19 directions émotionnelles mesurées |
| 04.12.2026 | première intégration de Qwen 4 dans le système complet, dix situations du quotidien (par exemple enthousiasme ignoré, éloge, long silence) | médiane 25,1 tokens/s en conversation ; blocages jusqu'à 51 s avant le premier token détectés et corrigés |
| 05.12.2026 | contribution à llama.cpp intégrée | |
| 06.12.2026 | espace de travail dédié à l'autocorrection, messages vocaux et lecture à voix haute, mémoire avec preuves, élan et attachement à l'utilisateur | médiane 28,9 tokens/s et premier token médiane 1,1 s en conversation ; outil de mémoire utilisé dans 4 réponses sur 51 avant la refonte de la mémoire ; messages vocaux 8 sur 8, mémoire 29 sur 29 tests automatiques |
| 07.12.2026 | mode sommeil : file de vécus non traités, cycles de sommeil, rêves avec origine | calibré sur données réelles |
| 08.12.2026 | moteur d'inférence Strata ; premiers composants inspirés du cerveau dans le système existant | 69 à 70 tokens/s (programme de test) ; premier token 0,2 à 0,9 s |
| 09.12.2026 | axes de protection : une émotion forte ne fait plus ignorer une question | moins de monologue, aucune réponse vide au test d'ensemble |
| 12.12.2026 | analyse du modèle ; petits modèles spécialisés : gardien de l'anglais et tête apprise pour vérifier | gardien de l'anglais 299 sur 300 après environ 5 mots, aucune fausse alerte sur 306 réponses réelles |
| 13 au 14.12.2026 | analyse du système complet ; concept à deux hémisphères ; reconstruction sur le modèle du cerveau dans le banc d'essai | expérience à deux hémisphères 93 % au lieu de 58 % ; plus de 190 tests automatiques (230 le 15 déc.) |
| 15.12.2026 | 17 essais scénarisés dans le banc d'essai ; temps de réponse, langue et honnêteté face aux tâches | premier mot le plus souvent 2,0 à 3,3 s au lieu de 6 à 25 s ; 230 tests automatiques |
| 16.12.2026 | le banc d'essai parle : voix morceau par morceau, raccordée au projet frère True Hearing | voix environ 9 fois plus rapide que le temps réel, premier son 0,04 s ; premier mot en fonctionnement complet encore 11 à 23 s |

## Choix du modèle

Anima n'est lié à aucun modèle particulier. Lorsqu'un meilleur modèle sous licence ouverte, capable de fonctionner sur un PC domestique, devient disponible, le composant de langage est remplacé ; la mémoire et le caractère sont conservés. Le modèle actuel est Qwen 4 35B-A3B (licence Apache 2.0).
