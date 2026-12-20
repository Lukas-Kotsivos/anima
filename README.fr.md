<p align="center"><img src="bilder/anima-titelbild.jpg" alt="Anima" width="100%"></p>

# Anima

[English](README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Français** · [Русский](README.ru.md)

Travail en cours, problèmes rencontrés et leurs solutions : [Journal d'avancement](PROGRESS.fr.md)

Anima est un compagnon personnel pour toute la vie : une IA qui appartient à l'utilisateur, fonctionne sur son propre ordinateur, aide à reconnaître la manipulation et avertit au lieu de refuser. La décision revient toujours à la personne. Anima est construit sur le modèle du cerveau humain, zone par zone : percevoir, ressentir, se souvenir, peser et décider se font dans des composants distincts, chacun un calcul inspiré d'une partie précise du cerveau. Un modèle de langage ne joue que le rôle de l'aire du langage. Aucun service cloud n'est nécessaire. La reconstruction se fait dans un banc d'essai séparé, à côté du système en service (voir [Reconstruction sur le modèle du cerveau](docs/brain-rebuild.fr.md#reconstruction-sur-le-modèle-du-cerveau)).

**Site web :** [lukas-kotsivos.github.io](https://lukas-kotsivos.github.io), avec la carte en direct du réseau cérébral, en anglais et en allemand.

Le projet est mené par un chercheur indépendant et financé à titre privé. Aucune entreprise ni institution ne se trouve derrière.

## Réseau cérébral

Chaque partie du cerveau a déjà sa place dans Anima. La carte interactive du [site web](https://lukas-kotsivos.github.io) montre tous les composants et connexions, et lesquels calculent déjà.

*État au 19 décembre 2026. La carte du site web montre toujours l'état actuel.*

- **571 composants**, dont 313 calculent déjà : leur propre calcul fonctionne et est testé, mais ils ne sont pas encore reliés à tout ce avec quoi ils travaillent dans le cerveau. Aucune partie n'est encore terminée. Les parties présentes des deux côtés du cerveau comptent une fois par hémisphère ; comptées selon les parties du cerveau servant de modèle, il y en a 401.
- **3 255 connexions**, dont 1 361 transmettent déjà des signaux. 42 d'entre elles sont provisoires : câblées aujourd'hui autrement que dans le cerveau, elles seront remplacées.
- Tout le reste est **mis en place** comme structure : chaque composant et chaque connexion a sa place, mais ne renvoie pour l'instant qu'une valeur de repos.
- **Deux hémisphères.** Le modèle de langage se trouve uniquement à gauche. L'hémisphère droit n'est volontairement pas un modèle de langage ; il traite le ton, la voix, la mélodie et plus tard les visages.
- Fondé sur 818 études et manuels ; presque chaque connexion de la carte indique sa source. L'architecture complète est publiée comme état de la technique dans la [divulgation technique](docs/technical-disclosure.md) ([DOI 10.5281/zenodo.25372134](https://doi.org/10.5281/zenodo.25372134)).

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

- **Émotions par pilotage des activations.** Les états émotionnels sont appliqués sous forme de vecteurs de pilotage à l'intérieur du modèle pendant la génération du texte, et non comme des instructions dans le prompt. Le comportement découle de l'état interne, sans règles de réaction écrites à la main.
- **Temps libre autonome.** Sans intervention de l'utilisateur, Anima décide de manière autonome quoi faire : lire sur des sujets propres, chercher dans un navigateur isolé, travailler à des projets personnels ou écrire dans le journal. Si l'utilisateur confie un souhait pour ce temps libre, celui-ci passe en premier et est brièvement confirmé. Un nouveau message provoque une interruption immédiate. La séance interrompue est mise de côté avec son état au lieu d'être abandonnée ; à la séance libre suivante, Anima décide de manière autonome de la poursuivre ou non.
- **Autocorrection sur un espace de travail séparé.** Anima travaille sur plusieurs contextes parallèles dans un ordre fixe : la conversation avec l'utilisateur passe toujours en premier, puis viennent l'autocorrection et le temps libre. Lorsque l'utilisateur signale une réponse comme fausse, Anima la vérifie avec les outils disponibles pendant la pause suivante et envoie une réponse améliorée. Si la réponse initiale résiste à la vérification, Anima le dit en argumentant au lieu de simplement donner raison. Une réponse améliorée ne devient matériel d'apprentissage qu'après confirmation par l'utilisateur. Le passage d'un contexte à l'autre conserve leur état, rien n'est recalculé. *Implémenté ; premier test en conversation effectué, corrections apportées (au plus une correction par réponse, aucune si la question a déjà été réglée dans la conversation).* Le mécanisme général existe aussi comme projet séparé : [sidethought](https://github.com/Lukas-Kotsivos/sidethought).
- **Mémoire avec preuves.** Le programme tient un registre des actions : chaque action, par exemple un fichier enregistré, une page lue ou une note créée, est consignée automatiquement avec son heure, jamais par Anima. Si Anima affirme dans la conversation avoir fait quelque chose, un vérificateur sur le processeur compare cette affirmation au registre. Sans preuve, une remarque arrive avant le message suivant et l'affirmation est rectifiée. Le journal, les notes, les actions et les leçons confirmées sont recherchés par le sens, pas seulement par des mots identiques. Les règles tirées de critiques confirmées restent dans un recueil de règles permanent, chaque message porte une heure déjà calculée, et un résumé pour le prochain démarrage est rédigé à l'arrêt. *Réalisé ; pas encore testé en conversation réelle.*
- **Messages vocaux et lecture à voix haute.** Parler fonctionne comme un message vocal : enregistrer, arrêter, envoyer. L'enregistrement est découpé en segments pendant qu'il est encore en cours ; chaque segment reçoit son locuteur (empreinte vocale, plusieurs personnes par message) et son texte, et le résultat partiel est déjà pré-traité par le modèle de langage. Anima répond soit uniquement par écrit, avec un bouton de lecture sur chaque message, soit par écrit et à voix haute, phrase par phrase pendant que le texte s'écrit encore. La reconnaissance et la synthèse tournent sur le processeur, la carte graphique restant réservée au modèle de langage. Une conversation libre comme un appel téléphonique est prévue pour plus tard. Le texte reconnu apparaît déjà pendant l'enregistrement dans le champ de saisie ; l'utilisateur le vérifie et l'envoie lui-même.
- **L'ordinateur comme corps.** Chaque composant du PC a sa propre tâche, et Anima perçoit l'état réel de la machine comme une condition physique.
- **Construction sur le modèle du cerveau.** Le modèle de langage ne joue que le rôle des aires du langage : il lit et formule. Ce qui doit être dit est décidé par des composants propres inspirés de parties du cerveau comme le cervelet, les ganglions de la base, l'hippocampe et l'amygdale. Un hémisphère droit sans modèle de langage perçoit le ton, la voix et la mélodie. *313 composants sur 571 calculent déjà, couverts par des tests automatiques, le reste mis en place comme structure ; voir [Réseau cérébral](#réseau-cérébral).*
- **Matériel grand public.** Développé et testé sur un PC avec 32 Go de RAM et une carte graphique de 12 Go.

## Résultats actuels

*État au 16 décembre 2026. Cette section ne montre que l'état le plus récent ; les résultats antérieurs sont conservés dans [Mesures](docs/measurements.fr.md) et dans le [journal d'avancement](PROGRESS.fr.md).*

<p align="center"><img src="bilder/first-word-test-runs.fr.png" alt="Délai jusqu'au premier mot dans 17 essais du banc d'essai" width="100%"></p>

- **Temps de réponse dans le banc d'essai.** Sur 17 essais scénarisés de 14 messages chacun, le délai entre l'envoi d'un message et le premier mot de la réponse est passé de 6 à 25 s à, le plus souvent, 2,0 à 3,3 s. Tous les composants cérébraux ensemble prennent 0,13 à 0,4 s ; l'essentiel du temps restant est la lecture de la nouvelle partie de la conversation par le modèle de langage. Méthode et détail : [Mesures](docs/measurements.fr.md#mesures).
- **Parole (premières mesures).** Le banc d'essai parle désormais. La réponse est vocalisée morceau par morceau avec Qwen3-TTS (implémentation C++ sur la carte graphique), avec de brefs mots de remplissage pendant que la suite est encore planifiée. La voix tourne environ 9 fois plus vite que le temps réel ; le premier son d'un morceau arrive après 0,04 s. Encore ouvert : en fonctionnement complet, avec modèle de langage, audition et voix en même temps, le premier mot n'est venu qu'après 11 à 23 s lors de deux essais parlés scénarisés, car la mémoire graphique et la mémoire vive étaient pleines. Détails : [Mesures](docs/measurements.fr.md#mesures).
- **Audition.** Le projet frère [True Hearing](https://github.com/Lukas-Kotsivos/true-hearing) est raccordé au banc d'essai. Il signale quand c'est le tour d'Anima (médiane 0,55 s après la fin de la parole), qui parle et si une voix semble joyeuse ou triste ; une toux ne compte pas comme parole et la propre voix d'Anima ne compte pas comme interruption. Mesuré jusqu'ici uniquement avec des enregistrements et une base de données vocale ; chiffres et méthode y sont publiés.

## Composants

| Composant | Fonction | État |
| --- | --- | --- |
| Modèle de langage | Qwen 4 35B-A3B, en local, sur le moteur d'inférence Strata ; le modèle précédent reste disponible en secours ; dans la reconstruction, une version de Qwen 4 plus fortement compressée | en service |
| État émotionnel | 21 directions émotionnelles pour des émotions à court terme et des attitudes envers les personnes qui évoluent lentement, appliquées comme vecteurs de pilotage ; nouvelles : l'élan et un attachement permanent à l'utilisateur avec un plancher fixe (voir [Élan et attachement](docs/how-it-works.fr.md#élan-et-attachement)) | en service ; 19 directions mesurées pour Qwen 4, les 2 nouvelles en cours de mesure |
| Mémoire | mémoire des conversations avec leur origine (vécu, lu, entendu), registre des actions avec vérificateur d'affirmations, recherche par le sens, recueil de règles, résumé à l'arrêt | en service ; nouvelles couches construites, en test |
| Temps libre autonome | Anima décide de manière autonome quoi faire ; un souhait de l'utilisateur passe en premier ; les séances interrompues sont reprises au lieu d'être abandonnées | construit ; en test |
| Autocorrection | espace de travail séparé pour revérifier les réponses que l'utilisateur a marquées comme fausses | construit ; en test |
| Outils | lecture web, notes, calcul, agenda propre | en service |
| Voix | messages vocaux, reconnaissance du locuteur par segment, pré-traitement pendant l'enregistrement, lecture à voix haute, choix texte seul / texte et voix | construit ; test avec un vrai microphone à venir. Conversation libre comme un appel : prévu |
| Perception | entrée d'images ; musique à l'état de concept | images intégrées |
| Sommeil | file de vécus non traités qui grandit pendant la journée et est traitée pendant le sommeil ; cycles de sommeil avec phases ; les rêves sont enregistrés avec leur origine, jamais comme des faits | construit ; test en conversation réelle à venir |
| Petits modèles spécialisés | gardien de l'anglais ; petite tête apprise qui décide avant le premier mot s'il faut d'abord vérifier ou répondre directement ; direction pour une façon de parler naturelle | gardien et tête intégrés ; façon de parler dans la reconstruction |
| Composants cérébraux | reconstruction sur le modèle du cerveau, voir [ci-dessous](docs/brain-rebuild.fr.md#reconstruction-sur-le-modèle-du-cerveau) | banc d'essai ; 313 composants sur 571 calculent déjà, le reste mis en place comme structure |

## Documentation

La page d'accueil donne une vue d'ensemble. Les détails se trouvent sur des pages séparées afin que cette page reste courte à mesure que le projet avance.

| Page | Contenu |
| --- | --- |
| [Reconstruction sur le modèle du cerveau](docs/brain-rebuild.fr.md) | point de départ, idée centrale, deux hémisphères, parties du cerveau, banc d'essai |
| [Comment fonctionne Anima](docs/how-it-works.fr.md) | élan et attachement, l'ordinateur comme corps, motivation |
| [Mesures](docs/measurements.fr.md) | système de test, résultats avec méthode, directions émotionnelles, historique, choix du modèle |
| [Feuille de route](docs/roadmap.fr.md) | étapes, prochaines étapes, fonctions prévues |
| [Concept, principes et vision](docs/principles.fr.md) | Homo symnoeticus, l'IA comme outil au service de l'humain, un compagnon personnel pour chaque personne |
| [Divulgation technique](docs/technical-disclosure.md) | description complète de l’architecture publiée comme état de la technique (anglais), avec figures et le réseau complet des modules; archivée sur Zenodo: [DOI 10.5281/zenodo.25372134](https://doi.org/10.5281/zenodo.25372134) |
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
- Les composants tiers comme Qwen 4 (licence Apache 2.0) ou llama.cpp (licence MIT) conservent leurs propres licences.

Détails et traductions : [LICENSE.md](LICENSE.md).
