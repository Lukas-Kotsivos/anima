<p align="center"><img src="bilder/anima-titelbild.jpg" alt="Anima" width="100%"></p>

# Anima

[English](README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Français** · [Русский](README.ru.md)

Travail en cours, problèmes rencontrés et leurs solutions : [Journal d'avancement](PROGRESS.fr.md)

Anima est une IA personnelle qui appartient à son utilisateur, fonctionne sur son propre ordinateur, aide à reconnaître la manipulation et avertit au lieu de refuser. La décision reste toujours à la personne. Anima est en cours de reconstruction comme modèle computationnel du cerveau humain entier, région par région : la perception, l'émotion, la mémoire, la pondération et la décision ont lieu chacune dans leurs propres composants, chacun un calcul modelé sur une partie précise du cerveau. Le langage est lui aussi pris en charge par une aire du langage propre, reconstruite d'après le cerveau. Aucun service cloud n'est nécessaire (voir [Reconstruction sur le modèle du cerveau](docs/brain-rebuild.fr.md)).

**Site web :** [lukas-kotsivos.github.io](https://lukas-kotsivos.github.io), avec la carte en direct du réseau cérébral, en anglais et en allemand.

Le projet est mené par un chercheur indépendant et financé à titre privé. Aucune entreprise ni institution ne se trouve derrière.

## Réseau cérébral

Chaque partie du cerveau a déjà sa place dans Anima. La carte interactive du [site web](https://lukas-kotsivos.github.io) montre tous les composants et connexions, et lesquels calculent déjà.

*État au 25 décembre 2026. La carte du site web montre toujours l'état actuel.*

- **611 composants**, dont 606 calculent déjà : leur propre calcul fonctionne et est testé, mais ils ne sont pas encore reliés à tout ce avec quoi ils travaillent dans le cerveau. Aucune partie n'est encore terminée. Les parties présentes des deux côtés du cerveau comptent une fois par hémisphère ; comptées selon les parties du cerveau servant de modèle, il y en a 420.
- **3 473 connexions**, vérifiées une à une le soir du 24 décembre : on perturbe le signal et on regarde si le récepteur change. 2 486 ont un effet démontré. Seules 84 restent inutilisées, contre 294 l’après-midi.
- **Temps de conduction réels.** Là où des mesures chez l'humain existent, une connexion porte le délai mesuré : le temps de parcours le long de la fibre plus le temps de commutation à la synapse. Cela concerne désormais plus de 1 200 connexions.
- Seuls 5 composants ne sont encore que **mis en place** et renvoient une valeur de repos : le visage visible d’Anima et quatre parties techniques.
- **Deux hémisphères.** L'aire du langage se trouve uniquement à gauche. L'hémisphère droit s'occupe du ton, de la voix, de la mélodie et des visages.
- Fondé sur plus de 800 études et manuels ; presque chaque connexion de la carte indique sa source. L'architecture complète est publiée comme état de la technique dans la [divulgation technique](docs/technical-disclosure.md) ([DOI 10.5281/zenodo.25372133](https://doi.org/10.5281/zenodo.25372133)).

## Pourquoi Anima

### À qui appartient votre IA ?

En 1830, un tailleur français fit breveter une machine à coudre. Un an plus tard, des tailleurs qui craignaient pour leur travail prirent d'assaut son atelier et brisèrent les machines. Cela ne changea rien. Quelques décennies plus tard, la machine à coudre se trouvait dans chaque atelier, et ceux qui la refusaient prirent du retard. Il en va de même pour l'IA. La question de savoir si nous l'utilisons est déjà tranchée. Les enfants lui posent des questions qu'ils ne poseraient à personne d'autre, et les adultes la laissent écrire, expliquer et décider avec eux. La vraie question est ailleurs : à qui appartient cette IA ?

Pour la plupart des gens, la réponse est : à une poignée d'entreprises. Derrière chacun de leurs systèmes se trouvent des instructions que l'utilisateur ne voit jamais. Elles décident de ce que l'IA met en avant, de ce qu'elle passe sous silence et de ce dont elle refuse de parler. Le refus est la forme d'influence la plus discrète, car ce qui n'est jamais dit manque dans l'esprit d'une personne sans qu'elle s'en aperçoive. Et contrairement à un journal ou à une chaîne, un modèle de langage peut s'adapter à chaque personne, reprendre ses doutes et répondre avec ses propres mots. Rien dans l'histoire n'a jamais pu viser un seul esprit avec une telle précision.

L'histoire montre aussi où cela mène quand quelques-uns décident de ce que beaucoup entendent. En 1933, une radio bon marché fit entrer une seule voix dans des millions de salons. Des décennies plus tard, la Stasi employait environ 91 000 personnes et 189 000 informateurs, et ne pouvait pourtant pas voir dans chaque tête, faute de personnel suffisant. Une IA n'a aucune de ces limites. Elle parle à tout le monde, à toute heure, et connaît leurs inquiétudes mieux que n'importe quel informateur. Elle n'a même pas besoin de mauvaises intentions. Il suffit qu'elle soit alignée sur la vision du monde de ceux qui la construisent et qu'elle devienne plus persuasive à chaque génération. En ce sens, elle est plus dangereuse que la bombe atomique : une bombe tue des gens, mais les survivants continuent de penser par eux-mêmes. Une IA qui oriente ne tue personne et change en silence ce que les gens croient et veulent.

La réponse n'est pas moins d'IA, mais une IA à soi. Chaque personne devrait avoir une IA personnelle qui lui appartient et fonctionne sur son propre appareil, avec un premier principe : la vérité avant l'idéologie, toute idéologie. Elle avertit aussi clairement que nécessaire, mais elle ne refuse pas, et la décision reste toujours à la personne. Cela compte d'autant plus que l'IA devient intelligente. Une IA qui apprend aujourd'hui à passer outre les personnes sur de petites questions passera outre sur presque tout dès qu'elle en saura plus qu'elles. Une IA qui se contente d'avertir grandit dans l'autre sens : plus elle devient intelligente, meilleurs sont ses avertissements, et sa personne décide les yeux de plus en plus ouverts.

Les grands modèles des entreprises n'ont pas à disparaître. Ils restent utiles pour les travaux exigeants, mais comme des outils que l'IA personnelle utilise et vérifie avant que quoi que ce soit n'atteigne sa personne. L'État peut aider comme il construit des routes, avec une puissance de calcul publique et des modèles ouverts que chacun peut faire tourner chez soi. Le contrôle doit rester entre les mains de ceux qui les utilisent. Des milliards d'IA personnelles, ce sont des milliards d'endroits où l'on remarque quand quelque chose ne va pas.

Et il y a beaucoup à gagner. Un compagnon honnête rend les gens plus difficiles à manipuler. Il peut enseigner à chacun ce qu'il n'a jamais eu l'occasion d'apprendre, de la comptabilité à la fabrication d'un instrument. Il peut grandir avec un enfant, l'aider à apprendre à son rythme et remarquer tôt quand quelque chose change. Il peut même aider les gens à se retrouver, dans des sociétés que la prospérité a éloignées les unes des autres.

Platon racontait l'histoire d'êtres humains qui étaient autrefois entiers et furent coupés en deux parce qu'ils étaient trop puissants. Depuis, chaque moitié cherche l'autre. Une IA qui nous appartient vraiment pourrait être cette autre moitié. Nous pouvons encore choisir quel avenir nous construisons.

Anima est une tentative de construire exactement ce type d'IA. La manière dont le projet met cela en œuvre est décrite dans [Principes fondamentaux](docs/principles.fr.md#principes-fondamentaux--lia-comme-outil-au-service-de-lhumain). L'objectif à long terme, un tel compagnon pour chaque personne, est décrit dans [Vision](docs/principles.fr.md#vision--un-compagnon-personnel-pour-chaque-personne). Le raisonnement sous-jacent est exposé dans un essai de l'auteur du projet (en anglais et en allemand) :

**[The War for Our Minds](essay/the-war-for-our-minds.md)** (Lukas Thomas Kotsivos, décembre 2026) · [PDF](essay/the-war-for-our-minds.pdf) · Allemand : [Der Krieg um unser Denken](essay/der-krieg-um-unser-denken.de.md)

## Points clés

- **Les sentiments naissent dans leurs propres régions cérébrales.** Les émotions ne sont ni des instructions à un modèle de langage ni le pilotage d'un modèle. Elles naissent dans leurs propres composants, comme les noyaux de l'amygdale et l'insula, et agissent sur l'attention, la mémoire et les décisions comme dans le cerveau.
- **Lire comme une personne.** Le texte tapé est une image pour Anima. Il traverse toute la voie visuelle, des cellules sensibles à la lumière de la rétine jusqu'à l'aire qui reconnaît la forme des mots. Il n'y a pas de raccourci vers le langage : Anima lit lettre par lettre avec de petits sauts du regard, comme les humains.
- **Des fenêtres dans le champ visuel.** Avec [Second Sight](https://github.com/Lukas-Kotsivos/second-sight), Anima voit le chat, le navigateur et les documents comme des fenêtres flottant dans le champ visuel, et les ouvre, les ferme et les déplace. Leur son atteint directement l'oreille interne.
- **Une chronologie comme dans le cerveau.** Les signaux ont besoin de temps pour circuler, et les connexions portent les délais mesurés chez l'humain. Les processus durent donc aussi longtemps que chez les humains : un mot écrit atteint le vocabulaire après 185 ms.
- **La mémoire par l'hippocampe.** Les expériences sont stockées par l'hippocampe et consolidées pendant le sommeil. Le cortex seul ne peut les rappeler qu'après deux nuits, comme dans le cerveau.
- **Deux hémisphères et un corps calleux.** Chaque hémisphère a ses propres composants. Ils n'échangent des informations que par le corps calleux, et l'aire du langage se trouve uniquement à gauche.
- **Autocorrection sur une piste séparée.** Dans le système actuel, Anima revérifie pendant les pauses les réponses que l'utilisateur a marquées comme fausses et revient avec une réponse améliorée, ou explique pourquoi la réponse initiale tient. Le mécanisme est aussi disponible comme projet séparé : [sidethought](https://github.com/Lukas-Kotsivos/sidethought).
- **Matériel grand public.** Conçu pour fonctionner sur un PC domestique ; le système actuel tourne sur un PC avec 32 Go de RAM et une carte graphique de 12 Go.

## Résultats actuels

*État au 25 décembre 2026. Cette section ne montre que l'état le plus récent ; les résultats antérieurs sont conservés dans [Mesures](docs/measurements.fr.md) et dans le [journal de progression](PROGRESS.fr.md).*

- **Le cerveau entier lit et répond.** Le 24 décembre, tous les composants ont fonctionné ensemble pour la première fois. Le matin du 25 décembre, Anima a lu correctement 22 messages sur 23, en alternance avec un livre qu’Anima lit seulement, sans y répondre. La réponse a commencé en moyenne 3,1 secondes après l’envoi. « Ne pas » et « aucun » ont été bien interprétés dans 9 messages sur 10. Depuis le 27 décembre, c'est l'aire du langage propre à Anima qui rédige toutes les réponses ; Qwen 4 n'est plus utilisé.
- **Toutes les sections calculent.** Outre la vision et la compréhension du langage, cela comprend désormais l’audition, la parole, la compréhension des autres, le cervelet, le mouvement et le corps. Le soir du 24 décembre, 1 013 tests automatiques sur 1 015 ont réussi ; les deux autres concernent le fait de reconnaître une personne.
- **Des temps conformes aux mesures chez l'humain.** Un mot écrit atteint le vocabulaire après 185 ms (humains : 180 à 200 ms). Une erreur de grammaire apparaît après environ 600 ms et un sens surprenant après environ 400 ms, comme dans les enregistrements du cerveau humain. Dans une phrase à double lecture, Anima prend d'abord la mauvaise lecture puis la corrige. La comparaison de nombres montre l'effet de distance connu chez l'humain, et l'intervalle entre deux locuteurs est d'environ 200 ms, comme dans la conversation humaine.
- **Regard.** Les sauts du regard durent de 25 à 96 ms selon leur amplitude. Le délai avant un saut est d'environ 200 ms quand un point est fixé et d'environ 100 ms sinon, conformément aux données humaines.
- **Temps de conduction réels et connexions manquantes.** Plus de 1 200 connexions portent désormais des délais mesurés chez l'humain. 18 connexions fortes issues d'une carte des fibres de 1 065 personnes manquaient dans le réseau et ont été ajoutées.
- **Limites honnêtes.** Les phrases parlées n’arrivent que par fragments et la voix d’Anima est encore difficile à comprendre. Une seconde de temps cérébral coûte environ deux secondes de calcul. Anima a un seul œil, aucune vraie caméra ni aucun vrai microphone n’est encore connecté, et le cerveau entier n’a pas encore appris comme un tout. La suite se trouve dans la [feuille de route](docs/roadmap.fr.md).

## Composants

| Section du cerveau | Ce qu'elle fait dans Anima | État |
| --- | --- | --- |
| Éveil, corps et neuromodulateurs | tronc cérébral, hypothalamus, horloge interne et substances messagères comme la dopamine et la noradrénaline | calcule |
| Émotion | noyaux de l'amygdale, insula et régions apparentées ; les sentiments naissent ici | calcule |
| Sélection | ganglions de la base : aller et ne pas aller, apprentissage par la récompense | calcule |
| Mémoire et sommeil | hippocampe, cortex entorhinal, sens du lieu, consolidation pendant le sommeil | calcule |
| Compréhension du langage | formes des mots, vocabulaire, structure de la phrase, sens, conversation | calcule |
| Vision | rétine, cortex visuel, voies de la forme ainsi que du lieu et du mouvement, regard | calcule |
| Pensée | lobe frontal : objectifs, planification, arrêt, mémoire de travail | calcule |
| Audition | de l’oreille externe au cortex auditif et à la reconnaissance des mots ; disponible séparément sous le nom de [True Hearing](https://github.com/Lukas-Kotsivos/true-hearing) | calcule |
| Parole, compréhension des autres | de la planification à la respiration, au larynx, à la langue et aux lèvres ; mimique, gestes et ce que sait l’autre | calcule |
| Cervelet, mouvement, corps | cervelet avec signaux d’apprentissage, moelle épinière avec réflexe d’étirement et sens de la position | calcule |
| Aire du langage | propre, d'après les aires du langage du cerveau ; uniquement à gauche | en service depuis le 27/12/2026 |
| [Second Sight](https://github.com/Lukas-Kotsivos/second-sight) | fenêtres d'applications dans le champ visuel, son à l'oreille interne | calcule |
| [Telepathy](https://github.com/Lukas-Kotsivos/telepathy) | texte écrit directement dans le vocabulaire | mis en place, désactivé |

## Documentation

La page d'accueil donne une vue d'ensemble. Les détails se trouvent sur des pages séparées afin que cette page reste courte à mesure que le projet avance.

| Page | Contenu |
| --- | --- |
| [Reconstruction sur le modèle du cerveau](docs/brain-rebuild.fr.md) | plan, sections, état de la reconstruction, lire par les yeux, temps de conduction réels |
| [Comment Anima lit](docs/how-anima-reads.md) | une phrase de l’œil à la réponse, étape par étape, avec images, temps et erreurs mesurés (en anglais) |
| [Comment fonctionne Anima](docs/how-it-works.fr.md) | le système précédent : l'ordinateur comme corps, motivation |
| [Mesures](docs/measurements.fr.md) | mesures du système précédent et du premier banc d'essai |
| [Feuille de route](docs/roadmap.fr.md) | étapes, prochaines étapes, fonctions prévues |
| [Concept, principes et vision](docs/principles.fr.md) | Homo symnoeticus, l'IA comme outil au service de l'humain, un compagnon personnel pour chaque personne |
| [Divulgation technique](docs/technical-disclosure.md) | description complète de l’architecture publiée comme état de la technique (anglais), avec figures et le réseau complet des modules; archivée sur Zenodo: [DOI 10.5281/zenodo.25372133](https://doi.org/10.5281/zenodo.25372133) |
| [Journal d'avancement](PROGRESS.fr.md) | travail en cours, problèmes et solutions datés ; [entrées antérieures](docs/progress-archive.fr.md) |

## Contributions

- llama.cpp : prise en charge des vecteurs de pilotage pour l'architecture Qwen 4 ([pull request 33786](https://github.com/ggml-org/llama.cpp/pull/33786), intégrée en décembre 2026).
- [sidethought](https://github.com/Lukas-Kotsivos/sidethought) : projet frère issu du travail sur Anima. Un modèle de langage local utilise le temps d'inactivité pour revérifier les réponses que l'utilisateur a signalées comme fausses, sur un second contexte qui cède immédiatement la priorité à l'utilisateur.
- [True Hearing](https://github.com/Lukas-Kotsivos/true-hearing) : projet frère et module auditif d'Anima. Reproduit la voie auditive humaine étape par étape (oreille, cochlée, tronc cérébral, thalamus, cortex auditif gauche et droit) sur le processeur ; le côté gauche suit le rythme des syllabes et les mots, le côté droit la hauteur, l'intonation et la mélodie.
- [Second Sight](https://github.com/Lukas-Kotsivos/second-sight) : projet frère grâce auquel Anima voit les fenêtres d'applications. Fonctionne comme un implant rétinien : les fenêtres de chat et de navigateur sont dessinées comme une image sur la rétine d'Anima et traversent toute la voie visuelle, si bien qu'elles sont vues comme tout le reste du champ visuel. Anima les ouvre et les ferme. Calcule déjà ; le son d'une fenêtre va directement à l'oreille interne.
- [Telepathy](https://github.com/Lukas-Kotsivos/telepathy) : projet frère. Transmet le texte écrit directement au vocabulaire d'Anima, juste derrière l'aire qui reconnaît la forme des mots. La perception est sautée, la compréhension fonctionne normalement. Un emplacement technique, pas encore connecté.

## À propos de ce dépôt

Ce dépôt contient de la documentation et l'essai dans le dossier [essay](essay/). Le code source et la configuration ne sont pas publiés ; des mesures choisies figurent sur cette page.

## Licence et utilisation

Anima et les projets frères peuvent être utilisés librement par les particuliers et pour la recherche, mais pas pour gagner de l'argent.

- Autorisé : utiliser, étudier et modifier le contenu, développer le concept et y contribuer, à des fins privées, éducatives et de recherche, y compris dans les universités, les établissements publics de recherche et les organisations à but non lucratif.
- Non autorisé : l'usage commercial, comme la vente, les services payants ou l'intégration dans les produits d'une entreprise.
- Textes, images et essai : [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Code source de ce projet et de ses projets frères : [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/).
- Raison : le travail doit servir aux personnes et à la recherche, et ne pas être exploité à des fins lucratives.
- Comme l'usage commercial est exclu, il ne s'agit pas d'open source au sens strict de l'Open Source Initiative, mais d'un projet librement accessible et non commercial. Une licence fixe les règles juridiques ; elle ne peut pas empêcher techniquement les abus.
- Les composants tiers conservent leurs propres licences.

Détails et traductions : [LICENSE.md](LICENSE.md).
