KRR · Modelling industrial robot environments

# Où en est le projet

Point au **16 novembre 2026**Rendu le **10 décembre 2026**Modules terminés **4 / 6**Tous les tests passent

Quatre modules sont écrits et testés (temps, RCC8, lieux, machines et fonctions). Il reste les deux modules qui relient tout le reste (événements et actions, itinéraires), puis le graphe d'instances, les questions de compétence et la documentation.

## Carte des modules

Chaque module est une ontologie Turtle plus un fichier de règles GraphDB (syntaxe du cours). Une flèche indique qu'un module utilise les termes d'un autre.

```mermaid
flowchart LR
  classDef done fill:#e1efeb,stroke:#1f6f62,color:#1d2321
  classDef todo fill:#f6ecd8,stroke:#9a6a12,color:#1d2321,stroke-dasharray:4 3
  classDef ext fill:#ffffff,stroke:#8a948f,color:#1d2321
  TIME["Temps · Allentime.ttl + allen.pie"]:::done
  RCC["RCC8rcc.ttl + rcc8.pie"]:::done
  PLC["Lieuxplaces.ttl + places.pie"]:::done
  CAP["Fonctionscap.ttl"]:::done
  MONT["Machines · robotsmont.ttl + machines.pie"]:::done
  EVT["Événements · actionsevents.ttl"]:::todo
  ITI["Itinérairesitineraries.ttl"]:::todo
  DATA["Graphe d'instancesinstances.ttl"]:::todo
  OWT["OWL-Time"]:::ext
  S4["SAREF4SYST"]:::ext
  TIME --> OWT
  PLC --> RCC
  MONT --> CAP
  MONT --> S4
  MONT --> PLC
  EVT --> TIME
  EVT --> PLC
  EVT --> MONT
  ITI --> EVT
  ITI --> RCC
  DATA --> EVT
  DATA --> ITI
```

terminéà faireblanc : ontologie externe réutilisée

## Exigences de la page de consignes

| Exigence (version du 9/11) | Fichiers | État |
| --- | --- | --- |
| Allen : relations, composition et inverses | time.ttl · allen.pie · allen-composition.pie | terminé |
| RCC8 à partir du fichier du cours : composition et inverses | rcc.ttl · rcc8.pie · rcc8-composition.pie | terminé |
| Lieux : sous-partie, relations spatiales, hiérarchie (entrepôt ≠ plateforme logistique) | places.ttl · places.pie | terminé |
| Machines, robots et leurs fonctions | mont.ttl · cap.ttl · machines.pie | terminé |
| Événements et actions : prise, dépose, déplacement, pré- et post-conditions | events.ttl · events.pie | à faire |
| Itinéraires : détecter les chevauchements et croisements | itineraries.ttl · itineraries.pie | à faire |
| Un graphe d'instances qui utilise toutes les classes et propriétés, avec légende claire | instances.ttl + schéma légendé | à faire |
| Les 6 questions de compétence | queries/\*.rq | à faire |
| Documentation HTML : label et commentaire de chaque terme, exemples, choix, usage de l'IA | docs/index.html | à faire |
| Rendu par lien Git, envoyé par mail | GitLab EMSE | à faire |

## Modules terminés

### Temps · algèbre d'Allen

testé

time.ttl · allen.pie · allen-composition.pie · time-dates.rq

**13** relations d'Allen**29** règles écrites**114** règles de composition

- Instants et intervalles d'OWL-Time, comme au cours du 2/11 (dates au mois, au jour ou à la seconde).
- Lien dans les deux sens entre relations d'Allen et ordre des débuts et fins : on mélange faits datés et non datés.
- Faits datés par énoncé réifié + période (`holdsDuring`, `holdsAt`), l'exemple Luke / Claire / Jessica du cours.

```
// x meets y  =>  Ie(x) = Is(y)
Id: allen_meets_endpoints_1
  x <allen:meets> y
  x <time:hasEnd> xe
  y <time:hasBeginning> yb
  ---------------------------
  xe <owl:sameAs> yb
```

### RCC8 et lieux

testé

rcc.ttl · places.ttl · rcc8.pie · rcc8-composition.pie · places.pie

**8 + 6** relations**8** règles écrites**33** règles de composition

- Fichier RCC8 du prof enrichi : relations dérivées (connecté, chevauche, **partie de**, disjoint).
- Hiérarchie : site, plateforme logistique, bâtiment, entrepôt, pièce, zone (stockage, travail, passage).
- Position fixe des objets et accès direct entre lieux, qui servira aux itinéraires.

```
// Une machine située dans une zone est aussi dans la pièce et le bâtiment
Id: plc_locatedIn_partOf
  x <plc:locatedIn> p
  p <rcc:partOf> q
  ---------------------------
  x <plc:locatedIn> q
```

### Machines, robots et fonctions

testé

mont.ttl · cap.ttl · saref4syst.ttl · machines.pie · machine-connections.rq

**21** classes**5** règles**5** contrôles

- Fichiers du prof enrichis et corrigés (libellés, range `cap:Capacity` inexistant).
- Zones d'entrée et de sortie : point de connexion **et** lieu, là où les robots prennent et déposent.
- Fonction = capacité permanente, propre à chaque machine ; l'action datée viendra du module événements.

```
// Connexion sortie de m1 → entrée de m2 : m2 est directement en aval
Id: mont_downstream_from_connection
  c <s4syst:connectsSystemAt> o
  c <s4syst:connectsSystemAt> i
  m1 <mont:hasOutputArea> o
  m2 <mont:hasInputArea> i
  ---------------------------
  m1 <mont:hasDirectDownstreamMachine> m2
```

## Ce que le raisonneur déduit déjà sur la ligne IT'm

Test sur la ligne yaourt de l'IT'm Factory (VL10 → DX10 → XY10), décrite comme dans le graphe du cours.

Donné

- Ligne : machine d'entrée VL10, machine de sortie XY10
- VL10 alimente directement DX10, DX10 alimente directement XY10
- Connexion `vl10-dx10` sans ses points (comme dans le graphe IT'm)
- MiR : robot avec une capacité de déplacement

→

Déduit

- DX10 fait partie de la ligne (absent du graphe IT'm)
- `vl10-dx10` relie la sortie de VL10 à l'entrée de DX10
- Connexion DX10 → XY10 créée, entre les bonnes zones
- MiR est une machine mobile, donc un robot mobile

Les tests d'erreurs volontaires sont aussi détectés : boucle dans une ligne, machine fixe qui se déplace, bras robotisé sans capacité de dépose, intervalle qui finit avant de commencer, pièce contenue dans une de ses zones, machine dans deux lieux disjoints.

## Prochaines étapes

1. **Événements et actions.** Prise, dépose, déplacement avec pré- et post-conditions (prendre exige d'être sur place, déposer exige d'avoir pris, l'objet tenu suit le robot), position des robots dans le temps par énoncés datés.
2. **Itinéraires.** Suite d'étapes dans des lieux, liée à un déplacement ; chevauchement ou croisement = recouvrement dans le temps (Allen) et dans l'espace (RCC8).
3. **Graphe d'instances** sur l'IT'm Factory, avec un script qui vérifie que tous les termes sont utilisés, et un schéma légendé.
4. **Questions de compétence** (6 requêtes SPARQL) et **documentation HTML**.
5. **Dépôt Git** et envoi du lien.

## Choix et limites à expliquer dans la doc

Les axiomes OWL visent le profil OWL 2 RL (celui du jeu de règles owl2-rl de GraphDB), qui accepte de combiner transitivité, irréflexivité et disjonction des relations, contrairement à OWL 2 DL.

Deux déductions ne peuvent pas être des règles GraphDB : comparer des dates (pas de comparaison de valeurs) et créer la connexion manquante entre deux machines (une règle ne crée pas de nœud). Elles sont écrites en SPARQL et signalées comme telles.

Les tables de composition sont générées par script à partir de la définition des relations, puis restreintes aux règles utiles : aucune déduction triviale du type « x est en relation avec lui-même ».