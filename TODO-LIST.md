# OBDA KeyVal (Cahier des charges)

Classes java à implémenter. Le préfixe **graal:** indique une classe de Graal existante.

## Pour la représentation interne des requêtes et des règles.

 * **Path-atom**, on choisi de le définir comme une sous classe de **graal:Atom**. Un path-atom est composé par un path-predicate et une instance de la classe **graal:Term** (son arité est toujours 1). Par exemple, _professor.name(bob) ou professor.telephone(x)_
 * **Path-predicate**, défini un chemin par une séquence de clés. Par exemple, _professor.name_ ou _s.b.c.d.r.g_
 * **Path-query**, est un path-atom dont le terme est toujours une variable, e.g. name(x). Cette classe contient une méthode pour exporter la requête en format JSON (plus de détails dans QueryParser).
 * **NORule**, on choisi de le définir comme une sous-classe de **graal:Rule**. Elle contient un seul path-atom en prémisse et un seul path-atom en conclusion, qui peuvent toutefois utiliser des variables différentes. Par exempe, name(x) -> contact(y). Pour l’instant on rajoute aussi la vérification que une règle utilise des path-atoms sans constantes (qui reviennent en pratique à des path-queries, mais dont le type Java est différent). <del>Cette classe contient une méthode pour exporter la requête en format JSON (plus de détails dans RuleParser)</del> _On préférera utiliser une classe **JSONRuleWriter** qui implémente **graal:RuleWriter** à la place. Ainsi, la représentation textuelle d'une **NORule** est découplée de sa représentation interne._
 * **QueryParser**, cette classe prend en entrée une requête JSON, qu’on exprime en format JSON, e.g.

 { "parcours" : { "vers" : { "les" : { "feuilles" : "?x"  } } } 

et restitue un objet Java représentant la requête. Attention, s'appuyer sur un parser JSON existant pour la tâche. D'ailleurs, on assume que toute variable soit précédée par un point d’interrogation ("?"). 
 * **RuleParser**, analogue de la classe QueryParser, qui traite les règles. On suppose qu’une règle soit un record JSON de la forme { "body" : B , "head" : H} où B et H sont des-sous record JSON représentant des chemins. Par exemple, la règle name(x) -> contact(x) correspond au record

{ "body" : { "name" : "?x" } , "head" : { "contact" : "?x" } }.

## Pour la connexion au key-value store.
 * **KeyValueStore**, on choisi de la définir comme une sous-classe de **graal:Store**. Cette classe permet d’ouvrir la connexion au key-value store ainsi que de charger un ou plusieurs jeux de données. 
 * **QueryKeyValueStore**, cette classe permet d’interroger un store avec un (ensemble) de requêtes. Rappel: les temps d’exécution des requêtes seront mesurés par la suite. Cette classe n’as pas de surper-classe pour l’instant.
GraphOfNORLRuleDependency
Pour l’implémentation du chainage arrière. 

 * **BackwardChainingKeyValueStore**, hérite de **graal:BackwardChaining**
Permet de calculer l’ensemble des réécritures d’une requête. Elle utilise les classes suivantes. 
 * **GraphOfNORLRuleDependency**, hérite de **graal:GraphOfRuleDependency**
Permet de calculer le graphe de dépendance des règles, et à vérifier certaines conditions de terminaison pour l’application des règles pendant la réécriture. Il faudra implémenter la méthode **computeDependency** qui vérifie s’il y a une dépendance entre deux règles.
 * **DataSummary**, cette classe n’a pas de super-classe. Elle sert à calculer un résume des données qui peut ultérieurement améliorer la réécriture de requête, en filtrant des réécritures non-nécessaires. Rappel : on a intérêt à mesurer le temps de calcul de cette structure. 