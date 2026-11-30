KRR · Modelling industrial robot environments

# Les modules et les règles de composition

Ce que chaque module couvre dans les consignes, puis les règles de composition d'Allen et de RCC8 : ce qu'elles font, à quoi elles servent dans le projet, et la liste complète sous forme de table.

## Chaque module correspond à une partie des consignes

Aucun module n'a été ajouté de notre initiative : chacun répond à une section « Modelling … » de la page de consignes ou à la liste « Requirements » ajoutée le 9 novembre.

| Module | Ce que demandent les consignes | Fichiers | État |
| --- | --- | --- | --- |
| **Temps (Allen)** | Section « Modelling time » : la classe des intervalles, une propriété par relation d'Allen, un maximum de règles. Requirements : un module Allen avec règles de composition et inverses. | time.ttl, allen.pie, allen-composition.pie | fait |
| **RCC8** | Section « Modelling places » : relations RCC à partir du fichier rcc.ttl fourni. Requirements : un module RCC8 avec règles de composition et inverses. | rcc.ttl, rcc8.pie, rcc8-composition.pie | fait |
| **Lieux** | Section « Modelling places » : un module séparé, la relation de sous-partie, des relations spatiales générales, une hiérarchie de lieux (entrepôt, plateforme logistique). | places.ttl, places.pie | fait |
| **Machines et robots** | Section « Modelling machines » : un module séparé, une hiérarchie de types de machines, des axiomes et des règles ; les 5 premières règles du cas d'usage (points de connexion, zones, machine aval). | mont.ttl, machines.pie | fait |
| **Fonctions** | Section « Modelling functions » : une hiérarchie de fonctions, distinctes des actions (une fonction est toujours là, une action a lieu à un moment). Point de départ : cap.ttl. | cap.ttl | fait |
| **Événements et actions** | Section « Events and actions » : hiérarchie d'événements, actions avec acteur, pré- et post-conditions ; les 11 autres règles du cas d'usage (prise, dépose, déplacement). | events.ttl, events.pie | à faire |
| **Itinéraires** | Section « Itineraries » et Requirements : un module d'itinéraires, avec des règles qui détectent les itinéraires qui se chevauchent ou se croisent. | itineraries.ttl, itineraries.pie | à faire |

Le seul fichier en plus est `ontology/imports/saref4syst.ttl` : une copie locale des axiomes de SAREF4SYST, que le fichier mont.ttl du cours importe déjà.

## À quoi sert une règle de composition

Une règle de composition dit ce qu'on peut conclure entre x et z quand on connaît la relation entre x et y, et celle entre y et z. Les consignes insistent sur les descriptions fragmentaires : on sait rarement les heures exactes, mais on sait souvent qu'une chose s'est passée avant, pendant ou juste après une autre. La composition reconstruit l'ordre global à partir de ces morceaux. Exemples tirés du scénario de la ligne IT'm :

Allen · touche ∘ touche = avant La prise du pot par le bras **touche** son déplacement, qui **touche** la dépose. ⇒ la prise est avant la dépose. Sert à la règle « un robot doit avoir pris un objet avant de le déposer ».

Allen · pendant ∘ avant = avant Un arrêt d'urgence a lieu **pendant** le déplacement du MiR, qui est **avant** son arrivée en zone de stockage. ⇒ l'arrêt d'urgence est avant l'arrivée. Question de compétence 3 : quels événements ont eu lieu avant que R aille en P ?

Allen · chevauche ∘ pendant = {o, s, d} Le passage du robot A dans l'allée **chevauche** un chargement, qui a lieu **pendant** le passage du robot B. ⇒ les deux passages partagent du temps. Condition temporelle de la détection de croisement d'itinéraires.

RCC8 · partie de ∘ disjoint = disjoint La zone d'entrée de DX10 est **partie de** la zone de ligne, qui est **disjointe** de la zone de stockage. ⇒ la zone d'entrée est disjointe de la zone de stockage. Un robot ne peut pas être à la fois dans les deux : contrôle de cohérence des positions.

RCC8 · chevauche ∘ partie de = chevauche Le trajet du MiR **chevauche** l'allée, qui est **partie de** la pièce 012. ⇒ le trajet chevauche la pièce 012. Condition spatiale de la détection de croisement d'itinéraires.

Allen · avant ∘ après = tout est possible x est **avant** y, et y est **après** z. ⇒ on ne peut rien dire de x et z. Ces cases sont vides dans la table : aucune règle n'est écrite.

## Table de composition d'Allen

Chaque case colorée est une règle du fichier `allen-composition.pie` : si *x r1 y* (ligne) et *y r2 z* (colonne), alors *x R z* (contenu de la case). Survoler une case affiche la phrase complète et l'ensemble exact des relations possibles. La table n'est pas recopiée d'un livre : un script la calcule à partir de la définition des 13 relations par les débuts et fins des intervalles, en essayant toutes les configurations de trois intervalles.

**72**cases → une relation précise **37**cases → une relation regroupée (b|m, s|d|f|eq, ∩…) **35**cases sans conclusion utile **5**règles sur les relations regroupées **114**règles au total

| x r1 y ↓ · y r2 z → | b | bi | m | mi | o | oi | s | si | d | di | f | fi |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| b | b | · | b | · | b | · | b | b | · | b | · | b |
| bi | · | bi | · | bi | · | bi | · | bi | · | bi | bi | bi |
| m | b | · | b | ∩ | b | ∩ | m | m | ∩ | b | ∩ | b |
| mi | · | bi | ∩ | bi | ∩ | bi | ∩ | bi | ∩ | bi | mi | mi |
| o | b | · | b | ∩ | · | ∩ | o | ∩ | ∩ | · | ∩ | · |
| oi | · | bi | ∩ | bi | ∩ | · | ∩ | · | ∩ | · | oi | ∩ |
| s | b | bi | b | mi | · | ∩ | s | ∩ | d | · | d | · |
| si | · | bi | ∩ | mi | ∩ | oi | ∩ | si | ∩ | di | oi | di |
| d | b | bi | b | bi | · | · | d | · | d | · | d | · |
| di | · | · | ∩ | ∩ | ∩ | ∩ | ∩ | di | ∩ | di | ∩ | di |
| f | b | bi | m | bi | ∩ | · | d | · | d | · | f | ∩ |
| fi | b | · | m | ∩ | o | ∩ | o | di | ∩ | di | ∩ | fi |

une seule relation possible plusieurs possibles : on conclut le regroupement le plus précis · aucune règle (rien d'utile à conclure)

**b**avant**bi**après**m**touche (fin de x = début de y)**mi**touché par **o**chevauche**oi**chevauché par**s**commence (même début, finit avant)**si**commencé par **d**pendant**di**contient**f**finit (même fin, commence après)**fi**fini par **b|m**précède**bi|mi**suit**s|d|f|eq**inclus dans**si|di|fi|eq**englobe **∩**partage du temps (9 relations)

La ligne et la colonne « égal » ne sont pas dans la table : deux intervalles égaux sont interchangeables, ce que font deux règles du fichier `allen.pie`. Les règles sur les relations regroupées existent parce que les données disent souvent seulement « x précède y » sans préciser s'ils se touchent :

| Si | et | alors | Règle | Composition exacte |
| --- | --- | --- | --- | --- |
| x **précède** y | y **précède** z | x **avant** z | allen_c_precedes_precedes | {b} |
| x **inclus dans** y | y **précède** z | x **précède** z | allen_c_within_precedes | {b, m} |
| x **précède** y | y **englobe** z | x **précède** z | allen_c_precedes_encloses | {b, m} |
| x **inclus dans** y | y **avant** z | x **avant** z | allen_c_within_before | {b} |
| x **avant** y | y **englobe** z | x **avant** z | allen_c_before_encloses | {b} |

## Table de composition de RCC8

Même principe pour les régions, dans `rcc8-composition.pie`. La table standard de RCC8 a été saisie, puis vérifiée par le script (chaque case doit être cohérente avec la case inverse) avant de générer les règles.

**12**cases → une relation précise **16**cases → une relation regroupée **21**cases sans conclusion utile **5**règles sur les relations regroupées **33**règles au total

| x r1 y ↓ · y r2 z → | DC | EC | PO | TPP | TPPi | NTPP | NTPPi |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DC | · | · | · | · | DC | · | DC |
| EC | · | · | · | C | DR | O | DC |
| PO | · | · | · | O | · | O | · |
| TPP | DC | DR | · | PP | · | NTPP | · |
| TPPi | · | C | O | O | PPi | O | NTPPi |
| NTPP | DC | DC | · | NTPP | · | NTPP | · |
| NTPPi | · | O | O | O | NTPPi | O | NTPPi |

**DC**disjoint**EC**contact externe**PO**chevauchement partiel **TPP**partie propre tangente**NTPP**partie propre intérieure**TPPi, NTPPi**inverses **P**partie de**PP**partie propre de**Pi, PPi**inverses **DR**sans intérieur commun**O**chevauche**C**connecté

| Si | et | alors | Règle | Composition exacte |
| --- | --- | --- | --- | --- |
| x **partie de** y | y **disjoint** z | x **disjoint** z | rcc_c_partOf_dc | {DC} |
| x **partie de** y | y **sans intérieur commun** z | x **sans intérieur commun** z | rcc_c_partOf_discreteFrom | {DC, EC} |
| x **chevauche** y | y **partie de** z | x **chevauche** z | rcc_c_overlaps_partOf | {PO, EQ, TPP, TPPi, NTPP, NTPPi} |
| x **partie de** y | y **contact externe** z | x **sans intérieur commun** z | rcc_c_partOf_ec | {DC, EC} |
| x **a pour partie** y | y **chevauche** z | x **chevauche** z | rcc_c_hasPart_overlaps | {PO, EQ, TPP, TPPi, NTPP, NTPPi} |

## Faut-il garder les 114 règles d'Allen ?

La liste « Requirements » du 9/11 demande de formaliser **le plus possible** des règles de composition pour Allen et pour RCC8. La table complète d'Allen a 144 cases ; 35 ne permettent aucune conclusion et ont été retirées. Le reste est la table elle-même, pas du remplissage.

Si on veut alléger, l'option la plus défendable est de ne garder que les cases à une relation précise (en vert foncé) et les règles sur les relations regroupées, et de citer le reste dans la doc. On perdrait en revanche des déductions utiles au projet, comme « partage du temps », qui sert à détecter les croisements.