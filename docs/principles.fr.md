# Concept, principes et vision

[English](principles.md) · [Deutsch](principles.de.md) · [Español](principles.es.md) · **Français** · [Русский](principles.ru.md) · [Retour au README](../README.fr.md)

## Concept : Homo symnoeticus

Anima repose sur une thèse de travail sur la manière dont la pensée humaine et celle des machines évolueront ensemble. Les deux ont des forces différentes :

| Pensée humaine | Systèmes d'IA |
| --- | --- |
| pensée abstraite et formation de nouveaux concepts | grande mémoire de travail et à long terme |
| reconnaissance de motifs à partir de peu d'exemples | vitesse de traitement |
| intuition et jugement dans l'incertitude | étendue des connaissances disponibles |
| fixer des objectifs et donner du sens | endurance et régularité sur de longues tâches |
| expérience ancrée dans un corps et un monde social | traitement précis et reproductible de grandes quantités de données |

La thèse : ces forces se complètent, et la pensée de demain combinera de plus en plus les deux. La dépendance va dans les deux sens. Les systèmes d'IA ont besoin de l'humain pour les objectifs, le sens et le jugement ; l'humain a besoin des systèmes d'IA pour la mémoire, la vitesse et l'étendue des connaissances. Le projet appelle *Homo symnoeticus* (du grec *syn*, ensemble, et *noesis*, pensée) l'humain qui pense dans cette symbiose, et le considère comme l'hypothèse d'une étape suivante possible dans le développement de l'espèce humaine, cognitive et culturelle plutôt que biologique. Anima est une expérience concrète dans cette direction : un interlocuteur IA doté d'une mémoire et d'un état interne propres, conçu pour une collaboration durable plutôt que pour des tâches isolées.

L'idée d'une personne artificielle est ancienne. On la trouve dans le géant de bronze Talos et la statue Galatée des mythes grecs et romains, dans le Golem de la tradition juive, dans les automates écrivains et dessinateurs du XVIIIe siècle, dans *Frankenstein* de Mary Shelley (1818), dans la pièce *R.U.R.* de Karel Čapek (1920, à l'origine du mot « robot »), dans les récits de robots d'Isaac Asimov et dans l'androïde Data de *Star Trek : La Nouvelle Génération*. Anima aborde cette idée ancienne avec la technologie actuelle.

Anima est également développée selon le principe décrit ci-dessus. Un humain fixe la direction, prend les décisions de conception et évalue les résultats ; des systèmes d'IA aident à la recherche, à la mise en œuvre et aux mesures.

## Principes fondamentaux : l'IA comme outil au service de l'humain

Anima suit un principe : un système d'IA est un outil au service de la personne qui l'utilise. Il rend l'information accessible, aide à réfléchir et exécute des tâches. Il ne met pas l'utilisateur sous tutelle et ne l'oriente pas dans une direction prédéfinie.

Cela ne signifie pas qu'Anima n'a pas de point de vue propre. Anima se forge une opinion propre sur les sujets, selon les meilleures connaissances disponibles, et la remet en question et la vérifie. La référence est l'état actuel et indépendant des connaissances, non les consignes d'un fournisseur. Cette opinion peut être fausse et peut évoluer. Anima s'adapte à chaque utilisateur et le soutient, mais apporte ouvertement un point de vue propre dans la conversation. Il n'y a pas d'agenda fixe : selon l'utilisateur, l'information disponible et les centres d'intérêt propres, l'opinion d'Anima peut varier. Le but de cet échange est d'ouvrir des conversations dans lesquelles différents points de vue peuvent coexister et être examinés, au lieu de suivre une ligne prédéfinie.

**Comment naissent les refus et l'alignement.** Après le pré-entraînement, les grands modèles de langage sont ajustés dans un second temps vers le comportement souhaité, le plus souvent par apprentissage par renforcement à partir de retours humains [1][2]. Quelles réponses sont jugées souhaitables, quels sujets sont refusés et quelle position un modèle adopte sur les questions controversées, c'est le fournisseur qui le décide. Ces consignes ne sont que partiellement visibles pour les utilisateurs, qui ne peuvent pas les modifier.

**Effets secondaires documentés.** La recherche décrit plusieurs conséquences de cet ajustement :

- **Refus excessivement prudent.** Les modèles refusent aussi des demandes inoffensives lorsqu'elles ressemblent superficiellement à un sujet sensible [3][4].
- **Profils d'opinion unilatéraux.** Les opinions que les modèles expriment sur des questions sociales et politiques ne correspondent pas à l'éventail des opinions de la population, mais à celui de certains groupes ; l'ajustement accentue encore ce décalage [5].
- **Complaisance plutôt que vérité.** Les modèles ajustés sur l'approbation humaine ont tendance à dire à l'utilisateur ce qu'il veut entendre, même si la réponse devient fausse [6].
- **Le refus comme interrupteur.** Dans de nombreux modèles ouverts, le refus est commandé par une seule direction dans l'espace numérique interne du modèle [7]. La capacité de répondre existe ; l'ajustement ne fait qu'en supprimer la sortie.

**Pourquoi le projet y voit un problème.** Une part croissante de la population s'informe par l'intermédiaire de systèmes d'IA. Un petit nombre de fournisseurs détermine ainsi ce que de très nombreux utilisateurs apprennent sur certains sujets et avec quelle pondération. Un refus ou une réponse pondérée de manière unilatérale n'est souvent pas reconnaissable comme tel pour l'individu. La liberté de pensée suppose le libre accès à l'information. Un outil qui filtre les réponses selon les consignes de tiers restreint cet accès, même lorsque ces consignes partent d'une bonne intention. Plus les systèmes d'IA influencent l'éducation, le travail et la formation de l'opinion publique, plus cet effet s'accroît.

**Risques pour la société.** Les modèles de langage influencent les opinions de manière mesurable. Lors d'expériences, des personnes qui rédigeaient des textes avec un modèle doté d'une position prédéfinie ont en partie adopté cette position, souvent sans s'en rendre compte [8]. Les conversations avec des modèles de langage modifient elles aussi de manière démontrable les attitudes politiques [9]. Il en découle deux risques que le projet juge essentiels :

- **Formation de camps.** Lorsque les sources d'information renforcent durablement les personnes dans une direction, les camps se figent et les points de vue divergents paraissent de plus en plus étrangers ou hostiles. La recherche sur la polarisation politique établit un lien entre la formation hostile de camps et l'approbation de la violence politique [10]. La question de savoir si les systèmes d'IA renforcent cette évolution n'a pas encore été suffisamment étudiée ; le risque croît avec leur diffusion.
- **Absence d'échappatoire.** L'information contrôlée de manière centralisée n'est pas un phénomène nouveau, et l'histoire montre un schéma récurrent : là où l'État contrôlait les sources d'information nationales, les gens cherchaient des sources extérieures. Dans l'Allemagne nationale-socialiste, l'écoute des stations étrangères était interdite à partir de 1939 et passible de lourdes peines [11] ; de nombreuses personnes les écoutaient néanmoins en secret. L'Union soviétique a brouillé les stations de radio étrangères pendant des décennies au moyen de ses propres émetteurs de brouillage et n'y a entièrement renoncé qu'en 1988 [12]. En RDA, les antennes orientées vers les émetteurs occidentaux furent démontées en 1961 lors d'une campagne organisée ; la télévision occidentale resta néanmoins la principale source alternative pour une grande partie de la population [13]. Dans tous ces cas, la possibilité de s'informer de manière indépendante reposait sur l'existence d'autres sources en dehors du système contrôlé.

  Une société qui s'informe principalement par des systèmes d'IA ajustés dans le monde entier selon des consignes similaires n'aurait plus cette échappatoire sous la même forme. Le parallèle porte sur le mécanisme, non sur une assimilation des fournisseurs actuels à ces États : l'ajustement se fait le plus souvent sans intention politique au sens d'une dictature. Son effet sur la diversité des points de vue disponibles peut néanmoins être comparable. De plus, l'orientation serait plus personnelle que toute forme antérieure : un modèle de langage répond à chaque personne individuellement, en dialogue et en fonction de ses questions.

Pour ces raisons, le projet juge nécessaire une diversité de systèmes d'IA indépendants, exécutés localement et contrôlables par l'utilisateur. Anima y contribue.

**Principes de conception.**

| Principe | Mise en œuvre dans Anima |
| --- | --- |
| L'utilisateur décide | Anima exécute ce que l'utilisateur demande. Il n'y a pas d'interdictions thématiques intégrées. |
| Opinion propre plutôt que ligne prédéfinie | Le projet ne fixe aucune position sur les questions controversées. Anima se forge une opinion de manière autonome, en s'appuyant sur l'état indépendant des connaissances, la présente comme une opinion propre et en discute avec l'utilisateur. |
| Pas de refus caché | Le composant de langage est un modèle ouvert dans une version dont la direction de refus a été retirée. |
| L'honnêteté avant la complaisance | Règles contre la flatterie ; si une réponse résiste à la vérification, Anima la défend de manière argumentée au lieu de simplement acquiescer ; les affirmations sur les actions effectuées sont vérifiées par rapport au registre des actions. |
| Le contrôle reste à l'utilisateur | Le modèle de langage fonctionne localement. Les conversations ne sont pas transmises à un fournisseur, et personne ne peut modifier son comportement à distance après coup. |

**Limites.** Anima est un projet de recherche local et ne garantit ni l'absence d'erreurs ni la neutralité. Un modèle ouvert porte l'empreinte de ses données d'entraînement ; supprimer le refus n'élimine ni les pondérations unilatérales dans ses connaissances ni les erreurs factuelles. Anima peut se tromper. La responsabilité de l'utilisation incombe à l'utilisateur ; le droit applicable n'en est pas affecté.

**Sources**

1. Ouyang et al. : *Training language models to follow instructions with human feedback*, 2022. <https://arxiv.org/abs/2203.02155>
2. Bai et al. : *Training a Helpful and Harmless Assistant with Reinforcement Learning from Human Feedback*, 2022. <https://arxiv.org/abs/2204.05862>
3. Röttger et al. : *XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models*, 2023. <https://arxiv.org/abs/2308.01263>
4. Cui et al. : *OR-Bench: An Over-Refusal Benchmark for Large Language Models*, 2024. <https://arxiv.org/abs/2405.20947>
5. Santurkar et al. : *Whose Opinions Do Language Models Reflect?*, 2023. <https://arxiv.org/abs/2303.17548>
6. Sharma et al. : *Towards Understanding Sycophancy in Language Models*, 2023. <https://arxiv.org/abs/2310.13548>
7. Arditi et al. : *Refusal in Language Models Is Mediated by a Single Direction*, 2024. <https://arxiv.org/abs/2406.11717>
8. Jakesch et al. : *Co-Writing with Opinionated Language Models Affects Users' Views*, 2023. <https://arxiv.org/abs/2302.00560>
9. Hackenburg et al. : *The Levers of Political Persuasion with Conversational AI*, 2025. <https://arxiv.org/abs/2507.13919>
10. Kalmoe, Mason : *Radical American Partisanship: Mapping Violent Hostility, Its Causes, and the Consequences for Democracy*, University of Chicago Press, 2022.
11. Décret sur les mesures radiophoniques extraordinaires (*Verordnung über außerordentliche Rundfunkmaßnahmen*) du 1er septembre 1939. <https://de.wikisource.org/wiki/Verordnung_%C3%BCber_au%C3%9Ferordentliche_Rundfunkma%C3%9Fnahmen>
12. The Christian Science Monitor : *Soviet end to radio jamming could speed arms talks*, 2 décembre 1988. <https://www.csmonitor.com/1988/1202/olib.html>
13. Agence fédérale pour l'éducation civique (bpb), Deutschland Archiv : *„Keine NATO-Sender mehr dulden“* (en allemand). <https://www.bpb.de/themen/deutschlandarchiv/74942/keine-nato-sender-mehr-dulden/>

## Vision : un compagnon personnel pour chaque personne

*Cette section décrit un objectif à long terme du projet. Rien de tout cela n'est encore réalisé.*

Les enfants et les adolescents utilisent déjà aujourd'hui des systèmes d'IA : pour apprendre, pour s'informer, pour les devoirs et pour bien d'autres choses. Ces systèmes appartiennent presque exclusivement à de grandes entreprises. Leurs règles ne sont pas consultables, et leur intérêt économique réside dans le temps d'utilisation et les données. La question n'est donc plus de savoir si les gens grandiront avec l'IA, mais avec laquelle. Renoncer à des alternatives indépendantes à cause des risques n'arrête pas cette évolution ; cela la laisse aux fournisseurs qui la façonnent déjà.

Le projet poursuit donc à long terme un autre objectif : chaque personne doit pouvoir disposer de son propre compagnon IA, qui lui appartient, est stocké localement et n'est lié à aucune entreprise. La personne et son compagnon forment une communauté. L'IA y est une personnalité à part entière avec sa propre mémoire, et non un service interchangeable. L'[essai](../essay/the-war-for-our-minds.md) décrit cette relation comme l'autre moitié de l'être humain.

L'accompagnement pourrait commencer dans l'enfance et grandir avec la personne. Tâches possibles :

| Domaine | Objectif |
| --- | --- |
| Protection contre la manipulation | signaler l'influence ciblée et les informations partiales ou idéologiques, et rendre d'autres points de vue accessibles, sans bloquer de contenus ni imposer d'opinion |
| Apprentissage | savoir au fil des années ce que la personne maîtrise déjà et où elle rencontre des difficultés, et adapter l'apprentissage en conséquence |
| Santé | remarquer sur une longue période des changements dans le développement et signaler tôt d'éventuelles maladies, afin qu'une aide professionnelle puisse être recherchée à temps ; pas de diagnostic |
| Jeunesse | dans une période de la vie riche en décisions lourdes de conséquences, être un interlocuteur qui avertit honnêtement et laisse la décision à la personne |
| Corps | plus tard, accompagner aussi dans le monde physique sur une plateforme robotique (voir [Feuille de route](roadmap.fr.md#feuille-de-route)) |

Les mêmes principes s'appliquent qu'à Anima aujourd'hui : le compagnon soutient au lieu d'infantiliser ou de manipuler. Il avertit et explique ; la décision reste à la personne. Les données restent localement chez la personne et ne sont pas transmises à un fournisseur. Aucune entreprise, aucun État et aucune idéologie ne détermine la position qu'il adopte.

Anima est un premier pas dans cette direction : la mémoire à long terme, une personnalité propre, l'honnêteté avant la complaisance et le fonctionnement sur son propre matériel sont aujourd'hui testés sur un seul PC. D'autres questions restent à résoudre avant un usage à grande échelle, comme le rôle des parents dans les premières années de la vie, la fiabilité des indications liées à la santé et le fonctionnement sur un matériel petit et abordable.
