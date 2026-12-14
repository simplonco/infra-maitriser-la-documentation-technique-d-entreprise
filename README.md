---
title: "Maîtriser la Documentation Technique d'Entreprise"
description: "Comprendre les enjeux de la documentation technique en entreprise (GED, RGPD, ITIL), distinguer DAT et MEX, structurer et versionner sa documentation et choisir ses outils (Git, Obsidian, MkDocs, Draw.io)."
show_toc: true
---

## 😎 Introduction

Dans un environnement informatique, la documentation technique joue un rôle essentiel. Elle permet de structurer et de centraliser les informations sur l’infrastructure, les procédures et les bonnes pratiques afin d'assurer une gestion efficace des systèmes d’information.  
Une documentation bien réalisée **facilite la maintenance, la sécurité et la transmission des connaissances** au sein des équipes IT.

L’objectif de cette ressource est de te permettre de **comprendre l’importance de la documentation technique, de savoir quels types de documents sont indispensables, et d’apprendre à structurer et centraliser ces informations pour une gestion optimale du SI**.

![](images/documentation-technique-introduction.png)

_Image : https://itsocial.fr/_

## 🎯 Objectifs

- ✅ **Comprendre l'importance de la documentation technique** et son rôle dans la gestion d’un Système d’Information (SI).
- ✅ **Identifier les différents types de documents** utilisés en entreprise, notamment le **Dossier d’Architecture Technique (DAT)** et le **Manuel d’Exploitation (MEX)**.
- ✅ **Structurer et organiser efficacement une documentation** pour assurer son accessibilité, sa clarté et sa pérennité.
- ✅ **Utiliser des outils adaptés** pour rédiger, versionner et naviguer dans la documentation.
- ✅ **Mettre en place un workflow documentaire** clair et efficace, facilitant la collaboration et l’évolution des documents.

**En bref, cette ressource te permettra d’acquérir des compétences essentielles pour gérer la documentation IT comme un pro, et ainsi garantir la continuité et l’efficacité des systèmes d’information**.

## 📚 La gestion documentaire

Avant de plonger dans le vif du sujet et d’examiner la documentation technique que tu seras amené à rédiger ou à utiliser tout au long de ta carrière, il est essentiel de prendre un peu de recul.

Comprendre comment les informations sont gérées dans une entreprise (ou du moins, comment elles **devraient** l’être 😁), te permettra d’adopter de bonnes pratiques dès le départ.

### Le stockage de l'information

Quand on parle de **stockage de l’information**, l’image qui vient immédiatement à l’esprit est celle de fichiers enregistrés sur un serveur, dans le cloud ou sur un disque dur, et pourquoi pas sur papier, même si la tendance est clairement à la dématérialisation.

Mais en réalité, la question du stockage en entreprise est bien plus vaste et stratégique qu’il n’y paraît.

Une entreprise produit une quantité impressionnante de données au quotidien : documentation technique pour les équipes IT, rapports de projet, bases de données, e-mails, informations clients et fournisseurs, commandes, dossiers RH… Bref, un flux constant d’informations qui, s’il n’est pas bien organisé, peut vite se transformer en un cauchemar ingérable.

Gérer efficacement cette documentation ne se limite pas à simplifier le travail des équipes. Il s’agit aussi d’une **obligation légale et réglementaire**.  
Les entreprises doivent s’assurer que l’accès aux informations est structuré, sécurisé et conforme aux normes en vigueur.

Une mauvaise gestion documentaire peut entraîner des pertes de données, des erreurs coûteuses et même des sanctions en cas de non-respect des règles.

#### Le RGPD
Un des textes les plus emblématiques en matière de gestion et de protection des données est le **[RGPD](https://fr.wikipedia.org/wiki/R%C3%A8glement_g%C3%A9n%C3%A9ral_sur_la_protection_des_donn%C3%A9es) (Règlement Général sur la Protection des Données).**

En Europe, ce règlement impose un cadre strict sur la gestion des données personnelles, obligeant les entreprises à mettre en place des mécanismes de contrôle rigoureux.

Concrètement, cela signifie **garantir un stockage sécurisé**, respecter des **durées de conservation précises**, **contrôler les accès** et assurer une **traçabilité des modifications**.

L’objectif est double : protéger les informations sensibles et garantir leur intégrité.

Ce qui peut surprendre, c’est l’ampleur des données concernées par le RGPD. On ne parle pas seulement de coordonnées clients, mais de tout ce qui pourrait, de près ou de loin, identifier une personne.

#### La GED
Pour se conformer à ces exigences, les entreprises s’appuient sur des solutions logicielles permettant d’identifier, de classer et de gérer efficacement ces données.

La **gestion électronique des documents** (GED), ou **Electronic Document Management** (EDM) en anglais, désigne un ensemble de processus et d’outils permettant d’organiser et de gérer efficacement les documents électroniques au sein d’une organisation.

Ce terme fait à la fois référence à une **méthodologie** et aux **logiciels** dédiés à cette tâche.

L’objectif principal de la GED est d’assurer un accès rapide, structuré et sécurisé aux documents. Elle repose sur plusieurs mécanismes clés : l’**acquisition** des documents (par exemple, la numérisation de documents papier), l’**indexation** et le **classement**, le **stockage** et la gestion des versions, le contrôle des **droits d’accès**, ainsi que la **consultation** et la recherche d’informations.

Ces mécanismes permettent de faciliter le cycle de vie des documents.

##### Le cycle de vie d’un document dans un système GED

Un document suit différentes étapes tout au long de son existence.

Dès sa création, il doit être correctement géré pour éviter qu’il ne se perde dans un amas de fichiers mal organisés.

✨ Tout commence par **l’acquisition** : chaque jour, de nouveaux documents apparaissent dans une entreprise. Il peut s’agir d’un rapport généré automatiquement, d’une procédure rédigée par un administrateur, ou encore d’un fichier scanné après une réunion. Dès leur création, ces documents doivent être stockés au bon endroit pour éviter toute dispersion et garantir leur accessibilité future.

✨ Ensuite vient **le classement et l’indexation**. Un document mal organisé est un document perdu. Pour pallier ce problème, un bon système de classification est indispensable. Celui-ci peut être structuré par **type de document, projet ou service**, et couplé à un moteur de recherche afin de retrouver l’information.

✨ Le stockage seul ne suffit pas : il faut aussi penser à **la gestion des versions**. Un fichier évolue avec le temps, et sans un suivi rigoureux, on se retrouve rapidement avec des variantes aux noms absurdes comme _rapport_final_V2_definitif_corrige_FINAL.docx_. Une gestion de version bien pensée permet d’éviter l’écrasement accidentel d’informations précieuses et garantit que l’on utilise toujours la bonne version d’un document.

✨ Une fois les documents classés et stockés, se pose la question de **la diffusion et des droits d’accès**. Tous les fichiers ne doivent pas être accessibles à tout le monde. Une mauvaise gestion des permissions peut rapidement devenir une faille de sécurité critique. Qui peut consulter un document ? Qui peut le modifier ? Qui peut le supprimer ? Ces décisions doivent être encadrées par des règles strictes afin d’éviter toute fuite ou modification non autorisée.

✨ Enfin, tout document a une durée de vie limitée. C’est pourquoi il est essentiel de prévoir une phase d’**archivage et de suppression**. Certains documents doivent être conservés à long terme pour des raisons légales ou stratégiques, tandis que d’autres deviennent obsolètes et doivent être supprimés de manière sécurisée. Une politique claire sur la durée de conservation et l’archivage des documents permet d’éviter l’accumulation inutile de fichiers et de garantir la conformité avec les réglementations en vigueur.

## 📘 La documentation technique

Maintenant que tu as une vision plus claire des enjeux auxquels les entreprises sont confrontées en matière de gestion de l’information, il est temps de se concentrer sur ton rôle dans tout cela.

Dans une organisation, chaque collaborateur contribue, à son niveau, à la production et à la gestion de la documentation.  
Que ce soit en déployant un nouveau serveur, en initiant un projet ou en rédigeant une procédure, chaque action doit être accompagnée d’une documentation adaptée.  
Cette dernière doit respecter les mêmes **exigences d’accessibilité, de sécurité et de pérennité** que celles définies par l’entreprise.

Lorsque tu intègreras une entreprise, tu apprendras rapidement comment sont gérés les documents en interne.  
Certains process seront déjà en place, avec des outils dédiés et des règles établies, mais il est toujours utile d’être sensibilisé à ces aspects pour mieux comprendre leur importance et contribuer efficacement à leur amélioration.

De la même manière, tout au long de ta formation, tu seras amené à produire différents types de documents, en particulier dans le cadre des projets d’équipe.  
Une bonne documentation ne sert pas uniquement à répondre aux exigences demandées, elle facilite aussi la collaboration et assure que chaque membre de ton équipe puisse accéder aux informations.

> Cette ressource peut justement t’aider à structurer ton travail et à adopter de bonnes pratiques pour rédiger une documentation claire et accessible.

### Pourquoi documenter ?

Pour bien saisir **l’importance de la documentation technique**, mettons-nous en situation avec quelques exemples concrets.

<details markdown="1">
<summary>Cas n° 1 : Incendie dans un datacenter</summary>

Une entreprise est confrontée à un **incendie dans son datacenter**, entraînant l’indisponibilité d’une partie de son infrastructure. Sans un plan clair, la situation pourrait vite devenir catastrophique. Heureusement, grâce à un **PRA bien documenté** et **stocké en dehors du système à secourir**, l’équipe IT sait exactement quelles actions mener pour restaurer les services sur un site de secours. 
En suivant les procédures établies, elle parvient à relancer les systèmes critiques avec un minimum d’interruption. Merci la documentation !

</details>

<details markdown="1">
<summary>Cas n° 2 : Remplacement d’un firewall</summary>

Un administrateur réseau doit remplacer un firewall vieillissant. Sans documentation, il risque de devoir tout reconfigurer à tâtons, avec un risque élevé d’erreur et de coupure prolongée. Mais grâce à un **rapport détaillé des configurations existantes et une matrice des flux réseau bien tenue**, il peut reproduire fidèlement la configuration et assurer une transition fluide, sans perturber les services.

</details>

<details markdown="1">
<summary>Cas n° 3 : Départ d’un employé clé</summary>

Un administrateur système quitte l’entreprise, et son remplaçant doit immédiatement prendre le relais. S’il n’existe aucune documentation sur les accès et les procédures d’exploitation, il devra tout reconstruire à partir de zéro, perdant un temps précieux et risquant des erreurs critiques. À l’inverse, une documentation claire et à jour lui permet d’être rapidement opérationnel et d’assurer la continuité des services sans accroc.

</details>

En réalité, la documentation technique est bien plus qu’une simple contrainte administrative. Elle garantit la continuité des opérations, facilite la collaboration et réduit les risques liés aux pertes d’informations.

Un bon administrateur ne se contente pas de résoudre les problèmes : il **anticipe** et documente pour éviter qu’ils ne se reproduisent.

> Bref, un(e) admin bien organisé(e), c’est un(e) admin qui documente ! 😛

### Constat

Soyons honnêtes, rédiger et maintenir une documentation technique n’est pas toujours une priorité en entreprise, ni même pour les administrateurs système et réseau.  
Pourtant, c’est un élément clé pour assurer le bon fonctionnement du système d’information et se conformer aux exigences réglementaires.

Beaucoup considèrent cette tâche comme fastidieuse et la repoussent sans cesse… jusqu’au jour où un incident survient.  
C’est à ce moment-là que l’on réalise à quel point l’absence de documentation peut compliquer la résolution d’un problème.

Qui n’a jamais dû intervenir sur un système déployé il y a plusieurs années, sans aucune trace des configurations effectuées ? Sans documentation, chaque intervention devient très compliquée.

On le sait bien : rédiger une documentation **après** coup est une tâche laborieuse. Une fois un projet terminé ou une solution mise en production, on a plus la motivation de documenter et on a plus en tête certains détails.

***La meilleure approche dans ces cas là ?***  
**Documenter en même temps que l’on travaille !**

Prendre des notes en temps réel sur ce qui a été fait, ce qui fonctionne, ce qui a posé problème, les décisions prises, et les sources utilisées permet de garder une trace fiable de chaque étape.

Ensuite, une fois la solution déployée, il suffit de formaliser ces notes et de les organiser pour en faire une documentation exploitable.

Mais même en adoptant cette bonne pratique, une documentation mal structurée peut rapidement devenir un amas de fichiers éparpillés, introuvables, même pour celui qui l’a rédigée.  
Imagine alors le casse-tête pour un collègue qui doit s’y référer !

Pour éviter ce chaos et garantir une documentation réellement utile, **organisation et formalisation** sont les maîtres-mots.

### Rapprochement avec ITIL

Si documenter son travail peut sembler contraignant, il s’agit en réalité d’un **pilier fondamental des bonnes pratiques ITIL**.

Comme tu le sais certainement, **ITIL (Information Technology Infrastructure Library)** est un cadre méthodologique reconnu qui vise à optimiser la gestion des services informatiques, et plusieurs de ses pratiques soulignent l’importance d’une documentation bien structurée.

✨ Prenons par exemple la **pratique de l’amélioration continue**. ITIL insiste sur la nécessité d’un **cycle d’amélioration constant**, et cela passe inévitablement par une documentation rigoureuse. Documenter ce qui fonctionne, identifier les erreurs et proposer des améliorations ne peut se faire efficacement que si l’on dispose d’un historique fiable des configurations et des actions menées.

✨ Autre pratique essentielle : **le contrôle des changements**. Modifier un paramètre réseau, migrer un serveur ou mettre à jour une application sont des actions qui comportent des risques. ITIL recommande une **gestion stricte des changements**, ce qui implique une documentation claire sur chaque modification effectuée, ses impacts potentiels et les procédures de retour arrière en cas de problème. Une documentation incomplète ou inexistante peut transformer un simple changement en un cauchemar opérationnel.

✨ La **gestion de la connaissance** est une autre brique clé d’ITIL qui rejoint totalement notre sujet. Cette pratique met en avant l’importance de **capitaliser sur l’expérience** pour éviter de réinventer la roue à chaque problème. Une documentation bien maintenue permet de centraliser le savoir, d’éviter la perte d’informations critiques (notamment lors du départ d’un collaborateur) et de former efficacement de nouveaux arrivants.

✨ Et pour notre dernier exemple, la **gestion des actifs et des configurations** repose sur l’idée que chaque élément du système d’information doit être suivi et documenté. Que ce soit pour un serveur, un pare-feu, une base de données ou un simple poste de travail, une documentation claire sur la configuration, les mises à jour effectuées et les dépendances entre les composants est indispensable pour assurer une gestion efficace et sécurisée du SI.

En intégrant ces principes à ta propre pratique de la documentation, tu t’inscris directement dans une approche professionnelle et efficace de la gestion des infrastructures informatiques.

> Et devine quoi ? Ces compétences transversales sont très recherchées en entreprise !!.

Dans la suite de cette ressource, nous verrons les différents types de documents que l’on retrouve généralement dans un système d’information, avant de nous intéresser aux méthodes pour organiser et formaliser ces informations. Enfin, nous listerons quelques outils, afin que tu puisses appliquer ces bonnes pratiques dès maintenant.

## 📑 Les types de documents

Avant de se lancer dans la rédaction d’une documentation technique, il est essentiel de se poser une question simple : **quels types de documents sont réellement nécessaires ?**

Il n’existe pas de modèle unique ou de règle universelle en la matière. Tout dépend du **contexte de l’entreprise**, du **public cible** et des **besoins spécifiques** liés au système d’information.

> Une bonne approche consiste à se poser la question suivante :
>
> **Si tu intégrais cette entreprise aujourd’hui, quels documents t’aideraient à comprendre rapidement le fonctionnement du système dans lequel tu vas évoluer ?**

Si certaines informations essentielles manquent, c'est probablement un bon indicateur des documents à produire. 😉
{:.alert-info}

L’objectif principal d’une documentation technique est donc de capturer des informations stratégiques sur l’infrastructure et les systèmes en place.

Ce que nous allons voir ici n’est pas une liste exhaustive, mais une suggestion des documents les plus couramment rencontrés en entreprise et ceux que tu pourrais être amené à rédiger dans ton quotidien professionnel.

---

### Le Dossier d'Architecture Technique (DAT)

Le **Dossier d’Architecture Technique (DAT)** est un document (ou un ensemble de documents) qui décrit **l’architecture technique** d’un système d’information. Son rôle est de **formaliser et documenter** les choix technologiques, les infrastructures, les composants matériels et logiciels ainsi que les règles de gestion associées.

Ce dossier apporte une réponse claire à la question : **“Pourquoi et comment le SI est construit ?”**.

Il sert de référence aux architectes, ingénieurs systèmes et responsables IT pour comprendre la structure du système et ses interactions.

Selon la taille et la complexité de l’infrastructure, il peut s’agir d’un **document unique** (approche centralisée, adaptée aux petites infrastructures) ou d’un **ensemble de documents spécialisés** (approche modulaire, utilisée pour les SI complexes) couvrant des domaines spécifiques comme le réseau, la virtualisation, la sécurité ou la supervision.

Exemple :

- **DAT Général** → Synthèse globale de l'architecture
- **DAT Réseau** → Détails sur les vlan, pare-feu, VPN, SD-WAN …
- **DAT Virtualisation** → Gestion des hyperviseurs, clusters, stockage …
- **DAT Sécurité** → Gestion des accès, chiffrement, IDS/IPS …
- **DAT Supervision** → Outils et procédures de surveillance/logging …
- **PRA/PCA** → Documents spécifiques à la continuité/reprise d'activité

Les types de document susceptibles d'appartenir au DAT sont les suivants :

- **Des schémas d’architecture** représentant la structure globale du SI, les flux entre services et les relations entre les composants :
	- Schéma de l'architecture réseau (VLAN, pare-feu, équilibrage de charge ...)
	- Schéma de l'architecture système (serveurs, clusters, virtualisation ...)
	- Cartographie applicative (flux entre les services, API, bases de données ...)
- **Des tableaux de synthèse** listant les équipements, les versions logicielles, les dépendances et les règles de gestion :
	- Liste des serveurs (nom, rôle, OS, IP, localisation ...)
	- Matrice des flux réseau (source, destination, protocole, port)
	- Liste des technologies utilisées (OS, hyperviseurs, bases de données, solutions de sauvegarde ...)
- **Des descriptions techniques** expliquant et justifiant les choix d’architecture :
	- Explication du choix des technologies (Docker vs VM, On-Prem vs Cloud)
	- Justification des configurations réseau (ex : vlan et segmentation)
- **Des plans de continuité d’activité (PCA/PRA)** définissant les mesures à prendre en cas de sinistre ou d’incident majeur :
	- Architecture de réplication des données
	- Plan de bascule en cas de panne majeure
- **Des matrices de sécurité** indiquant les niveaux d’accès, les stratégies de chiffrement et les permissions utilisateur :
	- Gestion des accès par rôle (RBAC)
	- Liste des comptes de service et autorisations

---

### Le Manuel d’Exploitation (MEX)

Le **Manuel d’Exploitation (MEX)** est quant à lui un document **opérationnel**, destiné aux équipes qui assurent l’exploitation, la maintenance et la supervision du système informatique au quotidien.

Il s’adresse aux **administrateurs systèmes et réseaux, équipes support, techniciens d’exploitation et spécialistes en cybersécurité**.

Son objectif principal est de répondre à la question : **"Comment le SI fonctionne-t-il au quotidien ?"**. Contrairement au DAT, qui décrit la structure globale du système, le MEX fournit des **procédures détaillées et des bonnes pratiques** pour garantir son bon fonctionnement et sa disponibilité.

Le MEX est un **document vivant**, régulièrement mis à jour pour refléter les évolutions de l’infrastructure et des méthodes d’exploitation.

On y retrouve généralement :

- **Des procédures d’exploitation** décrivant étape par étape les tâches récurrentes :
	- Démarrage et arrêt des serveurs et services
	- Procédures de sauvegarde et de restauration
	- Planification et exécution des mises à jour système
- **Des tableaux de supervision** listant les métriques clés à surveiller :
	- Liste des alertes critiques et actions associées.
	- Matrice de seuils de supervision (CPU, RAM, espace disque).
- **Des workflows opérationnels** illustrant les processus de gestion des incidents et des demandes de support :
	- Workflow de gestion des incidents
	- Cycle de mise en production d'une application
- **Des fiches de dépannage** fournissant des guides rapides pour diagnostiquer et résoudre les problèmes courants :
	- Problèmes réseau courants et solutions
	- Guide de réinitialisation des services critiques
- **Un calendrier de maintenance** indiquant les cycles de mises à jour, les tests de reprise d’activité et les opérations de supervision.
- **Une base de connaissances (KB)** recensant les retours d’expérience et les solutions appliquées à des incidents passés :
	- Historique des incidents et solutions appliquées
	- FAQ interne pour les administrateurs système
- **Un journal des accès et de la sécurité**, afin d'assurer la traçabilité des actions et la gestion des comptes privilégiés :
	- Liste des comptes administrateurs et droits associés
	- Historique des connexions SSH et actions critiques

---

### DAT vs MEX

Il est important de bien distinguer ces deux approches documentaires, qui répondent à des besoins différents mais complémentaires.

- **Le DAT** est un document de **conception et de structuration**. Il décrit l’architecture globale du SI et les choix technologiques.
- **Le MEX** est un document **opérationnel et pratique**. Il détaille comment administrer et maintenir le SI au quotidien.

Prenons un exemple concret :

- Le **DAT** décrit la **topologie réseau** et justifie les choix de segmentation VLAN et de règles de pare-feu.
- Le **MEX** fournit les **procédures pour modifier les règles de pare-feu, gérer les incidents réseau et appliquer les mises à jour**.

Un bon administrateur système doit être capable de naviguer entre ces deux documents : le DAT pour comprendre la structure générale du SI et le MEX pour savoir comment interagir avec celui-ci au quotidien.

Dans la suite de cette ressource, nous allons explorer comment structurer efficacement ces documents et les outils qui peuvent être utilisés pour faciliter leur gestion et leur mise à jour.

## 📝 Organiser sa documentation

On pourrait classer cette partie en 2 sous parties : **le fond** et **la forme**.

### Le fond

#### Centraliser les informations

Une documentation technique bien rédigée ne sert à rien si elle n’est pas accessible à ceux qui en ont besoin.

La **centralisation** de la documentation est indispensable pour garantir la **disponibilité des informations en toutes circonstances**.  
Une documentation efficace doit être accessible **à tout moment, depuis n’importe quel endroit**, tout en étant **protégée contre les accès non autorisés**.

Une entreprise qui ne centralise pas ses informations prend le risque de perdre des données, de ralentir ses processus et d’augmenter les erreurs liées à des informations non mises à jour ou inaccessibles.
{:.alert-info}

---

#### Gérer les droits d’accès : Qui peut voir quoi ?

Une documentation bien organisée ne signifie pas pour autant qu’elle doit être accessible à tout le monde sans distinction.  
Tout le monde n’a **pas besoin** (ni ne doit) voir l’ensemble des documents techniques d’une entreprise. Il est essentiel de **gérer les droits d’accès de manière granulaire**, en fonction des rôles et responsabilités de chacun.

Prenons un exemple concret :

- **Un administrateur système** a besoin d’un accès complet à la documentation réseau et serveur.
- **Un développeur** peut consulter la documentation sur les API et le fonctionnement des applications, mais il n’a pas besoin des configurations des pare-feu.
- **Un consultant externe** peut accéder aux guides utilisateurs, mais il ne doit pas voir les schémas détaillés de l’infrastructure.

Attribuer les bons droits d’accès dès le début permet d'éviter qu’un collaborateur se retrouve bloqué face à une information essentielle, ou au contraire, qu’il accède à des données sensibles qui ne le concernent pas.

---

#### Une documentation vivante : mise à jour et maintien

Une **documentation obsolète est inutile** et peut même devenir dangereuse. Si elle ne reflète pas l’état **réel** de l’infrastructure et des procédures, elle risque d’induire des erreurs coûteuses.

Lorsqu’une modification est apportée à un système – qu’il s’agisse d’un changement de configuration, d’une mise à jour ou de l’ajout d’un nouvel élément – il faut que ces changements soient documentés **immédiatement**. Un simple oubli peut entraîner une perte d’informations qui compliquera la gestion des incidents ou des évolutions futures.

Prenons un cas concret : un administrateur modifie une règle sur un pare-feu en urgence pour répondre à un problème de connexion sur une application métier. Deux mois plus tard, un autre administrateur doit diagnostiquer un problème similaire, mais il n’a **aucune trace** de la modification précédente. Résultat : perte de temps, prise de décision approximative et potentiellement un impact business non négligeable.

---

#### Processus de validation et mise à jour

Si chacun rédige une documentation de son côté et la publie directement, comment être certain qu’elle est correcte et à jour ? Comment éviter d’avoir plusieurs versions contradictoires d’un même document ?

L’organisation d’un processus de validation permet de garantir la **cohérence et la fiabilité** des informations.

Les bonnes questions à se poser sont :  
✨ Qui peut modifier la documentation ?  
✨ Qui valide les mises à jour avant publication ?  
✨ Comment assurer une relecture et une correction régulières ?

Dans le cycle de vie d’une information, plusieurs étapes doivent normalement être respectées :

1. **Rédaction de la modification** (ex : mise à jour d’une procédure serveur)
2. **Relecture et validation** par un collègue ou un responsable IT
3. **Ajout au référentiel central** avec indication de l’auteur et de la date de modification
4. **Notification aux équipes concernées** pour s’assurer qu’elles prennent en compte la mise à jour

---

#### Le versionning : historique des modifications

Un bon système documentaire doit intégrer une **gestion des versions** pour suivre les évolutions de la documentation et permettre de revenir en arrière en cas d’erreur.

L’historique des modifications permet de :

- Comprendre l’évolution des procédures et configurations
- Identifier **qui a modifié quoi et quand**
- Revenir à une version précédente si une modification pose problème

En centralisant la documentation, en sécurisant les accès, en mettant en place un workflow de validation et en historisant les modifications, on garantit une documentation **fiable, accessible et réellement utile** pour l’entreprise et ses collaborateurs.
{:.alert-info}

#### Organisation et arborescence de la documentation

Une arborescence claire permet à chacun de retrouver rapidement les informations dont il a besoin sans perdre de temps.

Un des défis majeurs est que **certains documents pourraient appartenir à plusieurs catégories**.

Par exemple, une matrice des flux réseau peut être classée à la fois dans la documentation d’architecture et dans la sécurité.

Pour éviter une multiplication des versions et garantir une organisation efficace, il faut trouver un **compromis entre accessibilité et classification cohérente**.

Exemple d'organisation de la documentation avec classification par type de documents :

```text
📂 Documentation IT
 ├── 📐 Dossier d'Architecture Technique (DAT)
 │   ├── Descriptions techniques
 │   │   ├── Rapports de configuration
 │   │   ├── Descriptifs matériels
 │   │   └── Documentation technique
 │   ├── Schémas et diagrammes
 │   │   ├── Schémas de topologie réseau
 │   │   ├── Matrices de flux réseau
 │   │   ├── Schémas d'implantation des équipements
 │   │   ├── Schémas de virtualisation et stockage
 │   │   └── Cartographie des applications
 │   ├── Conventions et standards
 │   │   ├── Convention de nommage (physique, logique)
 │   │   └── Convention d'adressage (machines, IP, VLAN)
 │
 ├── 🔑 Sécurité et Conformité
 │   ├── PSSI Globale
 │   ├── PSSI thématique
 │   │   ├── Politique de gestion des accès (IAM, RBAC, MFA)
 │   │   └── Politique de chiffrement des données
 │   ├── Gestion des risques et audits
 │   │   ├── Analyse de risques et plan d’action
 │   │   ├── Documentation socle de sécurité (ANSSI, BSI, Microsoft Security Baseline, CIS, NIST ... )
 │   │   └── Conformité, normes et audits (ISO 27001, ITIL, RGPD ...)
 │   ├── Plan de continuité et reprise d’activité
 │   │   ├── Plan de reprise après sinistre (PRA)
 │   │   ├── Plan de continuité d’activité (PCA)
 │   │   ├── Stratégie de sauvegarde et restauration
 │   │   └── Test et simulation de crise
 │
 ├── 📏 Exploitation et Supervision (MEX)
 │   ├── Procédures d’exploitation
 │   │   ├── Démarrage et arrêt des services
 │   │   ├── Plan de maintenance régulière
 │   │   ├── Gestion des incidents et escalade
 │   │   └── Procédures de mises à jour et correctifs
 │   ├── Tableaux de supervision et indicateurs
 │   │   ├── Seuils d’alerte (CPU, RAM, stockage…)
 │   │   └── Matrice des niveaux de criticité des incidents
 │   ├── Scripts et Automatisations
 │   │   ├── Scripts de monitoring et alertes
 │   │   ├── Automatisation des tâches d’administration
 │   │   └── Scripts d’optimisation des performances
 │
 ├── 📚 Documentation Applicative
 │   ├── Architecture logicielle et bases de données
 │   ├── Déploiement et configurations
 │   │   ├── Documentation des environnements Dev/Test/Prod
 │   │   ├── Configuration des bases de données
 │   │   └── Documentation API et interconnexions
 │   ├── Plans de rollback et tests de charge
 │   └── Matrices des flux applicatifs
 │
 ├── 📜 Gouvernance et Organisation
 │   ├── Règles de gestion documentaire
 │   │   ├── Workflow de validation des documents
 │   │   ├── Convention de nommage des fichiers
 │   │   └── Plan d’archivage et cycle de vie documentaire
 │   ├── Versioning et historisation des modifications
 │   └── Gestion des droits d’accès aux documents
 │
 ├── 📦 Projets  
 │   ├── Projet_1 
 │   │   ├── Cahier_des_charges  
 │   │   ├── Spécifications_techniques 
 │   │   ├── Planning_projet
 │   │   ├── Equipe
 │   │   └── Réunions_suivi
 │
 ├── 🔍 Base_de_connaissances (KB)  
 │   ├── Catégorie Serveurs
 │   ├── Catégorie Réseau
 │   └── Catégorie Applications
 │
 └── 🎓 Documentation_Utilisateurs  
 │   ├── Guides_utilisateur
 │   ├── FAQ 
 │   ├── Tutoriels
 │   └── Formation
 │
 📂 Ressources et Modèles
 ├── 📓 Templates
 │   ├── Modèle de matrice des flux
 │   ├── Modèle de procédure
 │   ├── Modèle de compte rendu de reunion
 │   └── Modèle de Base de connaissance
 │
 ├── 📑 Charte graphique et normalisation
 │   ├── Icônes et conventions visuelles
 │   ├── Police et mise en page
 │   └── Bibliothèque de diagrammes standards
 │
 ├── 📌 Outils
 │   ├── Schémas
 │   ├── Documents
 │   └── Tableaux
```

---

### La forme

#### Format de la documentation

La documentation technique peut être rédigée sous différents formats, allant du traditionnel Word ou Excel à des formats plus modernes comme Markdown.

L’objectif est de **standardiser les outils utilisés** afin d’uniformiser la rédaction, la lecture, la modification et la publication des documents.

Une bonne gestion des formats permet d’éviter la dispersion des fichiers et assure que tous les collaborateurs puissent **accéder et modifier les documents avec les mêmes outils**, sans perte de compatibilité.

Cela signifie également que les logiciels utilisés doivent être référencés et autorisés sur les postes de travail.

#### Formalisation d’un document technique

Une documentation bien écrite ne se limite pas au contenu, elle doit aussi suivre une structure claire et cohérente. Cela permet d’améliorer sa lisibilité et son exploitation.

Un document technique doit généralement contenir :

- **Une page de garde** avec le titre du document, l’auteur, la version et le statut (brouillon, validé, en cours de révision).
- **Des en-têtes et pieds de page uniformisés**, assurant une identification rapide du document.
- **Une hiérarchisation des titres et sous-titres**, pour structurer l’information de manière logique.
- **Des encadrés pour les avertissements, recommandations et informations importantes**, afin de mettre en évidence les éléments critiques.
- **Un historique des modifications**, présenté sous forme de tableau en début de document, pour assurer une traçabilité des évolutions.

Pour garantir la cohérence de la documentation, il est recommandé de **créer des modèles** adaptés aux différents types de documents.
{:.alert-info}

Voici un exemple de standardisation de documentation de l'ANSSI. Au-delà du contenu, observe comment ils sont organisés.

<details markdown="1">
<summary>Page 1</summary>

![](images/anssi-exemple-standardisation-page-1.png)

</details>

<details markdown="1">
<summary>Page 2</summary>

![](images/anssi-exemple-standardisation-page-2.png)

</details>

<details markdown="1">
<summary>Page 3</summary>

![](images/anssi-exemple-standardisation-page-3.png)

</details>

> Cet exemple est typique du niveau de standardisation attendu.

#### Convention de nommage documentaire

Une convention de nommage cohérente est indispensable pour **retrouver rapidement** un document et comprendre son contenu au premier coup d’œil.

De même, si tu nommes bien les différents types de documents, il te sera facile de filtrer les recherches.

##### Exemple

Voici un exemple de convention de nommage :

`TypeDocument_NomOuFinalité_Service_Date`

_Types de documents :_

| Abréviation | Type de document        |
| ----------- | ----------------------- |
| Sch         | Schéma                  |
| Cfg         | Configuration           |
| Mod         | Modèle                  |
| Con         | Convention              |
| Pln         | Plan                    |
| Acc         | Accès                   |
| Rap         | Rapport                 |
| Doc         | Documentation technique |

_Services concernés :_

| Abréviation | Service         |
| ----------- | --------------- |
| Dir         | Direction       |
| Adm         | Administrateurs |
| Dev         | Développeurs    |

##### Exemples de fichiers

| Nom du fichier                 | Description                                                                             |
| ------------------------------ | --------------------------------------------------------------------------------------- |
| Sch_InfraReseau_Adm_20250201 | Schéma de l’infrastructure réseau destiné aux administrateurs, créé le 1er février 2025 |
| Cfg_Firewall_Adm_20250115    | Fichier de configuration du firewall mis à jour le 15 janvier 2025                      |
| Mod_TemplateDoc_Adm_20240310 | Modèle de document technique pour les administrateurs, créé le 10 mars 2024             |

- Chaque mot commence par une majuscule
- Les différents éléments sont séparés par un `_`
- La date est au format `YYYYMMDD`
{:.alert-info}

## 🔧 Les Outils

Maintenant que nous avons vu l'importance de la documentation et les contraintes organisationnelles, il est temps de nous pencher sur les outils que l'on peut déployer pour la créer, l’organiser et la maintenir.

Plusieurs approches sont possibles :

- **Une solution centralisée**, via un outil unique comme une plateforme GED.
- **Une combinaison d’outils spécialisés**, chacun répondant à un besoin spécifique (rédaction, stockage, schématisation, gestion des versions…).

Là encore, il n’existe pas de règle absolue. Le choix des outils dépend des besoins de l’entreprise, de la culture de l’équipe et des contraintes techniques.

Dans un contexte d'entreprise, les solutions les plus répandues (mise à part les outils GED spécialisé) reposent généralement sur des **plateformes bureautiques** comme **SharePoint, Google Drive ou Nextcloud**. Ces outils offrent une gestion centralisée des documents, une collaboration simplifiée et des contrôles d'accès avancés.

Cependant, ces solutions, bien que performantes, peuvent parfois être rigides ou moins adaptées aux besoins spécifiques des équipes techniques qui ont besoin de flexibilité, de versioning et d'automatisation.

Dans certains cas, nous pouvons adopter une approche plus flexible et artisanale, en combinant plusieurs outils pour répondre aux différents besoins documentaires.

### Centralisation et Gestion des Versions avec Git & GitHub

Nous pouvons utiliser **Git et GitHub** pour gérer notre documentation de manière **versionnée et collaborative**.

**Git**

- Suivi des modifications et historique des versions.
- Capacité de revenir en arrière en cas d’erreur.
- Travail collaboratif facilité via des branches et des pull requests.

**GitHub**

🔗 Apprends à utiliser GitHub avec ces ressources :

- [Git/GitHub 1 : Découvrir GitHub](https://simplonco.github.io/dev-web-git-github-1-decouvrir-github/)
- [Git/GitHub 2 : Git en local](https://simplonco.github.io/dev-web-git-github-2-git-en-local/)
- [Git/GitHub 3 : Remote](https://simplonco.github.io/dev-web-git-github-3-remote/)
- [Git/GitHub 4 : Branche et flow](https://simplonco.github.io/dev-web-git-github-4-branche-et-flow/)
- [Git/GitHub 5 : Merge & Conflits](https://simplonco.github.io/dev-web-git-github-5-merge-et-conflits/)

### Prise de Notes et Rédaction avec Obsidian

**Obsidian** est un outil puissant et léger permettant de **rédiger de la documentation en Markdown** et de structurer ses notes sous forme de graphes interconnectés.

**Obsidian**

- Gestion locale des fichiers Markdown
- Connexion avec Git pour le versionning
- Plugins intégrés pour améliorer la productivité

**Découvre Obsidian en vidéo :**

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=vsmgr0p9awg)

### Consultation et Navigation dans la Documentation

**Les outils utilisés pour structurer et parcourir la documentation :**

- **MkDocs** → Génération de documentation statique à partir de fichiers Markdown.
- **Docusaurus** → Alternative pour structurer la documentation sous forme de site web.

**Découvre MkDocs en vidéo :**

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=N3rwaXdeNNc)

Et voici un billet qui présente **Docusaurus** :

**Docusaurus : introduction (blog de Stéphane Robert)**

[https://blog.stephane-robert.info/docs/documenter/docusaurus/introduction/](https://blog.stephane-robert.info/docs/documenter/docusaurus/introduction/)
{:.alert-info}

### Création de Schémas et visuels

Un **schéma bien conçu** permet souvent de **comprendre rapidement** une infrastructure ou un processus.

**Outils recommandés pour les diagrammes avancés :**

- **Draw.io (diagrams.net)** → Open source et simple d’utilisation
- **Microsoft Visio** → Référence en entreprise
- **Lucidchart** → Alternative cloud-friendly
- **Dia** → Solution légère pour Linux ou Windows
- **NetBox** → Pour documenter une infrastructure réseau complexe

**Apprends à utiliser Draw.io :**

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=4gznkB0Tw48)

**Outil recommandé pour créer des visuels rapidement :** **Excalidraw** → Intégré à Obsidian via un plugin, il permet de réaliser des **dessins rapides et collaboratifs**.

**Apprends à utiliser Excalidraw :**

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=M6uzN6IHBLo)

---

### Gestion de Projet avec Taiga.io

Une documentation bien organisée, c'est aussi **une documentation bien gérée**. Tu peux utiliser **Taiga.io**, un outil open-source de gestion de projet en mode **Agile/Scrum**.

**Taiga.io**

- Kanban et backlog Agile intégrés
- Gestion des tâches, sprints et priorités
- Outil collaboratif

**Découvre Taiga.io en vidéo :**

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=L60HRgYHDSU)

🔗 **Apprends les bases de l’Agilité/Scrum avec ces ressources :**

- [Introduction à la méthodologie Agile et Scrum](https://simplonco.github.io/dev-web-introduction-a-la-methodologie-agile-et-scrum/)
- [Construire un Product Backlog](https://simplonco.github.io/autre-construire-un-product-backlog/)

### Workflow et Intégration des Outils

L'un des atouts majeurs des outils présentés, c'est leur capacité à fonctionner ensemble pour créer une documentation bien structurée et versionnée.

**Exemple de Workflow :**

1. **Créer un dépôt GitHub** pour centraliser la documentation
2. **Configurer les accès** (déploiement des clés SSH de l’équipe)
3. **Cloner le dépôt en local** → Ce dépôt Git devient ton coffre Obsidian
4. **Créer une structure documentaire dans Obsidian** en appliquant une convention de nommage rigoureuse
5. **Rédiger la documentation en Markdown** pour une gestion propre et évolutive
6. **Installer et utiliser le plugin Excalidraw** pour dessiner directement dans Obsidian
7. **Ajouter des schémas de topologie réseau avec Draw.io**, intégré à Obsidian via un plugin
8. **Utiliser MkDocs pour parcourir la documentation** sous forme de site statique
9. **Créer des branches Git pour gérer la validation des documents** avant publication
10. **Formaliser et documenter le workflow** afin d’assurer la pérennité du système

Avec cette approche, tu mets en place une gestion documentaire gratuite et open-source.

> Sers-toi des éléments de cette ressource pour expérimenter ces outils et les appliquer à tes propres projets !

## ☝️ Résumé

Tout au long de cette ressource, nous avons exploré **l'importance d'une documentation technique bien structurée** et son rôle clé dans la gestion efficace d'un système d'information. Une documentation bien conçue **garantit la continuité des opérations, facilite la collaboration et limite les erreurs** en entreprise.

### 🚀 Ce qu'il faut retenir :

✨ **La documentation est essentielle** pour organiser et centraliser les informations sur l'infrastructure, les processus et les bonnes pratiques.

✨ **Le Dossier d'Architecture Technique (DAT) et le Manuel d'Exploitation (MEX)** sont deux documents fondamentaux qui assurent respectivement la conception et l'exploitation d'un SI.

✨ **Structurer la documentation** est indispensable pour éviter le chaos et garantir une accessibilité optimale. La centralisation et l'organisation doivent suivre des **principes clairs** (nommage, droits d'accès, mise à jour).

✨ **Documenter au fil du travail** est plus efficace que rédiger après coup : prendre des notes en temps réel permet de ne rien oublier et d'améliorer la qualité des documents.

✨ **Utiliser les bons outils** permet d'adopter une approche moderne et efficace.

✨ **Une documentation vivante et mise à jour** garantit régulièrement sa fiabilité et sa pertinence à long terme.
