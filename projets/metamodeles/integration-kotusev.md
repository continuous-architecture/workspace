# Livre de Kotusev et métamodèle EA : proposition d'intégration

> **Statut : brouillon de travail.** Ce document est une proposition soumise au groupe de travail. Il n'engage ni le groupe ni la communauté : aucune décision n'a été prise sur son contenu, et le [métamodèle](metamodele-ea.md) n'a pas été modifié au moment de sa rédaction.
>
> **Suite donnée.** Une sélection de cette proposition a été reportée dans le brouillon du [métamodèle](metamodele-ea.md) : les changements de priorité 1 et 2. Les deux pistes de priorité 3 (modèle opérationnel, nature d'une décision) et le type d'amélioration d'une capacité restent proposés ici. Ce report est un choix du rédacteur, pas une décision du groupe. Le reste du document décrit le métamodèle tel qu'il était avant, avec vingt-sept concepts et trente-cinq contrôles.

## Objectif

Confronter le [métamodèle d'architecture d'entreprise](metamodele-ea.md) au livre de Svyatoslav Kotusev, *The Practice of Enterprise Architecture*, et dire ce que cette lecture conduit à ajouter, à changer ou à laisser tel quel.

Le livre décrit ce que font les organisations dont la pratique d'architecture fonctionne. Il sert donc de test : le métamodèle sait-il porter ce que ces organisations écrivent, décident et suivent ? La réponse tient en trois changements prioritaires, une dizaine de retouches et aucun concept nouveau.

## Étapes

- [x] Lire le livre et relever ses concepts
- [x] Confronter chaque concept au métamodèle et à la [proposition d'intégration des pratiques](integration-pratiques.md)
- [x] Rédiger une proposition d'intégration (ce document)
- [ ] Relire la proposition en groupe (À confirmer)
- [ ] Trancher les [questions pour le groupe](#questions-pour-le-groupe)
- [ ] Reporter les changements retenus dans [metamodele-ea.md](metamodele-ea.md) et dans son diagramme

## Sources et méthode

**Le livre.** Svyatoslav Kotusev, *The Practice of Enterprise Architecture: A Modern Approach to Business and IT Alignment*, SK Publishing, Melbourne. L'exemplaire lu porte un copyright de 2018. Il compte dix-neuf chapitres et une annexe historique. Les renvois ci-dessous donnent le chapitre, pas la page.

**La méthode.** Le texte a été lu en entier, en cinq tranches, avec l'aide d'un assistant IA. Chaque tranche a été confrontée au métamodèle et à la proposition d'intégration des pratiques. Les citations reprises ici ont été vérifiées dans le texte, par sondage pour le reste du relevé.

**Les limites.** La lecture s'est faite sur le texte extrait du fichier. Les figures n'ont pas été lues, et plusieurs tableaux de synthèse non plus (les types d'initiatives du chapitre 7, les tableaux récapitulatifs du chapitre 8). Ce que ces tableaux ajoutent au texte reste à vérifier sur le livre. C'est la lecture d'un seul relecteur : le groupe y trouvera sans doute des contresens.

Chaque élément du livre reçoit le même statut que dans la proposition sur les pratiques : **couvert**, **partiel**, **absent** ou **hors périmètre**.

**Le vocabulaire du livre.** Kotusev appelle *artefact* un document d'architecture. Il en distingue six types, qu'il nomme CSVLOD (chapitres 4 et 8) :

| Type | Ce qu'il décrit | Côté | Exemples |
|---|---|---|---|
| *Considerations* | des règles | métier | principes, politiques |
| *Standards* | des règles | SI | modèle de référence technologique, *guidelines*, patterns |
| *Visions* | des structures | métier | carte des capacités, feuille de route |
| *Landscapes* | des structures | SI | diagrammes du paysage, inventaires |
| *Outlines* | des changements | métier | vue d'ensemble d'une solution, comparaison d'options |
| *Designs* | des changements | SI | conception détaillée d'une solution |

Il classe aussi chaque artefact en **décision** ou en **fait** (chapitre 2). Un fait décrit l'état actuel, un architecte peut l'écrire seul et personne n'a besoin de l'approuver. Une décision porte sur le futur, s'élabore à plusieurs et s'approuve.

## Ce que la lecture fait ressortir

**Le livre décrit des documents, le métamodèle décrit des concepts.** Un artefact du livre est un document qu'un public précis utilise pour prendre une décision précise. Un concept du métamodèle est un élément nommé, relié à d'autres. La plupart des artefacts du livre se lisent donc comme des *vues* calculées sur des concepts qui existent déjà. C'est pourquoi la proposition n'ajoute aucun concept.

**Trois initiatives sur cinq ne servent aucun objectif stratégique.** Le chapitre 7 distingue cinq origines. Seule l'initiative stratégique découle de la stratégie en cours. L'initiative fondamentale répond à un besoin permanent, *« strategy-agnostic in nature »*. L'initiative architecturale améliore le paysage SI sans besoin métier direct. L'initiative urgente n'était pas prévue. Or le métamodèle exige qu'une initiative serve au moins un objectif stratégique. Ce contrôle rejetterait une bonne part du portefeuille réel d'une entreprise.

**La carte des capacités tient souvent lieu de stratégie.** Pour le livre, une stratégie faite d'objectifs et d'indicateurs *« rarely provides an adequate basis for information systems planning »* (chapitre 5). Les capacités à renforcer *« essentially substitutes the business strategy »* dans le dialogue entre métier et SI. Le métamodèle dit déjà que la carte des capacités est son point d'ancrage. Il ne permet pas encore de dire sur quelles capacités l'entreprise investit.

**Un état cible lointain et détaillé est déconseillé.** Le chapitre 5 énonce un principe d'incertitude : on planifie large et loin avec peu de détail, ou étroit et proche avec beaucoup de détail, jamais les deux. L'annexe constate que les pratiques qui réussissent *« avoid detailed planning of the future state »*. Un plateau cible du métamodèle peut aujourd'hui lister des conteneurs, des API et des schémas à trois ans.

**Le sort d'un système est une décision que les plateaux ne savent pas dire.** Le chapitre 12 classe chaque système : à réutiliser, à développer, à maintenir sans le réutiliser, à retirer. Le métamodèle déduit le retrait de l'absence dans le plateau cible. Il n'a aucun moyen de dire « ce système reste, mais plus personne ne doit s'y brancher ». C'est l'équivalent, pour un système, de l'anneau `hold` d'une technologie.

**La gouvernance du livre est humaine.** Elle passe par des relectures entre architectes, puis par des comités. Le chapitre 17 note que l'essentiel se règle *« unofficially at the peer-review level »*. Le métamodèle prévoit le mode `manuel` d'une fonction de fitness, ce qui suffit. Il lui manque en revanche l'escalade d'une décision, que le livre compte parmi les quatre issues possibles d'un comité.

**Une bonne partie est déjà là.** L'anatomie d'un principe est la même (énoncé, justification, implications). Les faits et les décisions du livre sont la provenance `extrait` et `déclaré` d'un plateau. L'anneau qui ne change que par une décision, l'alternative du statu quo, le registre de la dette, le refus d'être une CMDB et l'absence de couche processus à l'échelle de l'entreprise se retrouvent tous dans le livre.

## Lecture type par type

### Considerations (chapitre 9)

| Élément du livre | Statut | Dans le métamodèle |
|---|---|---|
| Principes | couvert | [Principe](metamodele-ea.md#principe), avec la même anatomie |
| Politiques (*Policies*) | partiel | une [Règle](metamodele-ea.md#règle) `must` avec une source ; le livre les dit non négociables, ce que le métamodèle ne sait pas exprimer |
| Modèles de données conceptuels | hors périmètre | une définition unique du « client » pour toute l'entreprise heurte le contexte borné |
| Rapports d'analyse, dont le radar technologique | couvert | le radar ; les autres rapports sont hors périmètre |
| Déclarations d'orientation (*Direction Statements*) | couvert | une [Décision](metamodele-ea.md#décision) de portée `entreprise` |
| Test du principe creux (*smoke test*) | partiel | les implications d'un principe ; aucun contrôle ne les exige |

### Standards (chapitre 10)

| Élément du livre | Statut | Dans le métamodèle |
|---|---|---|
| Modèle de référence technologique | partiel | le catalogue des [technologies](metamodele-ea.md#technologie) et ses anneaux ; il manque la fonction technique remplie et la fin de support |
| *Guidelines* | couvert | Règle et [Pratique](metamodele-ea.md#pratique) |
| Patterns | partiel | [Pattern](metamodele-ea.md#pattern) ; il manque l'applicabilité |
| Principes SI | couvert | Principe |
| Hiérarchie de standards par périmètre | absent | principes, règles et patterns valent pour toute l'entreprise |
| Modèles de données logiques | couvert | [Schéma](metamodele-ea.md#schéma), à l'échelle du contexte borné |

### Visions (chapitre 11)

| Élément du livre | Statut | Dans le métamodèle |
|---|---|---|
| Carte des capacités | couvert | [Capacité](metamodele-ea.md#capacité) |
| Carte colorée (*heatmap*) : où investir | partiel | la relation « requiert » d'un objectif ; rien pour une priorité fixée sans objectif |
| Feuille de route des initiatives | partiel | [Initiative](metamodele-ea.md#initiative) et [Jalon](metamodele-ea.md#jalon) ; il manque le statut, les dépendances et le lien vers la capacité |
| États cibles | couvert | [Plateau](metamodele-ea.md#plateau) `cible`, avec la réserve sur le détail |
| Chaîne de valeur | partiel | le livre parle de la chaîne de Porter, le métamodèle d'un flux ordonné (voir la [question 6](#questions-pour-le-groupe)) |

### Landscapes (chapitre 12)

| Élément du livre | Statut | Dans le métamodèle |
|---|---|---|
| Diagrammes du paysage | couvert | la cartographie applicative |
| Inventaires | partiel | [Système](metamodele-ea.md#système) ; il manque le sort décidé pour chaque système |
| Portefeuille de systèmes par capacité | partiel | une vue calculable par les contextes bornés et les sous-domaines |
| Feuilles de route SI | partiel | des initiatives, que le métamodèle oblige à servir un objectif |
| Registre de la dette (chapitre 18) | couvert | le registre de la dette, vue calculée |

### Outlines et Designs (chapitres 13 et 14)

| Élément du livre | Statut | Dans le métamodèle |
|---|---|---|
| Vue d'ensemble d'une solution | partiel | Initiative, plus l'impact et l'effort d'un [Écart](metamodele-ea.md#écart) |
| Comparaison d'options | couvert | les alternatives d'une Décision, statu quo compris |
| Proposition d'initiative | partiel | une initiative sans statut |
| Dossier financier (*business case*) | hors périmètre | le métamodèle refuse d'être un outil de portefeuille |
| Conception détaillée | couvert | les modèles détaillés des équipes |
| Décisions clés de conception | couvert | des décisions de portée `équipe` |

### Gouvernance, rôles et instruments (chapitres 5, 16, 17 et 18)

| Élément du livre | Statut | Dans le métamodèle |
|---|---|---|
| Quatre comités : stratégie, technologie, investissement, conception | partiel | une [Équipe](metamodele-ea.md#équipe) sans parent ; aucun type d'équipe ne désigne une instance de gouvernance |
| Quatre issues : approbation, rejet, exemption, escalade | partiel | les statuts d'une décision et la [Dérogation](metamodele-ea.md#dérogation) ; l'escalade n'est écrite qu'en prose |
| Dette d'architecture, avec son importance | partiel | Dérogation et écart établi par une décision ; il manque l'importance |
| Mesures de la pratique | partiel | des rapports à ajouter |
| Modèle opérationnel de l'entreprise | absent | rien |
| Rôles d'architectes | hors périmètre | le métamodèle exclut les personnes |
| Langages de modélisation et outils | hors périmètre | le métamodèle est indépendant de tout outil |

## Proposition

Le métamodèle garderait ses vingt-sept concepts. Les changements sont classés par priorité, pour que le groupe puisse n'en retenir qu'une partie.

| Priorité | Changement | Concept touché | Chapitres |
|---|---|---|---|
| 1 | Une [origine](#initiative--ce-qui-change), et un objectif stratégique devenu facultatif | Initiative | 7 |
| 1 | Une [disposition](#système--ce-qui-change) décidée pour chaque système | Système | 12 |
| 1 | Un [horizon](#plateau--ce-qui-change) qui borne le détail d'un plateau | Plateau | 5, 12, annexe |
| 1 | Un [statut](#initiative--ce-qui-change) et des dépendances | Initiative | 11, 12 |
| 1 | Une [priorité d'investissement](#capacité--ce-qui-change) | Capacité | 5, 11 |
| 2 | [Fonction technique et fin de support](#technologie--ce-qui-change) | Technologie | 10 |
| 2 | Une règle peut être [non dérogeable](#règle-principe-et-pattern--ce-qui-change) | Règle | 9 |
| 2 | Une [portée](#règle-principe-et-pattern--ce-qui-change) | Principe, Règle, Pattern | 10 |
| 2 | [Importance et origine](#dérogation--ce-qui-change) d'une dérogation | Dérogation | 17, 18 |
| 2 | L'[escalade](#décision--ce-qui-change) devient une trace | Décision | 17 |
| 3 | Le [modèle opérationnel](#deux-pistes-à-discuter) | Entreprise | 5 |
| 3 | La [nature d'une décision](#deux-pistes-à-discuter) et ses instances | Décision, Équipe | 17 |

La priorité 1 corrige ce que le livre contredit ou comble un vrai trou. La priorité 2 coûte peu et rapproche la gouvernance de ce que le livre observe. La priorité 3 est centrale dans le livre, mais difficile à vérifier dans un modèle.

### Paquetage Stratégie

#### Capacité : ce qui change

- **priorité d'investissement** : la capacité est-elle une cible des investissements à venir ? La valeur est établie par une décision et revue chaque année, comme un anneau du radar.
- **type d'amélioration**, facultatif : ce que l'investissement doit changer. Le chapitre 11 donne trois exemples : ajouter des opérations nouvelles, relever la qualité, baisser le coût.

Un objectif qui « requiert » une capacité la rend prioritaire de fait. L'attribut sert au cas que le métamodèle ne couvre pas : une capacité que l'entreprise veut renforcer quelle que soit la stratégie du moment.

Le livre décrit aussi une note de maturité actuelle et cible, sur cinq points. Il précise qu'une évaluation sérieuse demande une comparaison avec les concurrents. La proposition ne la reprend pas.

### Paquetage Système

#### Système : ce qui change

Une **disposition** : ce que l'entreprise a décidé de faire du système. Les quatre valeurs viennent des inventaires du chapitre 12 (*Invest*, *Reuse*, *Maintain*, *Decommission*).

| Disposition | Sens | Nouvelles dépendances vers ce système |
|---|---|---|
| `investir` | il sera enrichi | encouragées |
| `réutiliser` | il est sain et sera maintenu | permises |
| `maintenir` | il reste en service, sans évolution | déconseillées |
| `retirer` | il sera éteint | interdites |

La disposition est établie par une décision, parce que le livre réserve ce choix à l'ensemble des parties prenantes : il *« can be made only collectively by all relevant stakeholders and asset owners »*. Elle complète les plateaux sans les répéter. Le plateau dit quand un système disparaît. La disposition dit comment se comporter avec lui d'ici là.

Le chapitre 12 propose une seconde liste pour le portefeuille de systèmes : *Active*, *Strategic*, *Legacy*, *Inactive*. Les deux se recoupent ; le groupe peut préférer celle-ci.

Ce changement touche une convention du métamodèle. Le successeur d'un élément retiré est noté sur l'écart, pour qu'un élément ne porte pas de temporalité propre. La disposition en porte une. Le précédent existe pourtant : l'anneau d'une technologie est lui aussi une position datée, fixée par une décision.

### Paquetage Gouvernance

#### Technologie : ce qui change

Le livre sépare deux choses que l'anneau mélange : *« the set of utilized technologies represents objective facts, whereas their color-coding represents planning decisions »* (chapitre 10).

- **fin de support** : la date à laquelle l'éditeur ou la communauté cesse de maintenir la technologie. C'est un fait, que personne n'a besoin d'approuver. Aujourd'hui, `hold` couvre à la fois la technologie abandonnée par son éditeur et celle que l'entreprise a choisi de quitter.
- relation 0..n **« remplit »** des capacités `technique` : la fonction que la technologie assure. Le modèle de référence technologique du livre range chaque technologie sous la fonction technique qu'elle remplit, pour faire apparaître les doublons. La catégorie libre du radar ne le permet pas.

#### Règle, Principe et Pattern : ce qui change

- **dérogeable** sur la Règle, vrai par défaut. Le livre distingue les principes, souhaitables, des politiques, pour lesquelles les écarts sont *« not discussable and not tolerated »* (chapitre 9). Une règle qui applique une obligation légale est de ce second genre.
- **portée** sur Principe, Règle et Pattern : `équipe`, `entité` ou `entreprise`, comme pour une décision. Le chapitre 10 décrit *« a hierarchy of Standards with different scopes and granularities »*. La [question 4](integration-pratiques.md#questions-pour-le-groupe) de la proposition sur les pratiques demandait déjà une règle de portée `équipe`.
- **applicabilité** sur le Pattern : quand l'employer, et quand s'en passer. Le livre en fait une des quatre rubriques d'un pattern. Elle fait pendant aux contextes favorable et défavorable proposés pour la Pratique.

#### Dérogation : ce qui change

- **importance** : `mineure`, `moyenne` ou `majeure`. Le registre de la dette du chapitre 18 classe ainsi chaque entrée. L'importance peut relever le niveau auquel la décision doit être prise : le livre décrit des seuils de dette au-delà desquels un comité plus élevé tranche.
- relation 0..1 **« introduite par »** une initiative. Dans le livre, une exemption est accordée à l'initiative qui crée l'écart. Le métamodèle connaît l'initiative qui résorbe une dérogation, pas celle qui l'a causée.

Le registre du livre porte aussi une estimation financière. La proposition ne la reprend pas, et le livre lui-même doute qu'elle se chiffre sérieusement.

#### Décision : ce qui change

- relation 0..1 **« escaladée vers »** une équipe, et un statut `escaladée`. Le métamodèle dit qu'une décision prise trop bas « doit remonter », sans en garder trace. Le chapitre 17 fait de l'escalade l'une des quatre issues d'un comité, avec l'approbation, le rejet et l'exemption.

### Paquetage Transformation

#### Initiative : ce qui change

Une **origine**, reprise du chapitre 7 :

| Origine | Besoin | Qui la propose | Sert un objectif stratégique |
|---|---|---|---|
| `fondamentale` | permanent, indépendant de la stratégie en cours | la direction et les architectes | non |
| `stratégique` | dicté par la stratégie en cours | la direction et les architectes | oui |
| `locale` | tactique, propre à une entité | les responsables de l'entité | pas forcément |
| `urgente` | imprévu : incident, réglementation, concurrence | n'importe quel responsable métier | non |
| `architecturale` | améliorer le paysage SI | les architectes | non |

Trois relations changent en conséquence :

- « sert » des objectifs stratégiques passe de 1..n à **0..n** ;
- une relation 0..n **« améliore »** des capacités apparaît. Le livre appelle les initiatives d'une feuille de route des *« business capability increments »* ;
- « comble » des écarts passe à 0..n pour une initiative `urgente`, dont l'écart est rarement déclaré d'avance.

Un **statut**, repris des feuilles de route du chapitre 11 : `planifiée` (l'idée est retenue), `approuvée` (les options sont à l'étude), `financée` (le travail peut commencer). Deux valeurs s'y ajoutent, `terminée` et `annulée`. Elles ne figurent pas dans la liste du livre. Le chapitre 6 parle bien d'initiatives annulées, et la clôture sert à un contrôle sur l'existant.

Une relation 0..n **« dépend de »** d'autres initiatives.

Le **sponsor** existe déjà : c'est une [responsabilité](metamodele-ea.md#responsabilité) de rôle `sponsor`, et une responsabilité peut porter sur une initiative. Le livre note qu'une initiative architecturale est en général financée par la DSI.

#### Plateau : ce qui change

- **horizon** : la date ou la période que vise le plateau.
- **périmètre** : toute l'entreprise, ou une partie (une entité, une capacité de premier niveau). Le chapitre 11 observe que les états cibles sont en général dressés par zone de l'organisation.

L'horizon permet un contrôle nouveau. Un plateau qui vise plus d'un an ne liste que des éléments à gros grain : capacités, sous-domaines, contextes bornés, systèmes, équipes. Les conteneurs, les API et les schémas n'y figurent pas. Le seuil d'un an est une lecture du relecteur. Le livre donne des horizons par type d'artefact (jusqu'à un an pour une conception détaillée, trois à cinq ans pour une vision) et ne fixe aucune règle chiffrée.

Deux contrôles existants deviendraient trop stricts au-delà du plateau le plus proche : « chaque écart entre l'existant et la cible est comblé par une initiative » et « chaque élément de l'existant absent de la cible a une initiative qui le retire ». La proposition les limite au premier plateau qui suit l'existant.

### Deux pistes à discuter

**Le modèle opérationnel.** Le chapitre 5 le place au sommet de toute la planification. Deux choix le définissent : à quel point les entités standardisent leurs processus, et à quel point elles partagent leurs données. Il en sort quatre modèles : `diversification`, `coordination`, `réplication`, `unification`. Ce serait un attribut de l'[Entreprise](metamodele-ea.md#entreprise), établi par une décision. Le livre ajoute qu'il s'exprime souvent par des principes, ce que le métamodèle sait déjà porter. La difficulté : aucun contrôle simple ne le lit.

**La nature d'une décision.** Le livre répartit l'autorité selon deux axes, métier ou SI, stratégique ou tactique. Il en tire quatre natures : `stratégie`, `technologie`, `investissement`, `conception`. Le métamodèle déduit qui décide de l'arbre des propriétaires. Les deux lectures se complètent mal : un comité d'investissement réunit des responsables métier qui ne sont ancêtres d'aucune équipe technique. Retenir cette piste demande un type d'équipe pour les instances de gouvernance, hors de Team Topologies.

## Vues et contrôles ajoutés

Quatre vues calculées, à ranger avec le radar technologique et le registre de la dette :

| Vue | Contenu | Artefact du livre |
|---|---|---|
| Carte des capacités colorée | les capacités prioritaires, les objectifs qui les requièrent, les initiatives qui les améliorent | *Business Capability Model* |
| Feuille de route | les initiatives dans le temps, par capacité, avec statut, sponsor et dépendances | *Roadmap* |
| Modèle de référence technologique | les technologies par fonction technique, avec anneau et fin de support | *Technology Reference Model* |
| Portefeuille de systèmes | les systèmes par capacité, avec leur disposition | *Enterprise System Portfolio* |

Le rayon d'impact gagnerait à remonter jusqu'aux capacités et aux chaînes de valeur touchées. Le chapitre 18 cite l'analyse d'impact parmi les usages les plus utiles d'un référentiel, et la fait aboutir aux activités métier perturbées.

Contrôles candidats, à ajouter à la [liste existante](metamodele-ea.md#contrôles-rendus-possibles) :

| Contrôle | Paquetages |
|---|---|
| Chaque initiative sert un objectif stratégique ou améliore une capacité, sauf si elle est `architecturale` ou `urgente` (remplace « chaque initiative sert un objectif stratégique ») | Transformation, Stratégie |
| Chaque initiative `architecturale` comble un écart, résorbe une dérogation ou retire les usages d'une technologie `hold` | Transformation, Gouvernance |
| Chaque initiative `financée` a un sponsor | Transformation, Organisation |
| Un membre `déclaré` d'un plateau cible, absent de l'existant, est ajouté par une initiative au moins `approuvée` ou établi par une décision | Transformation, Gouvernance |
| Un plateau dont l'horizon dépasse un an ne liste aucun conteneur, API ni schéma (`should`) | Transformation |
| Deux initiatives ne modifient pas le même élément sur des périodes qui se recouvrent, sauf si l'une dépend de l'autre (`should`) | Transformation |
| Quand un jalon atteint un plateau, les éléments de l'existant qu'il touche sont revérifiés après sa date | Transformation |
| Aucune dépendance nouvelle vers un système `maintenir` ou `retirer` sans dérogation | Système, Gouvernance |
| Un système `retirer` est absent du plateau cible ; un système absent du plateau cible est `retirer` | Système, Transformation |
| Aucune technologie `adopt` n'a dépassé sa fin de support | Gouvernance |
| *Rapport :* les technologies `adopt` qui remplissent la même capacité technique | Gouvernance, Stratégie |
| Aucune dérogation ne porte sur une règle non dérogeable | Gouvernance |
| Une dérogation `majeure` est accordée par une décision de portée `entité` ou `entreprise` | Gouvernance |
| Chaque principe énonce des implications : ce qu'il coûte et ce qu'il exclut | Gouvernance |
| *Rapport :* les dérogations par règle ; une règle souvent levée est à revoir | Gouvernance |
| *Rapport :* les initiatives par origine, et la part des initiatives non planifiées | Transformation |
| *Rapport :* la part des initiatives qui introduisent une dérogation, utilisent une technologie `hold` ou inconnue du catalogue, ou se branchent sur un système `maintenir` ou `retirer` | Transformation, Gouvernance, Système |
| *Rapport :* à chaque jalon passé, la valeur attendue de l'indicateur et la valeur mesurée | Transformation, Stratégie |

Les quatre rapports reprennent les mesures du chapitre 18. Le livre prévient qu'elles ne sont pas indispensables : *« The use of any numerical indicators cannot be considered as essential for an EA practice »*.

## Les huit artefacts essentiels du livre

Le chapitre 15 nomme huit artefacts que plus de la moitié des organisations étudiées utilisent. Il précise que ce n'est pas une liste obligatoire. Elle donne quand même un test de couverture commode.

| Artefact | Aujourd'hui | Avec la proposition |
|---|---|---|
| Principes | couvert | inchangé |
| Modèle de référence technologique | partiel | couvert, par la fonction technique et la fin de support |
| *Guidelines* | couvert | inchangé |
| Carte des capacités | partiel | couvert, par la priorité d'investissement |
| Feuille de route | partiel | couvert, par le statut, les dépendances et le lien vers la capacité |
| Diagrammes du paysage | couvert | inchangé |
| Vue d'ensemble d'une solution | partiel | partiel : coûts et bénéfices restent hors du métamodèle |
| Conception détaillée | couvert | inchangé |

## Exemple : Lendwell, suite

L'exemple prolonge celui du [métamodèle](metamodele-ea.md#exemple--lendwell-un-prêteur-fictif). Lendwell est fictif, et tout ce qui suit l'est aussi, INIT-013 comprise.

| Élément | Contenu |
|---|---|
| Capacité « Instruire un crédit » | priorité d'investissement : oui ; type d'amélioration : qualité ; requise par l'objectif « Décider les crédits à la consommation en quelques minutes » |
| Système *MoteurDeDécision* | disposition `investir` |
| Système *HubNotifications* | disposition `réutiliser` |
| Système *ScoringHistorique* | disposition `retirer` ; absent du plateau *Mi2027* ; aucune nouvelle dépendance vers lui |
| INIT-012 « Retirer le scoring historique » | origine `stratégique` ; statut `financée` ; sert l'objectif ; améliore « Instruire un crédit » ; sponsor : l'équipe *Décision* |
| INIT-013 « Éteindre IBM MQ » | origine `architecturale` ; statut `planifiée` ; ne sert aucun objectif ; retire les usages d'une technologie `hold` ; dépend d'INIT-012 ; sponsor : l'équipe *Plateforme* |
| Technologies Kafka et IBM MQ | remplissent la même capacité technique, à déclarer (« Transporter des messages entre systèmes ») ; le doublon n'est pas un constat, puisque seule Kafka est `adopt` |
| REG-007 | portée `entreprise` ; dérogeable |
| DER-004 | importance `moyenne` ; introduite par aucune initiative : l'appel synchrone existait avant la règle |
| Plateau *Mi2027* | horizon : 30/06/2027 ; périmètre : la capacité « Octroyer des crédits » ; ne liste que des systèmes et des contextes bornés |

INIT-013 montre ce que le contrôle actuel refuserait. Elle ne sert aucun objectif stratégique, et personne côté métier ne la demandera. Elle retire pourtant une technologie que le radar a placée en `hold`. Avec une origine, le métamodèle l'accepte et sait la compter à part.

## Ce que la proposition laisse dehors

- **Les coûts, les bénéfices chiffrés et le dossier financier.** Le livre en fait le cœur de l'approbation d'une initiative. Il range aussi le dossier financier hors des artefacts d'architecture, comme un document d'accompagnement. La frontière du métamodèle tient.
- **Une définition des données valable pour toute l'entreprise.** Le chapitre 9 décrit des modèles conceptuels qui fixent ce qu'est un « client » partout. Le livre les classe parmi les artefacts peu répandus, et ils contredisent le contexte borné.
- **Les six domaines d'architecture** (métier, applications, données, intégration, infrastructure, sécurité). L'annexe note que les pratiques qui réussissent ne séparent pas leurs artefacts par domaine.
- **La maturité des capacités**, pour la raison donnée plus haut.
- **Les rôles d'architectes** et la taille de la fonction architecture. Le métamodèle exclut les personnes.
- **Les trois processus** (planification stratégique, livraison des initiatives, optimisation technologique). Ils pourraient s'écrire comme des pratiques. Le livre ne donne ni anneau ni critères de succès.
- **Les processus métier.** Le livre les juge trop fins pour une planification d'entreprise et les cantonne à une initiative. Le métamodèle fait le même choix.

## Ce que le livre conteste

Quatre thèses du livre vont contre le métamodèle lui-même, et aucun attribut ne les résout.

**La modélisation fidèle n'est pas le but.** Le chapitre 18 écrit que *« the obsession with proper modeling can easily guarantee its failure »*, et que la plupart des artefacts utiles emploient des notations intuitives. La critique vise les notations et les diagrammes. Le livre parle des métamodèles des outils sans les juger.

**Un référentiel sert les faits, pas les décisions.** Les capacités d'un outil d'architecture *« highly correlate with the key purpose of facts EA artifacts, but do not correlate with the key purpose of decisions EA artifacts »*. Le métamodèle fait le pari inverse : il relie les principes aux règles et aux éléments, et range les décisions dans le modèle.

**L'outillage vient tard.** Selon le chapitre 18, les outils spécialisés ne s'introduisent qu'une fois la pratique installée. Le chapitre 19 décrit le chemin le moins risqué : maîtriser d'abord les artefacts d'une initiative, puis les standards et le paysage, enfin les principes et les visions.

**Peu d'artefacts suffisent.** Les pratiques étudiées en utilisent dix à quinze. Trop en introduire d'un coup *« can overwhelm the involved stakeholders »* (chapitre 19). Le métamodèle compte vingt-sept concepts et trente-cinq contrôles, trente-six concepts avec la proposition sur les pratiques.

Ces quatre thèses plaident pour un noyau : un sous-ensemble de concepts et de contrôles par lequel commencer, et un ordre d'adoption des paquetages (voir la [question 7](#questions-pour-le-groupe)).

## Ce qui changerait dans le métamodèle

Si le groupe retenait les priorités 1 et 2 :

- le nombre de concepts et de paquetages ne changerait pas ;
- les sections Capacité, Système, Technologie, Règle, Principe, Pattern, Décision, Dérogation, Initiative et Plateau seraient retouchées ;
- deux contrôles seraient remplacés ou restreints, et une quinzaine ajoutés ;
- la convention sur la temporalité d'un élément, écrite dans la section Écart, recevrait une exception pour la disposition d'un système ;
- le paragraphe des emprunts citerait le livre ;
- l'exemple Lendwell recevrait une seconde initiative ;
- le diagramme `metamodele-ea.svg` ne bougerait que si le groupe veut y montrer les nouvelles relations.

## Questions pour le groupe

1. **L'objectif stratégique reste-t-il obligatoire ?** L'entreprise « poursuit » aujourd'hui au moins un objectif. Le livre soutient que beaucoup d'organisations planifient à partir des capacités seules. Faut-il accepter une entreprise sans objectif déclaré ?
2. **Où va la priorité d'investissement ?** Sur la capacité, comme proposé, ou sur le sous-domaine, qui porte déjà le classement `cœur`, `support`, `générique` ? Le livre met les deux sur la capacité. Cette question rejoint la question 1 du métamodèle.
3. **La disposition d'un système.** Quatre valeurs, ou les quatre de l'autre liste du livre ? Et l'exception à la règle « un élément ne porte pas de temporalité » est-elle acceptable ?
4. **Le seuil d'un an.** Le contrôle sur le détail d'un plateau lointain est-il utile, et le seuil doit-il être un paramètre de l'entreprise ?
5. **L'échéance d'une dérogation.** Le registre du livre note une échéance « s'il y en a une », et certaines exemptions n'engagent à rien. Le métamodèle l'exige. La proposition garde l'exigence. Est-ce trop strict pour une dette `mineure` ?
6. **Chaîne de valeur ou flux de valeur.** Un lecteur du livre comprendra « chaîne de valeur » au sens de Porter : des activités principales et de soutien. Le concept du métamodèle est une suite ordonnée d'étapes, du déclencheur au résultat. Faut-il le renommer ? La [question 6](integration-pratiques.md#questions-pour-le-groupe) de la proposition sur les pratiques pose le même problème par un autre bout.
7. **Un noyau et un ordre d'adoption.** Quels concepts et quels contrôles forment le minimum utile ? Le chemin du chapitre 19 suggère de commencer par les systèmes et les décisions, puis la gouvernance et l'existant, enfin la stratégie et la cible. Cette question prolonge la question 10 du métamodèle sur les cas d'usage.
8. **Qui décide d'un principe ?** Pour le livre, les principes métier sont toujours arrêtés par la direction métier et signés des deux côtés. Dans l'exemple Lendwell, la guilde d'architecture en est propriétaire. Faut-il un contrôle, et donc un moyen de dire qu'une équipe est côté métier ou côté SI ?
9. **Les deux pistes de priorité 3.** Le modèle opérationnel et la nature d'une décision valent-ils leur coût ?
10. **Les tableaux non lus.** Quelqu'un du groupe peut-il vérifier sur le livre les tableaux des chapitres 7 et 8, que cette lecture n'a pas pu exploiter ?
