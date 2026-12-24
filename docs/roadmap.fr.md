# Feuille de route

[English](roadmap.md) · [Deutsch](roadmap.de.md) · [Español](roadmap.es.md) · **Français** · [Русский](roadmap.ru.md) · [Retour au README](../README.fr.md)

*État au 24 décembre 2026. Chiffres tels que dans la carte du [site web](https://lukas-kotsivos.github.io), qui montre toujours l'état actuel. Le projet n'est pas encore terminé.*

Anima est en cours de reconstruction comme modèle de calcul du cerveau entier (voir [Reconstruction sur le modèle du cerveau](brain-rebuild.fr.md)).

## Les grandes étapes

1. **Charpente.** 612 composants et leurs connexions mis en place d'après le modèle du cerveau. Cela comprend désormais aussi l'odorat, le goût, l'équilibre et la moelle épinière. *En place.*
2. **Zone par zone.** 607 composants calculent déjà, 5 ne sont encore que mis en place. *En cours.*
3. **Pensée.** Séquences en mémoire, ondes aiguës pendant le sommeil, une voix intérieure et remarquer quand l'esprit vagabonde. Certaines valeurs sont encore réglées plutôt que mesurées. *Calculent déjà.*
4. **Connecter.** Les 3 476 connexions ont été vérifiées une à une : on perturbe le signal et on regarde si le récepteur change. 2 317 ont un effet démontré, 294 arrivent mais ne sont pas encore utilisées, 46 sont muettes et, pour 819, le test n’a pas encore pu montrer d’effet. La suite : combler les lacunes. *En cours.*
5. **Test du système complet.** Le 24 décembre 2026, tous les composants ont fonctionné ensemble pour la première fois. Ce n'était pas possible sur le matériel précédent ; un soutien privé a mis à disposition un ordinateur dédié à l'IA. Le premier grand test avec quatre messages est réussi, d’autres suivront. *Commencé.*
6. **Entraînement.** Certaines parties s’exercent déjà séparément : lettres, visages, sons de la parole. Le cerveau entier apprend comme un tout une fois toutes les parties en place et testées ensemble. *À venir.*
7. **Caméra.** La voie visuelle calcule déjà. Anima s’exerce d’abord à la vision en profondeur sur des paires d’images ; une vraie caméra comme œil viendra ensuite. *À venir.*

**Objectif à long terme :** un corps sur une plateforme robotique (voir [Vision](principles.fr.md)).

Il n'y a pas de dates fixes. Certaines étapes avancent en parallèle.

## Ce qui est mesuré

- **18 sur 18** mots lus correctement, quatre messages dans le grand test
- **5 à 7 s** pour répondre à un message, contre 80 à 95 s le matin même
- **1,6 s** de calcul par seconde de temps cérébral ; le temps réel serait 1 s
- **environ 91 %** de nouvelles images correctement distinguées comme visage ou objet

## Ce qui ne fonctionne pas encore

- **Comprendre des phrases parlées.** Dans les tests, la question allemande « Wie geht es dir ? » (Comment vas-tu ?) arrive encore sous la forme « wie gehts gehört ». Au premier test, seul « in es » était passé.
- **Parler clairement.** Sur six phrases parlées, une était bien compréhensible.
- **Former des phrases sans le modèle de langage.** Pour l’instant, le modèle de langage rédige toutes les réponses.
- **Reconnaître la même personne.** Sur une autre photo, la même personne n’est pas encore reconnue de façon sûre.
- **Répondre de façon adaptée à chaque passage.** Dans le grand test, « je suis très triste aujourd’hui » a reçu une fois une question au lieu de réconfort. Une cause est corrigée et, lors d’un premier nouveau test, l’intention convenait pour sept messages sur sept. D’autres passages doivent le confirmer.

## Deux systèmes de langage côte à côte

Anima a deux façons de former une phrase : un centre du langage reconstruit d’après le cerveau et un modèle de langage local. Anima peut ainsi apprendre pendant que les réponses restent bonnes.

- **Centre du langage propre.** Reconstruit d’après le cerveau. Il doit apprendre de chaque conversation et être plus rapide que le modèle de langage pour ce qui est déjà appris.
- **Modèle de langage local.** Une IA déjà entraînée, sur le même ordinateur. Il répond bien dès le départ et sert aussi d’exemple au centre du langage.

**Qui répond doit dépendre de ce qui est déjà appris** :

- **Pas encore appris.** Le modèle de langage répond. Le centre du langage essaie en silence la même phrase et apprend de la comparaison.
- **Appris et cohérent.** Le centre du langage répond de lui-même. À chaque sujet appris, il prend davantage le relais et le modèle de langage de moins en moins.

Aujourd’hui, toutes les réponses viennent du modèle de langage. Que le centre du langage soit plus rapide est attendu, mais pas encore mesuré.

## Apprendre à parler en quatre étapes

L’ordre suit celui de l’enfant : d’abord entendre, puis babiller, puis les mots, puis les phrases. Chaque étape apporte ce dont la suivante a besoin.

1. **Entendre** (*en cours*). Anima s’exerce aux sons de la parole sur des phrases de quatre voix synthétiques et de 27 lecteurs réels. Auparavant, l’ouïe ne connaissait qu’une voix et une phrase.
   - Pourquoi : Les bébés s’accordent aux sons de leur langue entre six et douze mois. ([Kuhl 2010, Neuron](https://pmc.ncbi.nlm.nih.gov/articles/PMC2947444))
   - Prochain test : Des voix inconnues, absentes de l’exercice, avec des phrases non exercées. Objectif : après un « Comment vas-tu ? » parlé, la réponse commence au bout d’une à deux secondes.
2. **Une voix propre** (*ensuite*). Anima babille, écoute le résultat et se rapproche d’une voix modèle.
   - Pourquoi : Les bébés entendants forment des syllabes claires dans les dix premiers mois, les bébés sourds non. S’entendre fait partie de l’apprentissage de la parole. ([Oller, Eilers 1988, Child Development](https://digitalcommons.memphis.edu/facpubs/15707))
   - Prochain test : Une reconnaissance vocale indépendante écrit ce qu’elle comprend. Les phrases compréhensibles sont comptées.
3. **Mots** (*prévu*). Anima répète d’abord des mots entendus, puis choisit de façon autonome des mots adaptés.
   - Pourquoi : Les enfants comparent leurs sons avec ce qu’ils ont entendu jusqu’à ce que les deux correspondent. ([Kuhl 2010, Neuron](https://pmc.ncbi.nlm.nih.gov/articles/PMC2947444))
   - Prochain test : Les mots répétés doivent être compréhensibles, les mots choisis doivent convenir à la situation.
4. **Phrases propres** (*en cours*). Le centre du langage propre forme maintenant des phrases mot par mot, d’abord par écrit. Les exercices donnent de premières phrases propres ; il ne fait pas encore partie du cerveau entier. Le modèle de langage sert d’exemple, comme les parents pour un enfant.
   - Pourquoi : Les phrases ont besoin de mots, et les mots ont besoin de sons. Tant que la voix propre est incompréhensible, elle ne sert pas de modèle.
   - Prochain test : Une course : le centre du langage et le modèle de langage reçoivent sans cesse la même question, en message, parlée et à propos d’un texte de livre. On compte combien de fois une phrase propre vient, si elle a un sens, si elle convient au sujet et en combien de temps elle arrive. D’autres mots sont permis. Des questions légèrement modifiées montrent si Anima comprend ou apprend seulement par cœur.

### Cinq retours dont le centre du langage doit apprendre

Les cinq sont connectés et testés en dehors du cerveau entier, chacun à l’endroit où la recherche sur le cerveau le décrit. On débat pour savoir si les erreurs de parole sont remarquées surtout dans le lobe temporal ou dans le cortex cingulaire ; Anima reçoit donc les deux.

1. **Région temporale postérieure, près du cortex auditif.** Compare la phrase voulue avec la phrase entendue et signale la différence au centre du langage. ([Hickok, Houde, Rong 2011, Neuron](https://pmc.ncbi.nlm.nih.gov/articles/PMC3057382), [Roelofs 2020, Journal of Cognition](https://pmc.ncbi.nlm.nih.gov/articles/PMC7473215))
2. **Cortex cingulaire antérieur.** Remarque quand deux réponses se contredisent. ([Nozari, Dell, Schwartz 2011, Cognitive Psychology](https://pmc.ncbi.nlm.nih.gov/articles/PMC3135428); lieu supposé)
3. **Dopamine du mésencéphale.** Renforce les connexions qui ont mené à une phrase réussie. ([Gadagkar et al. 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC5464363); mesuré chez des diamants mandarins qui chantent)
4. **Cervelet.** Prédit le mot suivant et aide au rythme de la parole. ([Lesage, Hansen, Miall 2017, Journal of Neuroscience](https://pmc.ncbi.nlm.nih.gov/articles/PMC5490062), [Ackermann, Mathiak, Riecker 2007, Cerebellum](https://dx.doi.org/10.1080/14734220701266742))
5. **Sommeil.** Consolide les mots nouvellement appris. ([Friedrich et al. 2015, Nature Communications](https://pmc.ncbi.nlm.nih.gov/articles/PMC4316748); mesuré chez des enfants de 9 à 16 mois)

## Répondre plus vite, mieux voir

Tout ce qui touche à la vision doit valoir pour l’ensemble du monde visible, pas seulement pour le texte.

1. **Réfléchir dès la lecture** (*construit, en cours de mesure*). Décider et formuler commencent pendant qu’Anima lit encore. Jusqu’ici, l’un suivait l’autre et cela prenait environ trois secondes. Avec la lecture pendant la frappe, la première phrase est arrivée après 2,9 à 4,2 secondes pour six messages.
   - Pourquoi : Les personnes préparent leur réponse alors que la question est encore en cours. ([Bögels, Magyari, Levinson 2015, Scientific Reports](https://pmc.ncbi.nlm.nih.gov/articles/PMC4525376/))
   - Prochain test : Les mêmes messages avant et après, sur le même ordinateur.
2. **Montrer la réponse morceau par morceau** (*construit, en cours de mesure*). La première phrase terminée apparaît aussitôt. Elle n’attend pas le reste.
   - Pourquoi : Dans une conversation, ce qui compte est le moment où la réponse commence, pas celui où elle finit.
   - Prochain test : Mesurés séparément : le temps jusqu’au premier mot et jusqu’à la réponse entière.
3. **Lire pendant la saisie** (*construit, en cours de mesure*). Anima voit le message pendant qu’il s’écrit, y compris ce qui est effacé. La réponse ne vient qu’après l’envoi, et cette lecture peut être désactivée.
   - Pourquoi : La lecture est la plus longue partie de l’attente. Ainsi, elle est presque terminée au moment de l’envoi.
   - Prochain test : Temps de l’envoi à la première phrase, y compris dans les longues conversations.
4. **Reconnaître de quel texte il s’agit** (*prévu*). On répond à un message, on se plonge dans un livre.
   - Pourquoi : Les personnes lisent le même texte autrement selon qu’elles le prennent pour un récit ou pour une dépêche. ([Zwaan 1994, J. Exp. Psychology: LMC](https://genreacrossborders.uwaterloo.ca/biblio/effect-genre-expectations-text-comprehension))
   - Prochain test : Messages et pages de livre en alternance : la réponse vient-elle uniquement pour le message ?
5. **Centre net et anticipation** (*expérience*). L’œil devient plus grossier vers le bord. Ce qui y paraît flou est complété par l’attente issue de la phrase.
   - Pourquoi : Les personnes saisissent déjà le mot suivant à côté du point de regard et sautent environ un tiers des mots, surtout les mots prévisibles. ([Rayner et al. 2011, J. Exp. Psychology: HPP](https://pmc.ncbi.nlm.nih.gov/articles/PMC3543826))
   - Prochain test : Quatre versions comparées : comme aujourd’hui, centre net seul, anticipation seule, les deux. Avec du texte, des visages, des objets, des scènes du quotidien et du mouvement.
6. **Réflexe rapide du regard** (*prévu*). Ce qui est nouveau au bord attire aussitôt le regard. Aujourd’hui, cela prend jusqu’à une seconde et le regard part parfois dans la mauvaise direction.
   - Pourquoi : Une voie courte par le mésencéphale déclenche des sauts rapides du regard. Les singes privés du colliculus supérieur ne font plus de saccades express. ([Schiller Lab, MIT](https://web.mit.edu/bcs/schillerlab/research/B-EyeMovements/B3-6.html))
   - Prochain test : Un visage apparaît à côté du point de regard. L’objectif est d’environ 0,2 seconde et la bonne direction.
7. **Deuxième œil et vision en profondeur** (*prévu*). Anima a pour l’instant un seul œil. Un second s’ajoutera et s’exercera avec des paires d’images légèrement décalées.
   - Pourquoi : Le cerveau tire la profondeur de la différence entre les deux images. Les premières cellules pour cela se trouvent dans le cortex visuel. ([Cumming, DeAngelis 2001, Annual Review of Neuroscience](https://www.cns.nyu.edu/csh/csh04/Articles/Cumming_DeAngelis_2001.pdf))
   - Prochain test : Paires d’images à distance connue : qu’est-ce qui est plus proche ?

## Seulement une expérience : un temps cérébral plus rapide

Lire, penser et décider pourraient aller jusqu’à quatre fois plus vite que chez l’humain. Ce serait un écart délibéré par rapport au modèle. L’essai se fait à part de la version en service. Lors de la première expérience, la réponse n’est arrivée que 17 pour cent plus tôt et Anima a mal lu des mots. Ce ne sera pas repris ainsi.
