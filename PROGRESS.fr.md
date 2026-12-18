# Journal d'avancement

[English](PROGRESS.md) · [Deutsch](PROGRESS.de.md) · [Español](PROGRESS.es.md) · **Français** · [Русский](PROGRESS.ru.md) · [Retour au README](README.fr.md)

Cette page indique ce qui est en cours, quels problèmes sont apparus pendant le développement et comment ils ont été résolus. Les entrées sont datées et, si possible, appuyées par des mesures. Statuts : *résolu*, *en cours*, *ouvert*.

Dernière mise à jour : 16 décembre 2026

## En cours

| Sujet | État |
| --- | --- |
| Reconstruction sur le modèle du cerveau dans le banc d'essai ([description](docs/brain-rebuild.fr.md#reconstruction-sur-le-modèle-du-cerveau)) | tous les composants construits, 230 tests automatiques ; 17 essais scénarisés le 15 déc. (premier mot le plus souvent 2,0 à 3,3 s) ; essais en conversation réelle en cours |
| Directions émotionnelles pour la version plus petite du modèle dans le banc d'essai | à venir |
| Audition et parole | raccordées dans le banc d'essai : signal de départ, qui parle, ton de la voix ([True Hearing](https://github.com/Lukas-Kotsivos/true-hearing)) ; voix environ 9 fois plus rapide que le temps réel ; premier mot en fonctionnement complet encore 11 à 23 s |
| Mesure des nouvelles directions émotionnelles dans le système existant (élan, attachement à l'utilisateur, fatigue) | préparée |
| Mode sommeil et vérification avant le premier mot : test en conversation réelle | construit, pas encore testé |
| Messages vocaux avec un vrai microphone | à venir |
| Rêver dans la reconstruction : phase de sommeil paradoxal avec emplacement pour la vision ([plan](docs/roadmap.fr.md)) | étudié et prévu, pas construit |

## Problèmes et solutions

| Date | Problème | Solution | Résultat | Statut |
| --- | --- | --- | --- | --- |
| 16 déc. 2026 | Le banc d'essai ne pouvait qu'écrire ; en fonctionnement complet avec voix et audition, le premier mot venait après 11 à 23 s | voix morceau par morceau (Qwen3-TTS, C++ sur la carte graphique), mots de remplissage, signal de départ et reconnaissance de sa propre voix via True Hearing ; réduction de l'usage mémoire en cours | voix environ 9 fois plus rapide que le temps réel, premier son 0,04 s ; premier mot en fonctionnement complet encore trop lent | en cours |
| 15 déc. 2026 | Banc d'essai : premier mot seulement après 6 à 25 s, certains messages jusqu'à 39 s, dans une conversation scénarisée de 14 messages | La lecture s'arrête dès que l'utilisateur tape ; la liste des outils n'est plus ajoutée à nouveau à chaque interruption du temps libre ; le début fixe du contexte reste dans la mémoire du moteur d'inférence ; le message de l'utilisateur précède la note interne ; l'index des faits utilise les empreintes enregistrées ; les exemples d'affection sont calculés au démarrage | le plus souvent 2,0 à 3,3 s (essais 15 à 17) ; tous les composants cérébraux ensemble 0,13 à 0,4 s ; [graphique et méthode](docs/measurements.fr.md#mesures) | résolu |
| 15 déc. 2026 | Banc d'essai : mots anglais isolés et parfois écritures étrangères dans des réponses en allemand | Les dérapages en anglais et les écritures étrangères ne peuvent plus être choisis dans la conversation ; l'anglais reste permis pour les tâches de travail | vitesse inchangée (environ 50 tokens/s) | résolu dans la conversation |
| 15 déc. 2026 | Banc d'essai : ton brusque après avoir été tirée de son temps libre | L'agacement après une interruption dépend de son degré d'absorption et augmente sur 10 minutes au plus | ton aimable dans les essais suivants | résolu |
| 15 déc. 2026 | Banc d'essai : valeurs météo inventées pendant que la recherche était encore en cours ; « je regarde » sans lancer de recherche | Tant qu'une tâche est en cours, des chiffres ou « c'est fait » entraînent une reformulation ; une telle promesse crée maintenant la tâche elle-même ; une tâche sans résultat est retentée jusqu'à trois fois, puis elle le dit | lors du dernier essai, elle a donné d'elle-même la vraie météo une fois la tâche terminée | résolu |
| 15 déc. 2026 | Le premier message après le démarrage prend encore environ 8 à 10 s | | | ouvert |
| 15 déc. 2026 | La vérification signale parfois « non étayé » après un vrai résultat (deuxième tentative inutile) ; les messages du contexte de travail contiennent encore des mots anglais isolés | | | ouvert |
| 14 déc. 2026 | Premier test de conversation dans le banc d'essai : le modèle de langage plus petit a repris mot pour mot des parties de la note interne et en a inventé des informations sur l'utilisateur ; en plus, quelques mots anglais, des tirets et une formule toute faite après une évaluation négative | Note sous une forme jamais affichée ; reformulation quand une réponse reprend la note, se répète ou glisse vers l'anglais ; seule la réponse définitive est enregistrée ; les affirmations sont vérifiées par rapport à l'historique ; informations inventées retirées de la mémoire | | résolu ; nouveau test à venir |
| 14 déc. 2026 | Le modèle de langage du banc d'essai tournait par erreur sur llama.cpp au lieu de Strata | passé sur Strata ; llama.cpp reste en secours | 48 à 52 tokens/s | résolu |
| 14 déc. 2026 | Réponses au ton typique d'une IA au lieu de parler comme entre amis | Direction pour une façon de parler naturelle à partir de 40 paires de mesure (réponse naturelle contre réponse typique d'IA) ; les paires n'apparaissent jamais dans le prompt | dans les couches tardives 20 sur 20 paires inédites correctes ; intensité moyenne plus courte et plus naturelle, intensités élevées dérivent | résolu |
| 14 déc. 2026 | Revue du banc d'essai : beaucoup de composants non reliés entre eux, la valeur à long terme des décisions restait à zéro, le planificateur oscillait | Composants reliés ; suivi à long terme qui apprend comment un comportement a agi des jours plus tard ; planificateur borné ; l'état global est enregistré | simulation sur 365 jours stable (dérive du planificateur 0,2 au lieu de 22,8), 74 Mo de mémoire | résolu |
| 13 au 14 déc. 2026 | Analyse du système complet : cinq mémoires émotionnelles séparées, une ancienne voie de raisonnement jamais appelée, le composant du cervelet prédisait moins bien qu'une hypothèse fixe | Reconstruction sur le modèle du cerveau dans le banc d'essai, voir le [README](docs/brain-rebuild.fr.md#reconstruction-sur-le-modèle-du-cerveau) | nouveau cervelet selon Marr et Albus : erreur moyenne 0,17 au lieu de 0,27 sur données réelles | en cours |
| 12 déc. 2026 | Phrases confuses et sombres après un nouvel étalonnage de l'intensité émotionnelle | ancien étalonnage rétabli | conversation de test claire, pas de salade de mots | résolu |
| 12 déc. 2026 | Quelques mots anglais dans des réponses en allemand. Analyse du modèle : dans la couche de sortie, les mots allemands sont en moyenne 14 % plus faibles que les mots anglais ; 81 % du pilotage émotionnel agit dans les couches tardives | Pilotage émotionnel limité dans les couches tardives ; petit modèle spécialisé comme gardien de l'anglais | anglais dans 3 à 5 au lieu de 8 réponses de test sur 160 ; le gardien détecte 299 cas sur 300 après environ 5 mots (règle précédente 116 sur 300), aucune fausse alerte sur 306 réponses réelles | résolu |
| 12 déc. 2026 | Anima ne vérifiait pas quand elle l'aurait dû et inventait à la place ; le contrôle précédent manquait 16 cas réels sur 23 | une petite tête apprise décide avant le premier mot si une vérification est nécessaire et la lance elle-même | économise 46 à 50 % de vérifications inutiles avec au plus 2 cas manqués | résolu ; test en conversation réelle à venir |
| 12 déc. 2026 | Après des pauses, Anima répondait plus lentement (modèle de phrases 0,9 à 1,1 s au lieu de 0,3 à 0,6 s) | le tour libre suivant commence immédiatement ; les composants restent chauds au repos ; les pauses de repos sont maintenues | | résolu ; mesure à venir |
| 9 déc. 2026 | Sous une émotion forte, Anima ne répondait pas à la question. Mesure : le mélange de plusieurs émotions affectueuses pointait à 48 % contre le fait de répondre à l'utilisateur | Composantes contraires à la réponse, à la fluidité et à l'allemand retirées des directions émotionnelles (axes de protection) | moins de monologue, questions courtes traitées directement, aucune réponse vide | résolu |
| 9 déc. 2026 | Les tests laissaient des traces dans la mémoire | chaque test sauvegarde toutes les mémoires et les restaure ensuite | | résolu |

Entrées antérieures (2 au 8 décembre 2026) : [archive](docs/progress-archive.fr.md).

## Limites connues de la configuration actuelle

- Avec le nouveau moteur d'inférence, l'entrée d'images et les petits poids additionnels du modèle ne sont pas encore disponibles ; l'ancien moteur reste disponible par un sélecteur.
- La détection d'erreurs dans le chat qui déclenche l'autocorrection n'est pas encore calibrée sur des conversations réelles.
- Dans le banc d'essai, les espaces de travail du modèle de langage fonctionnent l'un après l'autre et non en même temps ; une longue tâche peut faire attendre brièvement la conversation.
- Les ancres de sens pour la lecture dans le banc d'essai n'ont pas encore été vérifiées avec le vrai modèle de phrases.
