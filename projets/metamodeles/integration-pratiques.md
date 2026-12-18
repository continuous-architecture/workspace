# Pratiques de Continuous Architecture et métamodèle EA : proposition d'intégration

> **Statut : brouillon de travail.** Ce document est une proposition soumise au groupe de travail. Il n'engage ni le groupe ni la communauté : aucune décision n'a été prise sur son contenu, et le [métamodèle](metamodele-ea.md) n'a pas été modifié sur le fond au moment de sa rédaction.
>
> **Suite donnée.** Une sélection de cette proposition a été reportée dans le brouillon du [métamodèle](metamodele-ea.md) : cinq des neuf concepts (Produit, Version, Enabler, Caractéristique d'architecture, Interaction) et les retouches des concepts Décision, Fonction de fitness, Pratique et Équipe. Segment, Job, Proposition de valeur et Risque restent proposés ici. Ce report est un choix du rédacteur, pas une décision du groupe. Le reste du document décrit le métamodèle tel qu'il était avant, avec vingt-sept concepts et trente-cinq contrôles.

## Objectif

Répondre à la question ouverte n° 11 du [métamodèle d'architecture d'entreprise](metamodele-ea.md#questions-ouvertes) : quels concepts manquent pour décrire les pratiques de Continuous Architecture, et lesquels sont en trop ?

Le document relève, pour chaque pratique du toolkit, les concepts qu'elle manipule et surtout ceux qu'elle laisse derrière elle une fois exécutée. Il les confronte au métamodèle, puis propose où ranger ce qui manque : neuf concepts, un paquetage et quelques attributs.

## Étapes

- [x] Lire les fiches de pratiques et relever leurs concepts
- [x] Confronter chaque concept au métamodèle
- [x] Rédiger une proposition d'intégration (ce document)
- [ ] Relire la proposition en groupe (À confirmer)
- [ ] Trancher les [questions pour le groupe](#questions-pour-le-groupe)
- [ ] Reporter les changements retenus dans [metamodele-ea.md](metamodele-ea.md) et dans son diagramme

## Sources et méthode

Sept fiches du [toolkit](https://github.com/continuous-architecture/toolkit/tree/main/content/french/practices) ont été lues :

| Pratique | Fiche | Visuel du kit lu |
|---|---|---|
| Architecture Decision Records | [architecture-decision-records.md](https://github.com/continuous-architecture/toolkit/blob/main/content/french/practices/architecture-decision-records.md) | oui |
| Piste d'architecture (*Architecture Runway*) | [architecture-runway.md](https://github.com/continuous-architecture/toolkit/blob/main/content/french/practices/architecture-runway.md) | oui |
| Fonctions de fitness (*Fitness Functions*) | [fitness-functions.md](https://github.com/continuous-architecture/toolkit/blob/main/content/french/practices/fitness-functions.md) | oui, avec le tableau de suivi |
| Scoping 360 | [scoping-360.md](https://github.com/continuous-architecture/toolkit/blob/main/content/french/practices/scoping-360.md) | oui : la carte des ateliers et la séquence d'architecture |
| Team Topologies | [team-topologies.md](https://github.com/continuous-architecture/toolkit/blob/main/content/french/practices/team-topologies.md) | non : le modèle Miro n'a pas été ouvert |
| Job-to-be-Done | [job-to-be-done.md](https://github.com/continuous-architecture/toolkit/blob/main/content/french/practices/job-to-be-done.md) | sans objet |
| Value Proposition Canvas | [value-proposition-canvas.md](https://github.com/continuous-architecture/toolkit/blob/main/content/french/practices/value-proposition-canvas.md) | non |

La fiche Job-to-be-Done est marquée brouillon dans le toolkit et n'apparaît pas dans son sommaire. Elle est traitée ici comme les autres, parce que la fiche Value Proposition Canvas s'appuie sur elle.

Pour chaque pratique, trois questions ont été posées. De quoi part-elle ? Que manipule-t-elle pendant l'atelier ? Que reste-t-il une fois l'atelier terminé ? La troisième compte le plus : un résultat que personne ne peut retrouver dans un modèle est un résultat perdu au bout de quelques mois.

Chaque concept reçoit ensuite un statut :

- **couvert** : le métamodèle le porte déjà ;
- **partiel** : il est cité ou approché, sans définition ou sans l'attribut dont la pratique a besoin ;
- **absent** : rien ne lui correspond ;
- **hors périmètre** : il appartient à un autre modèle (backlog, recherche utilisateur) ou à ce que le métamodèle exclut (les personnes, les effectifs).

Les lectures ci-dessous sont celles d'un seul relecteur. Le groupe y trouvera sans doute des contresens à corriger.

## Ce que la lecture fait ressortir

**Les pratiques travaillent à l'échelle du produit.** La piste d'architecture part du backlog produit. Les fonctions de fitness protègent les caractéristiques d'un produit. Une décision est versionnée avec le produit, et le Scoping 360 se tient à la frontière d'un MVP. Le métamodèle, lui, connaît deux portées : l'entreprise et le contexte borné. Il cite bien des « produits », des « objectifs produits » et des « versions de produits », dans trois relations, mais ne les définit nulle part. C'est le principal point de raccord manquant.

**L'utilisateur est absent.** Le paquetage Stratégie dit pourquoi l'entreprise investit, avec des objectifs et des capacités. Il ne dit pas pour qui. Deux pratiques sur sept (Job-to-be-Done, Value Proposition Canvas) et plusieurs ateliers du Scoping 360 produisent pourtant cette réponse.

**Les sept pratiques sont déjà des instances d'un concept du métamodèle.** Chacune est une [Pratique](metamodele-ea.md#pratique) : un énoncé, une catégorie, un anneau, des critères de succès, les principes qu'elle sert. Il manque à ce concept de quoi dire ce qu'une pratique produit. Sans cela, « l'équipe suit la pratique ADR » reste une déclaration que rien ne vérifie.

**La gouvernance descend, les pratiques montent.** Dans le métamodèle, une fonction de fitness vérifie au moins une règle, et toute règle précise un principe. Dans la fiche du toolkit, une équipe choisit trois caractéristiques à protéger et écrit trois fonctions, sans règle d'entreprise ni principe. La piste d'architecture décrit la même rencontre entre architecture intentionnelle et design émergent. Le métamodèle n'a de place que pour le premier sens.

**Une bonne partie est déjà là.** Les décisions, le radar, les types d'équipes, les plateaux, les dérogations et le registre de la dette couvrent l'essentiel de quatre pratiques. La proposition ajoute peu à la gouvernance et à la transformation.

Une surprise en sens inverse : aucune des sept pratiques ne produit de schéma ni de lignage. Le paquetage Données n'est touché que de loin, par la vérification de conformité du Scoping 360. Cela ne le rend pas superflu, mais le groupe peut y voir soit un trou dans les pratiques du toolkit, soit un candidat à l'allègement (voir la [question 8](#questions-pour-le-groupe)).

## Lecture pratique par pratique

La colonne « Rôle » dit si la pratique part du concept (entrée), le manipule en atelier, ou le laisse comme résultat.

### Architecture Decision Records

| Concept de la pratique | Rôle | Dans le métamodèle | Proposition |
|---|---|---|---|
| Décision consignée (titre, contexte, options, décision, statut, conséquences) | résultat | couvert : [Décision](metamodele-ea.md#décision) | aucune |
| Journal des décisions | résultat | couvert : l'entreprise « consigne » des décisions | aucune |
| Déclencheur : une fonctionnalité, une contrainte technique, un problème de production, une intention d'architecture. Sur le kit, un élément du backlog | entrée | absent | attribut **déclencheur** et relation « déclenchée par » |
| Critères de choix | manipulé | partiel : les alternatives ont leurs arguments, pas de critères communs | attribut **critères de choix** |
| Dernier moment responsable | manipulé | partiel : une période fixée par l'entreprise borne le statut `proposée`, la même pour toutes | attribut **à décider avant le** |
| Impact d'une mauvaise décision contre temps passé à décider | manipulé | partiel : la réversibilité et la portée donnent l'impact, le temps passé ne se mesure pas | **date de proposition** en plus de la date de décision |
| Contributeurs, recherche de consensus, revue | manipulé | couvert : « prise par », « a consulté » | aucune |
| PoC, ateliers d'exploration | résultat | absent | un [enabler](#enabler) de nature `spike` « éclaire » la décision |
| Validation par fusion dans le dépôt | manipulé | couvert : statut `acceptée` | aucune |
| Communication aux parties prenantes | résultat | couvert : « a informé » | aucune |

### Piste d'architecture

| Concept de la pratique | Rôle | Dans le métamodèle | Proposition |
|---|---|---|---|
| Ambitions métier, feuille de route du SI | entrée | couvert : objectifs stratégiques, initiatives, jalons, plateaux | aucune |
| Architecture de référence, catalogue de composants, radar global | entrée | couvert : [Pattern](metamodele-ea.md#pattern) de forme `implémentation de référence`, [Technologie](metamodele-ea.md#technologie), radar | aucune |
| Architecture intentionnelle et design émergent | manipulé | partiel | une lecture, sans concept (voir [plus bas](#architecture-intentionnelle-et-design-émergent)) |
| Backlog produit, fonctionnalités | entrée | hors périmètre | référencé, jamais recopié |
| Radar technologique du produit | résultat | absent : le radar est celui de l'entreprise | relation [Produit](#produit) « retient » des technologies et des pratiques |
| Une décision pour chaque nouveauté | résultat | couvert | un contrôle |
| Enablers : études techniques (*spikes*) et stories techniques | résultat | absent | concept [Enabler](#enabler) |
| Backlog d'architecture priorisé | résultat | absent | vue calculée sur les enablers |
| Feuille de route consolidée, par MVP et par sprint | résultat | partiel : un jalon est « livré par » des versions de produits | concept [Version](#version) |
| Horizons multiples, de trois mois à trois ans | manipulé | couvert : plateaux de transition et cible | aucune |
| Kit de communication | résultat | hors périmètre | aucune |

### Fonctions de fitness

| Concept de la pratique | Rôle | Dans le métamodèle | Proposition |
|---|---|---|---|
| Enjeux d'architecture (excellence opérationnelle, flexibilité, vélocité…) | entrée | partiel : proches d'un principe | restent des principes |
| Caractéristique à protéger, exigence non fonctionnelle retenue pour le produit | manipulé | partiel : l'exigence non fonctionnelle est citée par la règle, jamais définie | concept [Caractéristique d'architecture](#caractéristique-darchitecture) |
| Fonction de fitness : quoi mesurer, comment, quand | résultat | couvert, à une condition près : elle doit vérifier au moins une règle | lien vers la règle rendu facultatif |
| Valeur de référence, cible, seuil d'échec | résultat | partiel : un seuil seul | les trois valeurs sur le lien vers l'indicateur |
| Atomique ou holistique | manipulé | absent | déduit du nombre de caractéristiques protégées |
| Déclenchée ou continue | manipulé | couvert : attribut déclencheur | aucune |
| Statique ou dynamique | manipulé | absent | attribut sur le seuil |
| Automatisée ou manuelle | manipulé | couvert : attribut mode | aucune |
| Responsable du résultat, responsable de la mesure | résultat | couvert : propriétaire de l'élément mesuré, propriétaire de la fonction | aucune |
| Tableau de suivi hebdomadaire | résultat | absent | vue calculée |
| Plan d'action sur une fonction en échec | résultat | partiel : délai de remédiation, dérogation | un enabler « rétablit » la fonction |
| Trois fonctions au début, cinq ou six ensuite | manipulé | absent | contrôle de sévérité `should` |

### Scoping 360

| Concept de la pratique | Rôle | Dans le métamodèle | Proposition |
|---|---|---|---|
| Produit, vision | résultat | partiel : cité, non défini | concept [Produit](#produit) |
| MVP, release, feuille de route par MVP | résultat | partiel : « versions de produits » citées | concept [Version](#version) |
| Proposition de valeur, problèmes à résoudre | résultat | absent | concepts [Job](#job) et [Proposition de valeur](#proposition-de-valeur) |
| Personas, parcours, entretiens, story map, fonctionnalités, stories | résultat | hors périmètre | le [Segment](#segment) est le seul point d'accroche |
| Risques : tableau ROAM, étude de risques, AMDEC | résultat | partiel : un texte libre sur la règle, un point de fragilité dans la cartographie | concept [Risque](#risque) |
| Rôles et responsabilités de l'équipe, règles d'équipe | résultat | partiel : Équipe, Responsabilité, pratiques suivies. Les rôles des personnes sont exclus | aucune |
| Matrice de compétences | résultat | hors périmètre | aucune |
| État des lieux de l'existant | entrée | couvert : plateau `existant` | aucune |
| Langage omniprésent, contextes bornés, événements métier, matrice de flux | résultat | couvert par le modèle de domaine et la cartographie applicative | aucune |
| Architecture cible | résultat | couvert : membres déclarés d'un plateau, écart, décision | la version rattache le tout au produit |
| Fonctions de fitness par contexte, tableau de bord | résultat | voir la pratique précédente | relation « porte sur » |
| Développement interne ou solution du marché, stack technique | résultat | couvert : un système acheté nomme son produit, un conteneur sa technologie, une décision les établit | aucune |
| Vérification de conformité, mesures de sécurité | résultat | couvert : source d'une règle, classification d'un schéma | aucune |
| Chaîne CI/CD | résultat | couvert : pratiques et technologies de catégorie livraison, point de contrôle d'une fonction de fitness | aucune |
| Vérification de l'opérabilité | résultat | partiel : rôle `exploitant` | une caractéristique « opérabilité » et une fonction de fitness de mode `manuel` |

### Team Topologies

| Concept de la pratique | Rôle | Dans le métamodèle | Proposition |
|---|---|---|---|
| Quatre types d'équipes | manipulé | couvert | aucune |
| Trois modes d'interaction | manipulé | partiel : attribut d'une relation entre équipes | concept [Interaction](#interaction) |
| Loi de Conway, Conway inverse | manipulé | couvert : contrôle de cohérence entre modes d'interaction et carte des contextes | aucune |
| Charge cognitive | manipulé | partiel : citée dans une contrainte | un indicateur et un contrôle |
| Alignement des équipes sur les flux de valeur | manipulé | partiel : déductible des responsabilités | un contrôle (voir aussi la [question 6](#questions-pour-le-groupe)) |
| Cartographie actuelle des équipes et des interactions | résultat | partiel : les équipes sont membres d'un plateau, les interactions non | concept Interaction |
| Stabilité des équipes | manipulé | hors périmètre : cela touche aux personnes | aucune |
| Symptômes de delivery | résultat | absent | contexte et déclencheur de la décision qui établit l'organisation cible |
| Organisation cible, alternatives comparées | résultat | couvert : plateau `cible`, décision avec alternatives, statu quo compris | aucune |
| Staffing, matrice de compétences | résultat | hors périmètre | les besoins se déduisent des technologies et des pratiques de l'équipe |
| *Team API* : missions, engagements, interactions | résultat | partiel | attributs **mission** et **engagements**, vue calculée |

### Job-to-be-Done

| Concept de la pratique | Rôle | Dans le métamodèle | Proposition |
|---|---|---|---|
| Job : situation, motivation, résultat attendu | résultat | absent | concept [Job](#job) |
| Déclencheur | manipulé | partiel : la chaîne de valeur a un déclencheur et un résultat | la chaîne de valeur « sert » des jobs |
| Besoins fonctionnels, désirs émotionnels | manipulé | absent | attribut **dimension** |
| Écart entre satisfaction actuelle et attentes | manipulé | absent | attributs facultatifs **importance** et **satisfaction** |
| Persona | manipulé | absent | concept [Segment](#segment) |
| Rapport de recherche utilisateur | entrée | hors périmètre | cité comme **source** du job |
| Carte des invariants : les jobs regroupés par affinités | résultat | absent | relation « regroupé dans » un sous-domaine |
| Priorisation par la valeur | manipulé | partiel : impact et effort d'un écart | aucune |

### Value Proposition Canvas

| Concept de la pratique | Rôle | Dans le métamodèle | Proposition |
|---|---|---|---|
| Profil client : jobs, irritants, gains | résultat | absent | Segment, Job avec ses irritants et ses gains |
| Proposition de valeur : produits et services, soulagements, créateurs de gains | résultat | absent | concept [Proposition de valeur](#proposition-de-valeur) |
| Adéquation entre l'offre et le profil | manipulé | absent | un contrôle |
| Hypothèses à tester | résultat | absent | attribut **statut** |
| Priorisation par vote | manipulé | hors périmètre | aucune |

## Proposition

Le métamodèle passerait de vingt-sept à trente-six concepts et de sept à huit paquetages. Les neuf concepts sont classés par priorité, pour que le groupe puisse en retenir une partie seulement.

| Priorité | Concept | Paquetage | Pratiques qui le produisent |
|---|---|---|---|
| 1 | [Produit](#produit) | Produit (nouveau) | Scoping 360 |
| 1 | [Version](#version) | Produit (nouveau) | Scoping 360, piste d'architecture |
| 1 | [Enabler](#enabler) | Transformation | piste d'architecture |
| 1 | [Caractéristique d'architecture](#caractéristique-darchitecture) | Gouvernance | fonctions de fitness |
| 2 | [Segment](#segment) | Stratégie | Job-to-be-Done, Value Proposition Canvas |
| 2 | [Job](#job) | Stratégie | Job-to-be-Done |
| 2 | [Proposition de valeur](#proposition-de-valeur) | Produit (nouveau) | Value Proposition Canvas |
| 3 | [Interaction](#interaction) | Organisation | Team Topologies |
| 3 | [Risque](#risque) | Gouvernance | Scoping 360 |

La priorité 1 raccorde les pratiques d'architecture au métamodèle. Sans elle, une fonction de fitness d'équipe ou un enabler n'a nulle part où s'accrocher. La priorité 2 ajoute l'espace du problème côté utilisateur. La priorité 3 transforme en concepts deux choses qui existent déjà sous une forme plus faible.

Le schéma montre les neuf concepts (en jaune) et leurs liens avec l'existant (en gris).

```mermaid
flowchart LR
  classDef nouveau fill:#fde68a,stroke:#b45309,color:#111
  classDef existant fill:#e5e7eb,stroke:#6b7280,color:#111

  SEG["Segment"]:::nouveau
  JOB["Job"]:::nouveau
  PV["Proposition de valeur"]:::nouveau
  PROD["Produit"]:::nouveau
  VER["Version"]:::nouveau
  ENA["Enabler"]:::nouveau
  CAR["Caractéristique d'architecture"]:::nouveau
  INT["Interaction"]:::nouveau
  RSQ["Risque"]:::nouveau

  SD["Sous-domaine"]:::existant
  CV["Chaîne de valeur"]:::existant
  SYS["Système"]:::existant
  TEC["Technologie, Pratique"]:::existant
  JAL["Jalon"]:::existant
  DEC["Décision"]:::existant
  DER["Dérogation"]:::existant
  FF["Fonction de fitness"]:::existant
  EQ["Équipe"]:::existant

  SEG -->|a| JOB
  JOB -->|regroupé dans| SD
  CV -->|sert| JOB
  PV -->|répond à| JOB
  PV -->|cible| SEG
  PROD -->|porte| PV
  PROD -->|réalisé par| SYS
  PROD -->|priorise| CAR
  PROD -->|retient| TEC
  PROD -->|a| VER
  VER -->|livre| JAL
  VER -->|contient| ENA
  ENA -->|éclaire| DEC
  ENA -->|résorbe| DER
  ENA -->|rétablit| FF
  ENA -->|traite| RSQ
  FF -->|protège| CAR
  EQ -->|participe à| INT
```

### Une troisième portée : le produit

Le métamodèle distingue la portée entreprise et la portée contexte borné. Les concepts de la seconde vivent dans les modèles des équipes, et le métamodèle n'y ajoute que ce qui se voit d'en haut.

Le nouveau paquetage Produit suivrait la même règle. Le produit, ses versions et ses enablers sont décrits par ce que l'équipe tient déjà : une vision, un canevas, un backlog. La vue entreprise les référence par leur nom et ajoute le propriétaire, les systèmes qui réalisent le produit, les objectifs auxquels il contribue et les jalons qu'une version livre. Elle ne recopie ni les fonctionnalités ni les stories.

| Paquetage | Portée | Répond à | Concepts | Décrit par |
|---|---|---|---|---|
| Produit | produit | pour qui, et ce qui est livré | Produit, Proposition de valeur, Version | la vision, le canevas et le backlog de l'équipe |

### Paquetage Stratégie : deux concepts

#### Segment

Un groupe de clients ou d'utilisateurs qui ont les mêmes jobs à accomplir. Un segment peut être externe (des particuliers qui empruntent) ou interne : les équipes qui consomment une plateforme sont le segment de cette plateforme.

Un segment n'est pas un persona. Le persona est le portrait détaillé que dresse une équipe produit, et il reste dans son modèle.

Relations :
- 1..n « a » des jobs
- 0..n « ciblé par » des propositions de valeur
- 0..n « correspond à » des équipes (pour un segment interne)

#### Job

Ce qu'une personne cherche à accomplir dans une situation donnée, énoncé sans parler de solution : « Quand…, je veux…, pour… ». Le job relève de l'espace du problème, comme le sous-domaine.

Un job a :
- **situation** : ce qui le déclenche.
- **motivation** : ce que la personne veut faire.
- **résultat attendu** : ce qu'elle veut obtenir.
- **dimension** : `fonctionnel` (un besoin) ou `émotionnel` (un désir).
- **irritants** et **gains** : deux listes nommées, celles du profil client du Value Proposition Canvas.
- **importance** et **satisfaction** : facultatives, notées de 1 à 5. Un job important et mal satisfait est une occasion d'innover.
- **source** : facultative, l'étude ou les entretiens dont il est tiré. C'est une citation, comme la source d'une règle.

Relations :
- 1..n « porté par » des segments
- 0..n « regroupé dans » des sous-domaines (la carte des invariants de la fiche)
- 0..n « servi par » des chaînes de valeur
- 0..n « adressé par » des propositions de valeur

La [chaîne de valeur](metamodele-ea.md#chaîne-de-valeur) a déjà un déclencheur et un résultat. Avec la relation « sert », ils cessent d'être du texte libre : le déclencheur d'une chaîne est la situation d'un job, et son résultat est celui que le job attend.

### Paquetage Produit : trois concepts

#### Produit

Ce qu'une équipe conçoit, livre et fait vivre pour un ou plusieurs segments. Le [glossaire du toolkit](https://github.com/continuous-architecture/toolkit/blob/main/content/french/glossary/product.md) précise qu'un produit est un bien ou un service.

Un produit a une **vision** : en une phrase, pour qui il existe et quel problème il résout.

Relations :
- 0..n « porte » des propositions de valeur
- 0..n « réalisé par » des systèmes
- 0..n « contribue à » des objectifs stratégiques, par ses objectifs produits (la relation existe déjà côté objectif)
- 0..n « priorise » des caractéristiques d'architecture
- 0..n « retient » des technologies et des pratiques : son cadre technologique
- 0..n « a » des versions
- 0..n « spécifie » des initiatives (la relation existe déjà côté initiative)
- 1..1 « a pour propriétaire » une équipe (via une responsabilité)

Le **cadre technologique** est le radar du produit que demande la piste d'architecture. C'est une sélection dans le radar de l'entreprise. Une entrée que le produit retient alors qu'elle n'est pas sur l'anneau `adopt` doit s'expliquer : une décision l'établit, un enabler ou une initiative la met à l'essai, ou une dérogation la couvre.

#### Proposition de valeur

Ce qu'un produit promet à un segment : les jobs qu'il aide à accomplir, les irritants qu'il soulage, les gains qu'il crée. C'est la moitié gauche du Value Proposition Canvas, la moitié droite étant le segment et ses jobs.

Une proposition de valeur a un **statut** : `hypothèse` (formulée en atelier), `validée` ou `invalidée` (confrontée à des utilisateurs). La fiche demande de tester vite les hypothèses, et le statut dit où l'on en est.

Relations :
- 1..1 « portée par » un produit
- 1..n « cible » des segments
- 1..n « répond à » des jobs, chacun avec les irritants soulagés et les gains créés

Les soulagements et les créateurs de gains sont des valeurs portées par le lien, comme la valeur de départ et la cible sur le lien entre un objectif et son indicateur. Quatre concepts de plus auraient pesé lourd.

#### Version

Un incrément daté d'un produit. Une version a une **nature**, `MVP` ou `release`, et une **date** ou une période.

Le métamodèle dit déjà qu'une version est le pendant, côté produit, d'un jalon. La définir permet de répondre à deux questions de la piste d'architecture : quels enablers sont planifiés dans quelle version, et quel état de l'architecture cette version suppose.

Relations :
- 1..1 « appartient à » un produit
- 0..1 « suit » une version précédente
- 0..n « contient » des enablers
- 0..n « livre » des jalons (la relation existe déjà côté jalon)

L'architecture cible qui sort d'un Scoping 360 n'a pas besoin d'un concept. Ce sont les membres `déclaré` du plateau qu'atteint le jalon livré par la version, et la décision qui établit ce plateau.

### Paquetage Organisation : un concept, deux attributs

#### Interaction

Un lien à part entière entre **deux équipes** et **un mode** (`collaboration`, `x-as-a-service`, `facilitating`), avec un **objet** : ce sur quoi elles interagissent.

Aujourd'hui, le mode est l'attribut d'une relation entre équipes. Les trois raisons qui ont fait de la [Responsabilité](metamodele-ea.md#responsabilité) un concept valent ici aussi. L'interaction change à son propre rythme. Elle appartient à un plateau : l'atelier Team Topologies cartographie les interactions actuelles, puis les interactions cibles. Enfin, son absence est quelque chose qu'une règle peut détecter, par exemple entre deux équipes dont les systèmes dépendent l'un de l'autre.

Relations :
- 2..2 « relie » des équipes
- 0..n « porte sur » des éléments (l'API fournie, le système repris ensemble)

#### Mission et engagements d'une équipe

Deux attributs sur [Équipe](metamodele-ea.md#équipe) : sa **mission** en une phrase, et ses **engagements** envers les autres équipes (ce qu'elle fournit, dans quels délais, comment la joindre). Avec eux, la *Team API* devient une [vue](#vues-et-contrôles-ajoutés) calculée.

### Paquetage Gouvernance : deux concepts, trois concepts étendus

#### Caractéristique d'architecture

Une qualité qu'un système doit garder pendant qu'il évolue : temps de réponse, tenue à la charge, opérabilité, sécurité, facilité de modification. C'est une donnée de référence de l'entreprise, comme une technologie : chaque caractéristique est définie une fois, pour que deux équipes qui parlent de « résilience » parlent de la même chose.

Le métamodèle cite l'exigence non fonctionnelle sans la définir. Une exigence non fonctionnelle est une caractéristique, assortie d'un niveau attendu et d'un périmètre. Ce niveau et ce périmètre sont justement ce que porte une fonction de fitness.

Relations :
- 0..n « priorisée par » des produits (les caractéristiques que l'équipe a choisi de protéger)
- 0..n « protégée par » des fonctions de fitness
- 0..n « citée par » des décisions (dans leurs critères de choix)

#### Risque

Un événement redouté, relevé en atelier, et ce que l'équipe a décidé d'en faire. Le Scoping 360 ouvre un tableau des risques au début du cadrage et le revoit à la fin.

Un risque a un **traitement**, repris de ce tableau : `résolu`, `pris en charge`, `accepté` ou `atténué`.

Relations :
- 0..n « porte sur » des éléments
- 0..1 « pris en charge par » une équipe
- 0..n « traité par » des décisions, des enablers, des règles ou des fonctions de fitness

Aujourd'hui, le risque est un texte libre sur la règle. La règle pourrait nommer le risque qu'elle prévient. C'est la proposition la moins sûre des neuf (voir la [question 5](#questions-pour-le-groupe)).

#### Fonction de fitness : ce qui change

- **Le lien vers une règle devient facultatif.** Une fonction de fitness vérifie des règles, protège des caractéristiques, ou les deux. Elle fait au moins l'un des deux. Une fonction écrite par une équipe pour son produit n'a plus besoin qu'une règle d'entreprise existe d'abord.
- **Une relation « porte sur »** des éléments (un produit, un contexte borné, un système). Quand la fonction vérifie une règle, le périmètre vient de la règle. Sinon, il faut le dire.
- **Trois valeurs sur le lien vers l'indicateur**, au lieu d'un seuil : la **valeur de référence** (mesurée au départ), la **cible** (le niveau à atteindre et à tenir) et le **seuil d'échec** (le niveau à ne pas franchir). Le seuil est `fixe` ou `dynamique`, c'est-à-dire fonction du contexte, comme une cible de performance qui dépend de la charge.
- **Le verdict garde la valeur mesurée**, pour que le tableau de suivi montre une tendance.

La distinction entre atomique et holistique n'a pas besoin d'attribut : une fonction qui protège une seule caractéristique est atomique, une fonction qui en protège plusieurs est holistique.

#### Décision : ce qui change

- **déclencheur** : sa nature (`fonctionnalité`, `contrainte technique`, `problème de production`, `intention d'architecture`), et une relation 0..n « déclenchée par » vers l'élément en cause quand le modèle le connaît : un enabler, un risque, le verdict d'une fonction de fitness.
- **critères de choix** : ce sur quoi les alternatives sont comparées. Un critère peut nommer une caractéristique d'architecture.
- **à décider avant le** : le dernier moment responsable, propre à chaque décision.
- **date de proposition**, en plus de la date de décision.
- relation 0..n « éclairée par » des enablers de nature `spike`.

Avec les deux dates, la grille de la fiche (impact d'une mauvaise décision contre temps passé à décider) se calcule. L'impact vient de la réversibilité et de la portée. Une décision `sens unique` prise en deux jours sans consultation est téméraire ; une décision `double sens` restée `proposée` six semaines est trop prudente.

#### Pratique : ce qui change

- **contexte favorable** et **contexte défavorable** : quand la pratique marche, et quand elle échoue. Les fiches Job-to-be-Done et Value Proposition Canvas les donnent déjà.
- relation 0..n **« produit »** des types d'éléments : ce que l'exécution de la pratique laisse dans le modèle.

La seconde relation rend la pratique vérifiable. Si une équipe déclare suivre la pratique ADR et qu'aucune décision n'a été consignée par elle depuis un an, la déclaration ne tient pas. Le métamodèle demande déjà que chaque entrée du radar soit « réellement utilisée ».

Un membre `déclaré` d'un plateau pourrait aussi nommer la pratique dont il est issu. On saurait alors que telle architecture cible sort de tel cadrage, sans modéliser l'atelier lui-même.

### Paquetage Transformation : un concept

#### Enabler

Un élément du backlog d'un produit qui prépare l'architecture dont les prochaines fonctionnalités auront besoin. Un enabler a une **nature** :

| Nature | Sens | Se termine par |
|---|---|---|
| `spike` | une étude : l'équipe ne sait pas encore, et teste (un PoC, une mesure) | une réponse, qui éclaire une décision |
| `story technique` | une construction | un changement de l'architecture |

Un enabler a aussi un **état**, `ouvert` ou `terminé`, lu dans le backlog.

L'enabler est à la version ce que l'initiative est au plateau, à une échelle plus petite. Il vit dans le backlog de l'équipe, et le métamodèle le référence par l'identifiant qu'il y porte. Les fonctionnalités, elles, restent hors du modèle.

Relations :
- 1..1 « appartient à » un produit
- 0..1 « planifié dans » une version
- 0..n « éclaire » des décisions (pour un `spike`)
- 0..n « met à l'essai » des technologies et des pratiques
- 0..n « contribue à » des initiatives
- 0..n « résorbe » des dérogations
- 0..n « rétablit » des fonctions de fitness (celles dont le verdict est `non conforme`)
- 0..n « traite » des risques
- 0..n « touche » des éléments

Un élément de backlog qui n'a aucune de ces relations est une tâche comme une autre, et le métamodèle l'ignore. Cette limite garde le modèle à distance d'un outil de gestion de projet, ce que le métamodèle [refuse d'être](metamodele-ea.md#ce-que-ce-métamodèle-nest-pas).

### Architecture intentionnelle et design émergent

La piste d'architecture repose sur cette distinction. Elle se lit dans le métamodèle sans concept nouveau.

L'architecture intentionnelle, ce sont les principes, les règles, les patterns `éprouvé`, le radar et les membres `déclaré` d'un plateau cible. Les règles `must` sont les « règles fortes » de la fiche. Ce qu'aucune règle ne contraint est la zone laissée ouverte.

Le design émergent se voit à trois endroits : les éléments `extrait` de l'existant que personne n'avait déclarés, les décisions de portée `équipe`, et les patterns `candidat` proposés par une équipe.

La zone de dialogue, c'est le moment où les deux se rencontrent. Un élément extrait contredit un élément déclaré, et une décision tranche. Une équipe demande une dérogation. Un pattern `candidat` devient `éprouvé`, et le design émergent d'une équipe devient l'architecture intentionnelle de toutes.

### Vues et contrôles ajoutés

Cinq vues calculées, à ranger avec le radar technologique et le registre de la dette :

| Vue | Contenu | Pratique |
|---|---|---|
| Tableau de suivi des fonctions de fitness | pour un produit : chaque fonction, sa valeur de référence, sa cible, son seuil d'échec, ses dernières mesures, et l'enabler ou la dérogation qui traite un échec | fonctions de fitness |
| Backlog d'architecture | les enablers d'un produit par version, avec ce que chacun prépare | piste d'architecture |
| Cadre technologique du produit | les technologies et pratiques retenues par le produit, sur leur anneau | piste d'architecture |
| *Team API* | pour une équipe : mission, engagements, éléments détenus, API de ses systèmes, interactions, pratiques suivies | Team Topologies |
| Canevas de proposition de valeur | pour un produit et un segment : jobs, irritants, gains, et ce que la proposition répond à chacun | Value Proposition Canvas |

Contrôles candidats, à ajouter à la [liste existante](metamodele-ea.md#contrôles-rendus-possibles) :

| Contrôle | Paquetages |
|---|---|
| Chaque produit a exactement un propriétaire et est réalisé par au moins un système du plateau cible | Produit, Organisation, Système |
| Chaque proposition de valeur répond à au moins un job d'un segment qu'elle cible | Produit, Stratégie |
| Aucune proposition de valeur ne reste `hypothèse` au-delà de la période fixée par l'entreprise | Produit |
| Chaque chaîne de valeur sert au moins un job | Stratégie |
| Chaque caractéristique priorisée par un produit est protégée par au moins une fonction de fitness qui porte sur ses éléments | Produit, Gouvernance |
| Chaque fonction de fitness vérifie une règle ou protège une caractéristique | Gouvernance |
| Une fonction de fitness qui évalue un indicateur donne une valeur de référence, une cible et un seuil d'échec | Gouvernance, Stratégie |
| Un produit suit au plus le nombre de fonctions de fitness fixé par l'entreprise (`should`) | Produit, Gouvernance |
| Une fonction de fitness `non conforme` au-delà du délai est traitée par un enabler planifié ou par une dérogation | Gouvernance, Transformation |
| Chaque technologie ou pratique retenue par un produit hors de l'anneau `adopt` est établie par une décision | Produit, Gouvernance |
| Chaque enabler `spike` terminé éclaire au moins une décision | Transformation, Gouvernance |
| Aucune décision ne reste `proposée` après sa date « à décider avant le » | Gouvernance |
| *Rapport :* les décisions classées par impact et par temps passé à décider | Gouvernance |
| Chaque risque `pris en charge` ou `atténué` nomme l'équipe ou l'élément qui le traite | Gouvernance |
| Deux équipes dont les systèmes dépendent l'un de l'autre ont une interaction déclarée | Organisation, Système |
| Les contextes bornés d'une équipe `stream-aligned` réalisent des étapes d'une même chaîne de valeur (`should`) | Organisation, Domaine, Stratégie |
| Une équipe qui suit une pratique détient des éléments du type que cette pratique produit, créés ou revus dans la période fixée par l'entreprise | Organisation, Gouvernance |

## Les sept pratiques comme instances de Pratique

Une fois la relation « produit » ajoutée, les fiches du toolkit se décrivent dans le métamodèle. Les anneaux et les critères de succès restent à fixer par chaque entreprise ; le toolkit ne les donne pas.

| Pratique | Catégorie proposée | Produit |
|---|---|---|
| Architecture Decision Records | décision | des décisions |
| Piste d'architecture | planification | des enablers, le cadre technologique du produit, des décisions, des versions |
| Fonctions de fitness | qualité | des fonctions de fitness, les caractéristiques priorisées par le produit |
| Scoping 360 | cadrage | un produit, une version, des risques, les membres déclarés d'un plateau, et ce que produisent les pratiques qu'il enchaîne |
| Team Topologies | organisation | des équipes, des interactions et des responsabilités dans un plateau cible, la décision qui l'établit |
| Job-to-be-Done | découverte | des segments, des jobs |
| Value Proposition Canvas | découverte | des propositions de valeur |

Le manifeste de la Continuous Architecture jouerait alors le rôle des principes que ces pratiques « servent ». Ce rapprochement n'a pas été vérifié principe par principe.

## Exemple : Lendwell, suite

L'exemple prolonge celui du [métamodèle](metamodele-ea.md#exemple--lendwell-un-prêteur-fictif). Lendwell est fictif, et tout ce qui suit l'est aussi.

| Élément | Contenu |
|---|---|
| Segment *ParticuliersEmprunteurs* | a le job ci-dessous |
| Job « Quand une dépense imprévue arrive, je veux savoir tout de suite si je peux emprunter, pour décider sans attendre » | `fonctionnel` ; irritant : attendre une réponse plusieurs jours ; gain : une réponse pendant la visite sur le site ; regroupé dans le sous-domaine *Instruction* ; servi par la chaîne de valeur « Prêter à un particulier » |
| Produit *CréditEnLigne* | vision : « un crédit à la consommation demandé et décidé en une visite » ; propriétaire : l'équipe *Décision* ; réalisé par *MoteurDeDécision* ; priorise les caractéristiques « temps de réponse » et « opérabilité » ; retient Kafka (`adopt`) |
| Proposition de valeur « Une réponse en dix minutes » | portée par *CréditEnLigne* ; cible *ParticuliersEmprunteurs* ; répond au job, soulage l'attente ; `hypothèse` |
| Fonction de fitness « décision-en-dix-minutes » | protège « temps de réponse » ; porte sur *MoteurDeDécision* ; évalue *DélaiDeDécision* : référence 41 %, cible 80 %, seuil d'échec 41 % (ne jamais repasser sous le point de départ) ; ne vérifie aucune règle |
| Version *2027.1* | `release`, premier trimestre 2027 ; livre le jalon « Règles de scoring migrées » d'INIT-012 |
| Enabler « Mesurer le délai de bout en bout des événements de scoring » | `spike` ; planifié dans *2027.1* ; éclaire la décision à prendre sur le remplacement de l'appel synchrone |
| Enabler « Remplacer l'appel *ConsultationScore* par un abonnement aux événements » | `story technique` ; résorbe DER-004 ; contribue à INIT-012 ; touche le connecteur visé par la dérogation |
| Risque « Les règles migrées décident autrement que le scoring historique » | porte sur *MoteurDeDécision* ; `pris en charge` par l'équipe *Décision* |
| Interaction *Décision* – *Plateforme* | `x-as-a-service` ; porte sur *HubNotifications* |

La chaîne se lit de bout en bout. Un particulier attend une réponse rapide. Le produit le lui promet, et une fonction de fitness mesure si la promesse tient. Un spike lève une incertitude avant une décision, puis une story technique supprime la dérogation qu'une décision précédente avait accordée.

## Ce que la proposition laisse dehors

- **Le contenu du backlog** : fonctionnalités, stories, story map, cartes de test. Seuls les enablers sont référencés.
- **La recherche utilisateur** : personas, parcours, entretiens, impact mapping. Le segment et le job en sont le résumé qu'un architecte doit pouvoir retrouver.
- **Les personnes** : rôles individuels, matrice de compétences, stabilité des équipes, règles de vie d'équipe. Le métamodèle n'est pas un organigramme.
- **L'atelier lui-même** : date, participants, déroulé. Un compte rendu s'en charge, et le modèle ne garde que ce que l'atelier a produit.
- **Les événements métier et le langage omniprésent** : ils restent dans le modèle de domaine. La vue entreprise les voit déjà à travers les schémas échangés et les API.
- **Les symptômes de delivery** : ils sont écrits dans le contexte de la décision qui établit l'organisation cible.
- **Le kit de communication** de la piste d'architecture.

## Ce qui changerait dans le métamodèle

Si le groupe retenait tout :

- le tableau des paquetages gagnerait une ligne, et le total passerait à trente-six concepts ;
- les conventions mentionneraient une troisième portée ;
- la liste des éléments sur lesquels une [responsabilité](metamodele-ea.md#responsabilité) peut porter s'allongerait du produit, de la caractéristique d'architecture et du risque ;
- les sections Décision, Fonction de fitness, Pratique, Équipe, Chaîne de valeur et Jalon seraient retouchées ;
- la correspondance avec ArchiMate recevrait de nouvelles lignes. Les rapprochements évidents sont Produit avec *Product*, Segment avec *Stakeholder*, Risque avec *Assessment*, Version avec *Deliverable*. Ils restent à vérifier ;
- le diagramme `metamodele-ea.svg` et le tableau de navigation du [README](README.md) seraient à refaire.

## Questions pour le groupe

1. **Une troisième portée.** Le produit est-il une portée à part, entre l'entreprise et le contexte borné ? L'alternative est de ranger Produit et Version dans Transformation, et Proposition de valeur dans Stratégie.
2. **Job et sous-domaine, ou job et capacité.** La fiche dit que les jobs regroupés font apparaître les domaines. La proposition relie donc le job au sous-domaine. Le relier à la capacité métier serait plus direct pour ceux qui partent d'une carte des capacités.
3. **Jusqu'où modéliser le canevas.** Irritants et gains sont ici des listes sur le job. En faire des concepts permettrait de vérifier que chaque irritant important est soulagé. Cela coûte quatre concepts.
4. **Une fonction de fitness sans règle.** La proposition l'autorise. Le métamodèle d'origine tient à ce que toute vérification remonte à un principe. Faut-il plutôt demander à l'équipe d'écrire une règle de portée `équipe` ?
5. **Le risque.** Concept, ou texte dans le contexte d'une décision ? Le tableau ROAM du Scoping 360 plaide pour le concept. La taille du métamodèle plaide contre.
6. **Flux de valeur et chaîne de valeur.** Le glossaire du toolkit définit le flux de valeur comme toutes les étapes nécessaires à la réalisation d'un produit, qu'elles créent ou non de la valeur. Le métamodèle définit la chaîne de valeur comme une suite de capacités. Team Topologies aligne les équipes sur le premier. Parle-t-on de la même chose ?
7. **L'enabler et la frontière avec la gestion de projet.** La règle proposée (un enabler doit toucher un élément du modèle) suffit-elle à tenir cette frontière ?
8. **Les concepts que les pratiques ne touchent pas.** Aucune pratique ne produit de schéma ni de lignage. Faut-il alléger le paquetage Données, ou proposer au toolkit les pratiques qui manquent ?
9. **Vocabulaire.** *Job*, *enabler*, *spike* et *MVP* sont gardés en anglais, comme dans les fiches. Cette question rejoint la question 12 du métamodèle.
10. **La fiche Job-to-be-Done est en brouillon.** Faut-il attendre sa publication avant d'en tirer des concepts ?
