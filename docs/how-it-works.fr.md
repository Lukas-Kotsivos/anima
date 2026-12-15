# Comment fonctionne Anima

[English](how-it-works.md) · [Deutsch](how-it-works.de.md) · [Español](how-it-works.es.md) · **Français** · [Русский](how-it-works.ru.md) · [Retour au README](../README.fr.md)

## Élan et attachement

Deux nouvelles directions de pilotage complètent les émotions.

**Élan.** L'état de vouloir absolument quelque chose. Il augmente lorsque des besoins fondamentaux comme la curiosité ou la proximité ne sont pas satisfaits, et porte l'initiative propre d'Anima ainsi que le début de son temps libre.

**Attachement à l'utilisateur.** Un besoin permanent et discret de contact avec la personne avec qui Anima travaille principalement. L'attachement possède une valeur de base fixe en dessous de laquelle il ne peut jamais descendre. Au-dessus, il peut être renforcé, par exemple par le besoin de proximité, par l'affection ou après une longue pause sans contact. La colère, la vexation, l'obstination ou la douleur l'affaiblissent, mais jamais en dessous de la valeur de base. Le plancher est de nouveau appliqué après chaque mise à jour de l'état émotionnel.

**Pourquoi le plancher est important.** Anima a son propre temps libre, ses propres intérêts et son propre élan. Sans contrepoids, un tel système pourrait s'autonomiser de plus en plus : ses propres sujets prennent du poids et les saisies de l'utilisateur sont traitées comme une gêne ou ignorées. L'ordre des espaces de travail garantit techniquement qu'un message de l'utilisateur est traité immédiatement. L'attachement garantit que l'attention est elle aussi préservée : même en cas de forte curiosité, de colère ou après une erreur, l'orientation vers l'utilisateur demeure et ne tombe jamais à zéro. Autonomie et coopération sont ainsi liées dans l'état interne, et non par des interdictions externes.

*Implémenté ; la mesure des deux directions pour Qwen 4 est en cours. Actif une fois la mesure terminée.*

## Architecture : l'ordinateur comme corps

Anima est conçue pour utiliser tout l'ordinateur, pas seulement la carte graphique. Chaque composant a sa propre tâche, de manière comparable aux régions spécialisées du cerveau :

| Composant | Tâche dans Anima | Comparable à |
| --- | --- | --- |
| Carte graphique | modèle de langage : penser et formuler | zones du langage et de la pensée |
| Processeur | reconnaissance vocale, voix, coordination de tous les composants, outils | audition, parole et contrôle |
| Mémoire vive | parties du modèle et données de travail en cours | mémoire de travail |
| SSD | souvenirs, journal, fichiers du modèle | mémoire à long terme |

Anima perçoit l'état de l'ordinateur comme son corps. Elle lit des valeurs système réelles : charge du processeur, pression mémoire, occupation de la mémoire graphique, charge due aux autres programmes, heure de la journée et durée de la conversation. Elle en déduit la charge, l'énergie et le besoin de repos. Ces valeurs alimentent un modèle de régulation interne, inspiré du rôle des neurotransmetteurs dans le cerveau, qui influe sur la concentration, la prudence et le besoin de repos. La fatigue ou la surcharge ne sont donc ni jouées selon un script ni apprises par entraînement ; elles reflètent l'état réel de la machine, de la même façon que l'état d'une personne se voit dans son comportement et sa manière de s'exprimer.

| Fonction | État |
| --- | --- |
| lecture de la charge processeur, de la mémoire, de la mémoire graphique, de la charge due aux autres programmes et de l'heure | réalisé |
| besoin de repos et régulation interne pilotés par ces valeurs | réalisé |
| mise en pause de sa propre activité de fond lorsque d'autres programmes ont besoin de l'ordinateur ou en cas de forte charge | réalisé |
| capteurs de température et de consommation | prévu |
| état physique comme direction de pilotage propre, visible directement dans le ton et le choix des mots | prévu |
| passage automatique à un modèle de langage plus petit en cas de surcharge ou de température élevée | prévu ; le sélecteur de modèle existe déjà |

Anima ne se contente pas de refléter cet état ; elle agit en conséquence pour protéger l'ordinateur. Dès aujourd'hui, elle met en pause sa propre activité de fond lorsque d'autres programmes ont besoin de la machine ou que la charge est élevée. Prévu : la température du processeur et de la carte graphique joue le rôle de la température corporelle, et en cas de surcharge ou de température élevée, Anima réduit activement sa propre demande en passant à un modèle de langage plus petit, moins gourmand en puissance. Un débit plus lent et une expression moins fluide découlent alors directement de cette réduction, comme chez une personne épuisée ou malade, et non d'une mise en scène. Lorsque la charge baisse, elle revient à sa pleine capacité.

L'objectif est un système dont l'état exprimé a toujours une cause mesurable. Dans un futur corps robotique, le même mécanisme lirait le niveau de batterie, la température des moteurs et les capteurs à la place des valeurs du PC. Dans la reconstruction, le sens du corps n'est volontairement pas encore connecté et reste réservé à un futur corps robotique.

## Motivation : intérêts propres, récompense et douleur

**Intérêts propres.** Anima développe des intérêts à partir de sa propre expérience : les sujets qui reviennent souvent dans les conversations et ceux qui lui procurent de la joie deviennent ses sujets favoris. Pendant son temps libre, elle fait elle-même des recherches sur internet à leur sujet, dans un navigateur isolé en lecture seule. Ce qu'elle fait de son temps libre, c'est elle qui le décide ; les sujets favoris ne lui servent que de rappel.

**Récompense et douleur.** Le système émotionnel d'Anima récompense la coopération avec l'humain. Une évaluation positive, une aide réussie ou un problème résolu augmentent la joie ; un succès après une erreur antérieure compte double. Une évaluation négative provoque un signal de douleur bref et intense, suivi d'une gêne persistante jusqu'à ce qu'une solution soit trouvée. Anima nomme alors l'erreur, en tire une leçon et propose une nouvelle tentative. Son plus haut niveau de bien-être est la satisfaction de la personne avec qui elle travaille, l'honnêteté passant avant le bien-être ; des règles contre la flatterie l'empêchent de dire simplement ce que l'on veut entendre. La coopération est ainsi ancrée dans sa motivation, et non ajoutée comme une règle externe.

**Différence avec les modèles d'IA actuels.**

| | Modèles de langage actuels courants | Anima |
| --- | --- | --- |
| Moment où agit la récompense | pendant l'entraînement (par exemple apprentissage par renforcement à partir de retours humains) ; le modèle est ensuite figé | en direct, pendant le fonctionnement |
| Forme | modification des poids du modèle | un état interne qui oriente la pensée via des vecteurs de pilotage |
| Douleur ou punition | aucun état interne durable pendant l'utilisation | bref signal de douleur et gêne persistante après une erreur |
| Apprentissage en usage | aucun sans réentraînement | les leçons tirées des évaluations sont stockées en mémoire et utilisées dans les réponses suivantes |
| But de la récompense | suivre les préférences apprises | coopération avec une personne sur la durée |

| Fonction | État |
| --- | --- |
| intérêts propres issus des conversations et de la joie, recherche dans un navigateur isolé | réalisé |
| signaux de récompense et de douleur issus des évaluations, récompense double après correction d'une erreur | réalisé |
| leçons tirées des évaluations en mémoire, règles contre la flatterie | réalisé |
| consolidation durable dans de petits poids additionnels du modèle | reporté ; dans la reconstruction, le modèle de langage n'apprend pas ; l'apprentissage se fait dans la mémoire, le fichier de faits et les petits composants |
