# Livre de Hohpe et métamodèle EA : proposition d'intégration

> **Statut : brouillon de travail.** Ce document est une proposition soumise au groupe de travail. Il n'engage ni le groupe ni la communauté : aucune décision n'a été prise sur son contenu, et le [métamodèle](metamodele-ea.md) n'a pas été modifié au moment de sa rédaction.
>
> **Suite donnée.** Une sélection de cette proposition a été reportée dans le brouillon du [métamodèle](metamodele-ea.md) : le concept Vue, les hypothèses et le report d'une décision, le standard d'interface, la règle facilitée par un système, la cadence d'un système, le libre-service, la nature d'un indicateur et la valeur constatée d'un jalon. Le coût de sortie, le coût du délai, la remplaçabilité, le degré de certitude et les trois pistes de priorité 3 restent proposés ici. Ce report est un choix du rédacteur, pas une décision du groupe. Le reste du document décrit le métamodèle tel qu'il était avant, avec vingt-sept concepts et trente-cinq contrôles.

## Objectif

Confronter le [métamodèle d'architecture d'entreprise](metamodele-ea.md) au livre de Gregor Hohpe, *The Software Architect Elevator*, et dire ce que cette lecture conduit à ajouter, à compléter ou à laisser tel quel.

Hohpe a été architecte en chef de l'assureur Allianz et a passé sept ans chez Google. Son livre parle peu de modèles et beaucoup de décisions, de standards et de gouvernance. Il en sort un concept nouveau, la Vue, et des retouches sur une douzaine de définitions.

## Étapes

- [x] Lire le livre et relever ses concepts
- [x] Confronter chaque concept au métamodèle et aux deux propositions en attente ([pratiques](integration-pratiques.md), [Kotusev](integration-kotusev.md))
- [x] Rédiger une proposition d'intégration (ce document)
- [ ] Relire la proposition en groupe (À confirmer)
- [ ] Trancher les [questions pour le groupe](#questions-pour-le-groupe)
- [ ] Reporter les changements retenus dans [metamodele-ea.md](metamodele-ea.md) et dans son diagramme

## Sources et méthode

**Le livre.** Gregor Hohpe, *The Software Architect Elevator: Redefining the Architect's Role in the Digital Enterprise*, O'Reilly Media, 2020. Il compte quarante et un chapitres en cinq parties : les architectes, l'architecture, la communication, les organisations, la transformation. Les renvois ci-dessous donnent le chapitre.

**La méthode.** Le texte a été lu en entier, en trois tranches, avec l'aide d'un assistant IA. Chaque tranche a été confrontée au métamodèle et aux propositions déjà en attente. Les citations reprises ici ont été vérifiées dans le texte.

**Les limites.** Les figures n'ont pas été lues. Le livre procède par anecdotes et par métaphores : il ne donne presque jamais de liste de valeurs. Les énumérations proposées plus bas sont donc souvent une mise en forme du relecteur, signalée à chaque fois. C'est la lecture d'un seul relecteur, et le groupe y trouvera sans doute des contresens.

Chaque élément reçoit le même statut que dans les deux autres propositions : **couvert**, **partiel**, **absent** ou **hors périmètre**.

## Ce que la lecture fait ressortir

**Une décision repose sur des hypothèses que personne n'écrit.** Le chapitre 7 y voit la cause de bien des erreurs : *« Unstated assumptions can be the root of much evil if the environment has changed since the assumptions were made. »* Le métamodèle demande le contexte, les alternatives et les conséquences d'une décision. Il ne demande pas ce qui doit rester vrai pour qu'elle tienne.

**Les standards qui comptent sont ceux d'interface.** Le chapitre 15 oppose deux sortes de standards. Un standard de produit (telle base de données, tel serveur d'applications) réduit la diversité et restreint les équipes. Un standard d'interface (HTTP, un format de message) dit comment les pièces s'assemblent et leur laisse le choix du reste. Hohpe juge les seconds bien plus utiles. Le catalogue des technologies du métamodèle ne contient que des produits.

**On gouverne mieux par l'infrastructure que par décret.** Le chapitre 32 décrit Google : chacun choisissait son éditeur de code, mais il n'existait *« basically only one way to deploy software to the production infrastructure »*. La règle n'avait pas besoin d'être écrite. Dans le métamodèle, une règle est facilitée par un pattern ou une pratique. Elle ne peut pas l'être par un système.

**Le rythme de changement est un critère d'architecture.** Le chapitre 3 en fait sa thèse : ce qui change vite et ce qui change lentement ne se construisent pas de la même façon, et une dépendance entre les deux aligne le plus rapide sur le plus lent. Le métamodèle ne dit rien de la cadence d'un système.

**Un modèle sert à répondre à une question.** *« For a model to be useful, it needs to help you answer a question or make a better decision »* (chapitre 21). Kotusev écrivait la même chose des artefacts. Le métamodèle nomme des vues (le radar, le registre de la dette, le rayon d'impact) sans dire pour qui ni pour quoi.

**Une plateforme se reconnaît au libre-service.** Les chapitres 15 et 29 y reviennent : une couche basse qu'on obtient par un portail ou une API, sans ticket. Le métamodèle déduit une plateforme du nombre de ses consommateurs, et ignore la manière dont ils y accèdent.

**Une bonne partie est déjà là.** Le livre recommande l'enregistrement de décision d'architecture, cite la fonction de fitness, et distingue le cœur de métier de ce qui ne différencie pas. Ses standards qui *« just exist on paper »* sont les règles `must` sans pattern ni pratique que le métamodèle signale déjà.

Une surprise : le chapitre 23 contient une section intitulée « The Metamodel ». Elle ne traite pas d'un métamodèle d'entreprise. Elle désigne les relations qu'un diagramme porte sans le dire, la contenance et la proximité, quand il n'a pas de traits.

## Lecture partie par partie

### Les architectes et les décisions (chapitres 1 à 9)

| Élément du livre | Statut | Dans le métamodèle |
|---|---|---|
| Enregistrement de décision, avec sa justification (ch. 7, 8) | couvert | [Décision](metamodele-ea.md#décision) |
| Hypothèses d'une décision (ch. 7) | absent | le contexte, qui ne les isole pas |
| Toute décision qui compte a un inconvénient (ch. 8) | partiel | les arguments pour et contre de chaque alternative ; aucun contrôle |
| Les principes guident les décisions (introduction de la partie II) | partiel | une décision « établit » un principe ; elle ne peut pas en « appliquer » un |
| Options : différer, payer pour garder un choix ouvert (ch. 9) | partiel | la réversibilité à deux valeurs ; le report est traité comme un retard |
| Rythme de changement (ch. 3) | absent | rien |
| Modèle opératoire de l'entreprise (ch. 4) | absent | proposé dans la [lecture de Kotusev](integration-kotusev.md#deux-pistes-à-discuter) |
| Biais cognitifs, calcul de risque (ch. 6) | hors périmètre | discipline personnelle de décision |
| Rôles et carrière de l'architecte (ch. 1, 2, 5) | hors périmètre | le métamodèle exclut les personnes |

### L'architecture (chapitres 10 à 17)

| Élément du livre | Statut | Dans le métamodèle |
|---|---|---|
| Système *legacy* (ch. 12) | partiel | déductible : technologie `hold` et capacité encore réalisée |
| Obsolescence planifiée : un système facile à remplacer (ch. 12) | absent | rien |
| Montées de version en cascade (ch. 12) | absent | aucune relation entre technologies, hors « remplacée par » |
| Standards de produit (ch. 15) | couvert | [Technologie](metamodele-ea.md#technologie) et ses anneaux |
| Standards d'interface (ch. 15) | absent | rien |
| Plateforme et libre-service (ch. 15) | partiel | la plateforme déduite ; rien sur le mode d'accès |
| Carte du monde des éditeurs, frontières (ch. 16) | partiel | la catégorie libre d'une technologie |
| Corrélation, reprise, compensation entre systèmes (ch. 17) | hors périmètre | des entrées du catalogue de [patterns](metamodele-ea.md#pattern) |
| Modèle de données canonique (ch. 17) | hors périmètre | il heurte le contexte borné |
| Code contre configuration (ch. 11) | hors périmètre | au mieux une pratique |

### La communication (chapitres 18 à 25)

| Élément du livre | Statut | Dans le métamodèle |
|---|---|---|
| Un modèle répond à une question (ch. 21) | absent | les vues n'ont ni question ni public |
| Un niveau d'abstraction par diagramme (ch. 22) | partiel | les portées entreprise et contexte borné |
| Degré de certitude d'un élément dessiné (ch. 22) | absent | la provenance `déclaré` ou `extrait` ne le dit pas |
| Métaphore du système (ch. 24) | hors périmètre | la description libre d'un système suffit |
| Rédaction, diagrammes, présentations (ch. 18 à 22) | hors périmètre | conseils de forme |

### Les organisations et la transformation (chapitres 26 à 41)

| Élément du livre | Statut | Dans le métamodèle |
|---|---|---|
| Gouvernance par décret (ch. 32) | couvert | une fonction de fitness `manuel` et `détectif` |
| Gouvernance par l'infrastructure (ch. 32) | absent | une règle n'est pas facilitée par un système |
| Gouvernance à l'exécution (ch. 32) | couvert | une fonction de fitness de cible `exécution` |
| Standard qui n'existe que sur le papier (ch. 32) | partiel | exigé pour un pattern `éprouvé`, pas pour une technologie `adopt` |
| Une équipe autonome répond d'un objectif (ch. 27) | partiel | une équipe peut être propriétaire d'un objectif ; rien ne l'exige |
| Mesure de substitution (ch. 27) | absent | [Indicateur](metamodele-ea.md#indicateur) ne distingue pas |
| Composant « réutilisable » que personne n'utilise (ch. 28) | partiel | la plateforme déduite demande deux consommateurs ; aucun constat sinon |
| Coût du délai (ch. 35) | absent | [Écart](metamodele-ea.md#écart) porte un impact et un effort |
| Temps d'attente dans une chaîne (ch. 39) | absent | aucun indicateur ne mesure une chaîne de valeur |
| Croyances, conduite du changement, étapes de transformation (ch. 26, 33, 34) | hors périmètre | posture et management |

## Proposition

Le métamodèle passerait de vingt-sept à vingt-huit concepts. Les changements sont classés par priorité.

| Priorité | Changement | Concept touché | Chapitres |
|---|---|---|---|
| 1 | [Hypothèses, inconvénient, report](#décision--ce-qui-change) | Décision | 7, 8, 9 |
| 1 | [Standards d'interface](#technologie--ce-qui-change) | Technologie | 15, 32 |
| 1 | Une règle [facilitée par un système](#règle--ce-qui-change) | Règle | 32 |
| 1 | Un nouveau concept : la [Vue](#vue) | Vue | 21, 22 |
| 2 | [Cadence et remplaçabilité](#système--ce-qui-change) | Système | 3, 12 |
| 2 | Le [libre-service](#plateforme--ce-qui-change) | API, plateforme déduite | 15, 28, 29 |
| 2 | [Mesure directe ou de substitution](#indicateur--ce-qui-change) | Indicateur | 27, 39 |
| 2 | [Valeur constatée, coût du délai, certitude](#jalon-écart-et-plateau--ce-qui-change) | Jalon, Écart, Plateau | 22, 27, 35 |
| 3 | [Trois pistes](#trois-pistes-à-discuter) | Pratique, Principe, Technologie | 12, 32, 41 |

La priorité 1 comble ce que le livre place au centre et que le métamodèle n'a pas. La priorité 2 complète des définitions. La priorité 3 rassemble ce qui est fondé mais coûte plus qu'il ne rapporte pour l'instant.

### Paquetage Gouvernance

#### Décision : ce qui change

- **hypothèses** : ce qui doit rester vrai pour que la décision tienne. Elles se distinguent du contexte, qui décrit la situation au moment du choix. Une hypothèse qui tombe remet la décision en revue, comme une date de dernière revue dépassée.
- relation 0..n **« applique »** des principes. Le livre demande des principes *« consistently applied to architectural decisions »*. Aujourd'hui une décision ne peut qu'établir un principe.
- **coût de sortie** de l'option retenue : ce qu'il en coûterait de revenir en arrière. Le chapitre 9 lit l'architecture comme une vente d'options. L'option a un prix payé tout de suite, souvent en complexité, et un prix d'exercice payé plus tard. La réversibilité à deux valeurs reste ; le coût de sortie lui donne un contenu. Le nom est une traduction du relecteur.
- un statut **`différée`**, avec la date « à décider avant le » que propose la [lecture des pratiques](integration-pratiques.md#décision--ce-qui-change). Hohpe défend le report délibéré : *« The more uncertain about the future I am, the more value I derive from deferring a decision. »* Le métamodèle signale toute décision restée `proposée` trop longtemps. Avec ce statut, une décision reportée en connaissance de cause n'est plus confondue avec une décision que personne ne tranche.

Deux précisions sur les alternatives :

- l'option retenue énonce au moins un inconvénient. *« All meaningful decisions have downsides »* (chapitre 8) ;
- l'alternative du statu quo, que le métamodèle exige déjà dans certains cas, énonce ce que coûte le fait de ne rien changer. Le chapitre 29 observe que ce coût est perçu comme faible parce que personne ne le mesure.

#### Technologie : ce qui change

Une quatrième **nature**, `interface` : un protocole, un format ou une spécification auxquels des éléments se conforment, sans que rien ne « tourne » (HTTP, un format d'événement, une description d'API). Les trois natures actuelles (`composant`, `bibliothèque`, `runtime`) désignent toutes un produit.

- relation 0..n **« suit »**, d'une API ou d'un schéma vers une technologie de nature `interface`. Cette relation est une inférence du relecteur : le livre décrit le standard, pas la manière de le rattacher.

Un standard d'interface passe par les mêmes anneaux qu'un produit, et ses critères de succès parlent de compatibilité plutôt que d'économie d'échelle.

Le chapitre 32 ajoute une préférence : standardiser *« connecting elements, such as monitoring or source control »* plutôt que les extrémités, comme les postes de travail. La proposition n'en fait pas un attribut. La catégorie d'une technologie le dit déjà.

La **catégorie**, justement, mérite mieux qu'un libellé libre. Le chapitre 16 compare le paysage des produits à une carte du monde, dont chaque éditeur place le centre chez lui. L'architecte doit tracer ses propres frontières avant de choisir : *« Where to place the "borders" in your map is a key aspect of doing architecture in the enterprise. »* La [lecture de Kotusev](integration-kotusev.md#technologie--ce-qui-change) propose déjà de relier une technologie aux capacités `technique` qu'elle remplit. L'arbre de ces capacités peut servir de carte.

Hohpe y apporte une nuance. Un même produit remplit plusieurs fonctions selon son usage : une base de données sert de cache, de file ou de registre. La relation « remplit » est donc multiple.

#### Règle : ce qui change

- relation 0..n **« facilitée par »** des systèmes ou des capacités `technique`, en plus des patterns et des pratiques. Une chaîne de livraison unique qui refuse un conteneur non conforme facilite la règle mieux qu'un document.

Le contrôle « chaque règle `must` est facilitée par au moins un pattern `éprouvé` ou une pratique `adopt` » accepterait alors un système.

Le **mode d'application** d'une règle se déduit ensuite du modèle, sans attribut nouveau :

| Mode | Dans le livre | Se lit dans le modèle |
|---|---|---|
| par décret | une « police » vérifie la conformité après coup | seules des fonctions de fitness `manuel` et `détectif` vérifient la règle |
| par l'infrastructure | une seule façon de livrer | la règle est facilitée par un système |
| à l'exécution | des testeurs automatiques éprouvent la production | une fonction de fitness de cible `exécution` |
| par anticipation | le guide et l'implémentation de référence existent avant la demande | un pattern `éprouvé` facilite la règle avant son premier constat |

Le livre présente ces modes comme des titres de section. Les lire comme une échelle est une interprétation. Un cinquième mode, la gouvernance « par la nécessité », décrit une convergence spontanée et ne laisse rien dans un modèle.

### Paquetage Système

#### Système : ce qui change

- **cadence** : le rythme auquel le système est censé changer, exprimé comme une période de livraison (chaque semaine, chaque semestre). Le livre ne donne aucune échelle. Il met en garde contre un classement en deux vitesses : la séparation entre systèmes d'engagement et systèmes d'enregistrement est *« artificial »*.
- **remplaçabilité** : ses données s'exportent-elles dans un format défini, et sa logique métier peut-elle en être extraite ? Le chapitre 12 regrette que ces deux questions manquent aux grilles de choix d'un produit. L'attribut complète la disposition proposée dans la [lecture de Kotusev](integration-kotusev.md#système--ce-qui-change) : un système `retirer` et peu remplaçable est le plus coûteux à éteindre.

Le système *legacy* devient une notion déduite, comme la plateforme. Le livre le définit par une technologie dépassée et une fonction métier encore assurée. Dans le modèle : un système dont une technologie est `hold`, ou a passé sa fin de support, et qui réalise encore un contexte borné ou une capacité du plateau cible.

#### Plateforme : ce qui change

Un **mode d'obtention** sur l'[API](metamodele-ea.md#api) : `libre-service` (par un portail ou un appel, sans intervention humaine) ou `sur demande` (par un ticket ou un échange). Le chapitre 15 en fait la première différence entre une plateforme et une simple couche technique.

La plateforme déduite du métamodèle gagnerait ce critère : ses API de visibilité `entreprise` sont en `libre-service`. Un système d'une équipe `platform` qui ne s'obtient que sur demande est une couche.

### Paquetage Stratégie

#### Indicateur : ce qui change

- **nature** : `direct` (il mesure le résultat voulu) ou `substitut` (il mesure ce qui se compte facilement et s'en approche). Le chapitre 27 décrit les *proxy metrics* comme *« things that are easily measured but don't quite reflect reality »*.
- relation 0..n **« mesure »** des chaînes de valeur. Le chapitre 39 propose deux mesures : le délai de bout en bout, et la part de ce délai passée à attendre.

### Paquetage Transformation

#### Jalon, Écart et Plateau : ce qui change

- **Jalon** : la **valeur constatée** de l'indicateur à la date du jalon, à côté de la valeur attendue. Hohpe appelle *effects gap* l'écart entre ce qu'on attend d'une action et ce qui arrive. C'est la troisième source à le demander, après le tableau de suivi des fonctions de fitness et la revue des bénéfices de Kotusev.
- **Écart** : un **coût du délai**, noté de 1 à 5 comme l'impact et l'effort. Le chapitre 35 note que ce coût *« can be higher than the cost of development, but it's often ignored »*. La notation sur cinq points est un choix du relecteur.
- **Plateau** : un **degré de certitude** par membre déclaré, `esquisse` ou `arrêté`. Le chapitre 22 recommande de montrer ce qui n'est qu'une base de discussion, pour distinguer les décisions prises de celles qui *« simply happened »*.

### Un nouveau concept

#### Vue

Une sélection d'éléments du modèle, montrée à un public pour répondre à une question. Le radar technologique, le registre de la dette et le rayon d'impact sont des vues. Le métamodèle les décrit dans le texte de ses paquetages ; les deux autres propositions en ajoutent neuf.

Une vue a :

- **question** : ce à quoi elle répond (« Sur quelles capacités investir l'an prochain ? »).
- **public** : qui la lit (la direction métier, les équipes, les architectes).
- **contenu** : les types d'éléments et de relations qu'elle montre. Hohpe s'en tient à *« two or at most three »* types de relations par diagramme.
- **niveau** : une vue reste à un seul niveau d'abstraction.

Relations :

- 1..n « montre » des types d'éléments
- 0..1 « a pour propriétaire » une équipe (via une responsabilité)

La vue devient un concept parce que les deux livres arrivent à la même conclusion par des chemins différents. Kotusev constate que les artefacts sans usage précis finissent en paperasse. Hohpe écrit que *« completeness shouldn't be your architecture diagrams' primary goal »*. Le métamodèle vise un référentiel complet ; les vues sont l'endroit où l'on choisit ce qu'on montre.

### Trois pistes à discuter

**Une pratique en requiert une autre.** Le chapitre 41 prévient qu'on ne copie pas une pratique isolée : *« A single code repository requires a world-class build system »*. Une relation « requiert », d'une pratique vers une pratique ou une technologie, dirait qu'un anneau `adopt` suppose autre chose. Elle rejoint les contextes favorable et défavorable de la proposition sur les pratiques.

**Un principe découle de la stratégie.** Le livre veut des principes dérivés d'une *« declared architecture strategy »*. Relier un principe aux objectifs stratégiques qu'il soutient permettrait la vue que Hohpe appelle cohésion verticale : de l'objectif au principe, à la décision, à l'élément. Le livre parle d'une stratégie d'architecture, pas des objectifs de l'entreprise ; le rapprochement est une inférence.

**Une technologie en requiert une autre.** Le chapitre 12 décrit des montées de version bloquées en cascade. Une relation « requiert » entre technologies, avec une version, rendrait ce blocage visible. Elle demande des versions dans le catalogue, que le métamodèle n'a pas.

## Vues et contrôles ajoutés

Deux vues calculées :

| Vue | Question | Chapitre |
|---|---|---|
| Cohésion verticale | Quelles décisions et quels éléments portent cet objectif ? | introduction de la partie II |
| Interactions réelles | Les équipes qui travaillent ensemble sont-elles celles que le modèle déclare ? | introduction de la partie IV |

La seconde suppose le concept Interaction de la proposition sur les pratiques. Hohpe suggère d'extraire la collaboration réelle des revues de code.

Contrôles candidats, à ajouter à la [liste existante](metamodele-ea.md#contrôles-rendus-possibles) :

| Contrôle | Paquetages |
|---|---|
| L'option retenue par une décision énonce au moins un inconvénient | Gouvernance |
| Une décision `sens unique` énonce ses hypothèses et son coût de sortie | Gouvernance |
| Une décision `différée` porte une date ; passé cette date, elle est un constat (complète « aucune décision ne reste `proposée` ») | Gouvernance |
| L'alternative du statu quo énonce son coût | Gouvernance |
| Chaque technologie `adopt` est utilisée par au moins un conteneur, ou suivie par au moins une API ou un schéma | Gouvernance, Système, Données |
| Le propriétaire d'une technologie `adopt` détient au moins un conteneur qui l'utilise (`should`) | Organisation, Gouvernance |
| Chaque capacité `technique` feuille est remplie par au moins une technologie `adopt` | Stratégie, Gouvernance |
| Un système d'une équipe `platform` dont les API `entreprise` n'ont aucun consommateur est un constat | Système, Organisation |
| Les API `entreprise` d'une plateforme sont en `libre-service` (`should`) | Système |
| Le `propriétaire` d'un système détenu par une équipe `stream-aligned` en est aussi l'`exploitant` (`should`) | Organisation, Système |
| Chaque équipe `stream-aligned` est propriétaire d'au moins un objectif ou un indicateur (`should`) | Organisation, Stratégie |
| Une dépendance `critique` d'un système vers un système de cadence plus lente est un constat | Système |
| *Déduction :* les systèmes *legacy*, c'est-à-dire ceux dont une technologie est `hold` ou hors support et qui réalisent encore un contexte borné ou une capacité du plateau cible | Système, Gouvernance, Transformation |
| *Déduction :* le mode d'application de chaque règle | Gouvernance |
| *Rapport :* les objectifs mesurés seulement par des indicateurs `substitut` | Stratégie |
| Chaque vue énonce sa question et son public | Vue |

Trois contrôles viennent d'un même reproche du livre : celui qui fixe un standard ne l'utilise pas et n'en subit pas les effets. Hohpe y voit l'origine des standards qui n'existent que dans des présentations.

## Ce que trois lectures ont en commun

Les fiches du toolkit, Kotusev et Hohpe se recoupent sur cinq points. Le groupe peut y voir les changements les mieux fondés.

| Point | Pratiques | Kotusev | Hohpe |
|---|---|---|---|
| La valeur mesurée à côté de la valeur attendue | tableau de suivi des fonctions de fitness | revue des bénéfices | *effects gap* |
| Une vue a un public et un usage | | thèse du livre | chapitre 21 |
| Une taxonomie des fonctions techniques | | modèle de référence technologique | carte du monde |
| Le contexte où une solution vaut | contextes d'une pratique | applicabilité d'un pattern | *fit for purpose* |
| Le modèle opératoire de l'entreprise | | chapitre 5 | chapitre 4 |

## Exemple : Lendwell, suite

L'exemple prolonge celui du [métamodèle](metamodele-ea.md#exemple--lendwell-un-prêteur-fictif) et celui de la [lecture de Kotusev](integration-kotusev.md#exemple--lendwell-suite). Lendwell est fictif, et tout ce qui suit l'est aussi.

| Élément | Contenu |
|---|---|
| ADR-031 « Garder l'appel synchrone vers *ScoringHistorique* jusqu'à son retrait » | hypothèse : *ScoringHistorique* est éteint au 30/06/2027 ; inconvénient de l'option retenue : REG-007 reste violée jusque-là ; coût de sortie : faible, l'adaptateur événementiel peut encore être posé |
| Technologie *CloudEvents* | nature `interface`, messagerie, `adopt` ; critère : tout événement échangé entre deux contextes suit ce format ; suivie par le canal *ÉvénementsDécision* |
| Système *MoteurDeDécision* | cadence : chaque semaine |
| Système *ScoringHistorique* | cadence : chaque semestre ; remplaçabilité : données exportables, règles de scoring enfouies dans le code ; *legacy* par déduction, puisqu'il utilise IBM MQ (`hold`) |
| Dépendance *MoteurDeDécision* → *ScoringHistorique* | un système hebdomadaire attend un système semestriel ; constat si la dépendance est `critique` |
| API de *HubNotifications* | visibilité `entreprise`, `libre-service` |
| REG-007 | mode d'application déduit : par anticipation, puisque PAT-003 (`éprouvé`, forme `gabarit`) la facilite |
| REG-009 | facilitée par la pratique PRA-003 ; aucune fonction de fitness dans l'exemple, donc aucun mode d'application : rien ne la vérifie encore |
| Indicateur *DélaiDeDécision* | nature `direct` : il mesure le résultat que vise l'objectif |
| Jalon « Règles de scoring migrées » | valeur attendue : 65 % ; valeur constatée : à relever le 31/03/2027 |
| Écart « Consolidation du scoring » | impact 4, effort 3, coût du délai 4 : chaque mois de retard prolonge DER-004 |
| Vue « Carte des capacités colorée » | question : sur quelles capacités investir en 2027 ? ; public : la direction métier ; montre les capacités, les objectifs et les initiatives |

L'hypothèse d'ADR-031 montre l'intérêt du changement. Si INIT-012 glisse, l'hypothèse tombe. La décision revient en revue avec la dérogation qu'elle accorde, sans attendre que l'échéance de DER-004 soit dépassée.

## Ce que la proposition laisse dehors

- **Les architectes eux-mêmes** : leurs rôles, leur carrière, l'ascenseur entre la direction et la salle des machines. Le métamodèle exclut les personnes.
- **Les biais de décision** et le calcul du risque (chapitre 6). Ils concernent celui qui décide, pas la trace qu'il laisse.
- **Toute la partie Communication** : écrire pour des lecteurs pressés, dessiner, présenter. Seule la question de la vue en est retenue.
- **Les stratégies d'erreur entre systèmes** (abandon, reprise, compensation). Ce sont des patterns à inscrire au catalogue, pas des attributs d'une dépendance.
- **Le modèle de données canonique**, pour la raison donnée dans la lecture de Kotusev.
- **La métaphore d'un système**, que sa description libre peut porter.
- **Les croyances d'une organisation, les étapes d'une transformation et la théorie des files d'attente.** Elles relèvent du management.
- **Le standard de connexion ou d'extrémité**, que la catégorie d'une technologie suffit à dire.

## Ce que le livre conteste

Cinq thèses du livre vont contre des choix du métamodèle.

**Une liste de boîtes ne fait pas une architecture.** Hohpe vise nommément les cartes de capacités : *« Wrapping text in boxes doesn't constitute architecture »* (chapitre 23). Ce qui compte, ce sont les traits. La carte du métamodèle y échappe par ses relations : une capacité est réalisée par des sous-domaines, et elle est l'étape d'une chaîne de valeur. Son arbre de décomposition, seul, tomberait sous la critique.

**La structure ne dit pas le comportement.** *« Systems documentation, especially in IT, tends to depict the static structure but rarely the behavior of the system »* (chapitre 10). Le métamodèle écarte les processus et les séquences. Les dépendances avec leur criticité, et le rayon d'impact qu'on en tire, sont sa seule réponse.

**Décider loin de ceux qui subissent.** Le métamodèle fait remonter une décision vers l'ancêtre commun des propriétaires, jusqu'à un comité. Hohpe décrit l'inverse comme la force des organisations rapides : les décisions y sont *« pushed down to the level of the people actually most familiar with the problem »* (chapitre 28). Il reproche aux équipes d'architecture d'entreprise de fixer une direction *« without being responsible for the consequences »* (chapitre 27).

**Plus de contrôle nourrit le contournement.** *« You can't eliminate black markets with more control and governance »* (chapitre 29). Une règle souvent levée par dérogation est peut-être mal posée. La lecture de Kotusev propose déjà le rapport des dérogations par règle.

**Le formalisme a un coût.** *« No, you don't need a Meta-Object Facility and correctness-proven semantics, but you need to have an idea what element or relationship you are depicting how »* (chapitre 22). Hohpe ne rejette pas la rigueur. Il la veut à la mesure de l'usage, ce qui pèse sur la [piste de l'ontologie](metamodele-ea.md#vers-une-ontologie).

## Ce qui changerait dans le métamodèle

Si le groupe retenait les priorités 1 et 2 :

- le total passerait à vingt-huit concepts, avec la Vue, à ranger dans un paquetage existant ou à part ;
- les sections Décision, Technologie, Règle, Système, API, Indicateur, Jalon, Écart et Plateau seraient retouchées ;
- la plateforme et le système *legacy* seraient deux notions déduites, et le mode d'application d'une règle une troisième ;
- un contrôle serait complété et une quinzaine ajoutés ;
- le radar, le registre de la dette et le rayon d'impact seraient décrits comme des vues, avec leur question et leur public ;
- le paragraphe des emprunts citerait le livre.

## Questions pour le groupe

1. **La Vue est-elle un concept ?** L'alternative est de garder les vues dans le texte et de leur ajouter une question et un public. Le concept permet un contrôle et un propriétaire. Il ajoute un élément à tenir à jour.
2. **Où ranger la Vue ?** Dans Gouvernance, ou dans un paquetage à part ?
3. **Hypothèse : attribut ou concept ?** La proposition en fait une liste sur la décision. Un concept permettrait de retrouver toutes les décisions qui reposent sur la même hypothèse quand elle tombe.
4. **Le standard d'interface.** Une nature de Technologie, comme proposé, ou un concept distinct ? Et comment une API déclare-t-elle le standard qu'elle suit sans que le modèle détaillé référence cette couche ? La question rejoint la question 8 du métamodèle.
5. **La cadence d'un système.** Une période libre, ou une échelle fixée par l'entreprise ? Et faut-il la porter par le système ou par le contexte borné ?
6. **Décider en haut ou en bas.** La règle d'escalade du métamodèle doit-elle exiger que les propriétaires des éléments touchés soient consultés pour toute décision de portée `entité` ou `entreprise` ?
7. **Le mode d'application déduit.** La lecture du chapitre 32 comme une échelle à quatre degrés est-elle juste, et utile ?
8. **Le comportement.** Hohpe et Kotusev s'accordent pour tenir les processus hors du niveau entreprise. Hohpe regrette pourtant les modèles sans comportement. Les dépendances et leur criticité suffisent-elles ?
9. **Trop de propositions.** Les trois lectures ajoutent une dizaine de concepts et une cinquantaine de contrôles. Faut-il les fusionner en une seule liste classée avant la relecture en groupe ?
