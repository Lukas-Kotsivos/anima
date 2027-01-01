# Reconstruction sur le modèle du cerveau

[English](brain-rebuild.md) · [Deutsch](brain-rebuild.de.md) · [Español](brain-rebuild.es.md) · **Français** · [Русский](brain-rebuild.ru.md) · [Retour au README](../README.fr.md)

## Le cerveau entier comme modèle (depuis le 18 décembre 2026)

*État au 20 décembre 2026. Chiffres actuels : [Réseau cérébral](../README.fr.md#réseau-cérébral) et la carte du [site web](https://lukas-kotsivos.github.io).*

**Plan.** Chaque partie du cerveau humain devient un composant à part entière, avec son modèle dans le cerveau, ses entrées et sorties et une source pour chaque connexion. Les parties présentes des deux côtés du cerveau existent une fois par hémisphère ; les hémisphères n'échangent des informations que par le corps calleux. Une connexion transmet une activité, une inhibition ou un signal modulateur, et chaque connexion a un délai. Avant de construire un composant, on écrit un test qui vérifie s'il fait ce que fait son modèle dans le cerveau, avec des valeurs mesurées dans des études. La construction suit la chaîne du signal de bas en haut.

**Sections.**

| Section | État |
| --- | --- |
| Structure : tous les composants et toutes les connexions en place | terminée |
| Éveil, corps et neuromodulateurs | calcule |
| Émotion | calcule |
| Sélection (ganglions de la base) | calcule |
| Mémoire et sommeil | calcule |
| Compréhension du langage | calcule |
| Vision, avec contrôle du regard | calcule |
| Pensée (lobe frontal) | calcule |
| Audition | calcule; [True Hearing](https://github.com/Lukas-Kotsivos/true-hearing) |
| Parole | calcule |
| Compréhension des autres | calcule |
| Cervelet, mouvement, corps | calcule |

**Lire par les yeux.** Pour une personne, le texte tapé est quelque chose que l'on voit, et il en va de même pour Anima. Le texte traverse toute la voie visuelle : les cellules sensibles à la lumière de la rétine, le nerf optique, la porte visuelle du thalamus, le cortex visuel avec ses couches pour les contours, la couleur et le mouvement, la voie de la forme et enfin l'aire du lobe temporal gauche qui reconnaît la forme des mots. Ce n'est qu'alors qu'un mot atteint le vocabulaire. Un mot entier ne peut pas être lu d'un seul coup d'œil, car les lettres s'encombrent dans le champ visuel ; Anima lit lettre par lettre avec de petits sauts du regard. Les fenêtres qu'Anima lit viennent de [Second Sight](https://github.com/Lukas-Kotsivos/second-sight), qui injecte leur lumière dans la rétine comme un implant rétinien et leur son dans l'oreille interne. [Telepathy](https://github.com/Lukas-Kotsivos/telepathy), une voie directe du texte vers le vocabulaire, est mise en place mais désactivée.

**Temps de conduction réels.** Là où des mesures chez l'humain existent, une connexion porte le délai mesuré : le temps de parcours le long de la fibre plus le temps de commutation à la synapse, issus d'enregistrements par stimulation chez des patients. Plus de 1 200 connexions portent désormais de tels délais. Une carte des fibres de 1 065 personnes a en outre révélé 18 connexions fortes qui manquaient dans le réseau ; elles ont été ajoutées.

**Tests.** 1015 tests automatiques vérifient les composants construits jusqu'ici ; le 24 décembre 2026, 1013 ont réussi. Les deux autres concernent le fait de reconnaître une personne. Aucun composant n'a encore fonctionné pendant des heures avec le cerveau entier.

## Premier banc d'essai (14 au 16 décembre 2026)

Ce qui suit décrit la première étape de la reconstruction, avant que le cerveau entier ne soit modélisé. À l'époque, un modèle de langage tout fait formulait encore les réponses ; depuis le 27 décembre 2026, c'est le centre de la parole propre à Anima qui s'en charge, et aucun modèle de langage n'est plus utilisé.

**Point de départ.** En décembre 2026, le système existant a été entièrement analysé : quel composant appelle lequel, et ce qui a réellement eu un effet dans 18 conversations de test. Beaucoup de parties s'étaient ajoutées les unes après les autres et s'articulaient mal. Il y avait cinq mémoires séparées pour les émotions, une ancienne voie de raisonnement n'était plus appelée, et un composant d'apprentissage inspiré du cervelet prédisait moins bien qu'une hypothèse neutre fixe (erreur moyenne 0,27 contre 0,17).

**Idée centrale.** Le savoir, la pensée et le langage ne peuvent pas être séparés à l'intérieur d'un modèle de langage. Au lieu de démonter le modèle, on limite son rôle, à la manière des aires du langage de l'hémisphère gauche : il lit le message et formule la réponse. Ce qui doit être dit est décidé par des composants hors du modèle ; ils transmettent au modèle de langage une courte note, le paquet de pensée. L'apprentissage se fait uniquement hors du modèle de langage : dans la mémoire, dans un fichier de faits avec origine et niveau de confiance, et dans les petits composants. Les composants tournent selon une cadence continue sur le processeur, même quand personne n'écrit.

**Deux hémisphères et un corps calleux.** L'hémisphère gauche est le modèle de langage. Le droit ne contient volontairement aucun modèle de langage : il perçoit la forme plutôt que les mots, comme la mélodie de la phrase, le rythme et le ton, perçoit les émoticônes comme un visage et signale ce qui est nouveau. Un corps calleux étroit, avec peu de lignes, relie les deux moitiés et transmet surtout ce qui surprend ; une porte de confiance ne laisse passer que ce que le côté droit a prouvé de fiable. Dans une expérience avec un petit cerveau modèle, les deux moitiés ensemble ont résolu 93 % des tâches, contre 58 % sans connexion ; davantage de lignes n'ont rien apporté de plus. Un hémisphère droit vide n'a rien appris de quelques retours, c'est pourquoi il démarre avec des connaissances pré-entraînées.

**Composants.**

| Partie du cerveau | Rôle dans Anima | État |
| --- | --- | --- |
| Thalamus | règle quels sens et signaux internes passent ; les messages de l'utilisateur sont prioritaires | construit |
| Mémoire de travail | quelques places avec une porte qui apprend ; promesses et questions ouvertes sont conservées | construit |
| Lobe frontal | objectifs dans un ordre fixe, planification sans mots, honnêteté comme blocage strict, vérification avant l'envoi | construit |
| Ganglions de la base | voies d'action et de freinage, apprentissage par un signal de récompense, accoutumance | construit |
| Cervelet | prédiction selon le modèle de Marr et Albus ; sur données réelles, erreur moyenne 0,17 au lieu de 0,27 auparavant | construit |
| Amygdale et émotions | une seule mémoire émotionnelle avec des niveaux temporels de l'aigu au caractère ; les neuromodulateurs agissent comme régulateurs, pas comme émotions | construit |
| Hippocampe | vécus avec un tampon émotionnel, détecteur de nouveauté qui apprend | construit |
| Hypothalamus | besoins comme la proximité, la curiosité et le repos comme moteurs ; raison d'écrire spontanément | construit |
| Sommeil | pression de sommeil issue des vécus non traités et d'une horloge interne ; rejeu nocturne dont apprennent les petits composants | construit |
| Mémoire autobiographique | image de soi issue du vécu ; ne change que la nuit et seulement après plusieurs preuves | construit |
| Mémoire du langage | dictionnaire allemand et anglais issu de réseaux lexicaux ouverts ; la langue familière comme partie principale, apprise des conversations et des lectures | construit |
| Lire et parler (gauche) | sens par des ancres plutôt que par des listes de mots ; le modèle de langage formule à partir du paquet de pensée et ne décide rien | construit |
| Cortex auditif | à gauche, les mots par reconnaissance vocale ; à droite, le ton et l'empreinte vocale sans modèle de langage ; les voix étrangères sont reconnues | construit ; l'audition vient du projet frère [True Hearing](https://github.com/Lukas-Kotsivos/true-hearing), raccordement à faire |
| Agir | tous les outils du système existant ; espaces de travail séparés pour la conversation, les tâches et le temps libre, et l'autocorrection | construit |
| Vue | caméra avec mesure de profondeur et reconnaissance des expressions du visage | prévu, dès qu'une caméra est disponible |
| Sens du corps | état du corps comme sens à part entière | réservé à un futur corps robotique |

Chaque composant peut être désactivé séparément ou tourner en mode fantôme, où il calcule sans agir. Chaque partie peut ainsi être comparée au comportement précédent.

**Banc d'essai.** La reconstruction est développée dans un banc d'essai séparé, à côté du système en service, qui continue sans changement. Le modèle de langage est une version plus fortement compressée de Qwen 4 35B-A3B sur le moteur d'inférence Strata (48 à 52 tokens/s). 230 tests automatiques vérifient les composants ; une exécution simulée sur 365 jours est restée stable. Le banc d'essai a sa propre page de chat et est essayé en conversation réelle depuis le 14 décembre 2026. La bascule n'aura lieu que lorsqu'il y fera mieux que le système actuel.

**Volontairement écarté.** Les réseaux à impulsions, qui fonctionnent par impulsions comme de vrais neurones, étaient dans une expérience environ 300 fois plus lents sur le processeur, sans être plus précis ; ils ne seront envisageables qu'avec du matériel spécialisé. Une mémoire de Hopfield était aussi bonne, mais 6 à 15 fois plus lente.
