# Pure rewriter

Pure-rewriter program includes both the basic and the compilation-based version of pure.

Download Pure-rewriter: [pure-rewriter-0.7.1.jar](https://github.com/graphik-team/downloads/raw/master/pure-rewriter-0.7.1.jar)

There are three options for compilation:
* NONE: no compilation
* H: compilation of hierarchical rules
* ID: compilation of all compilable rules

## Running example from the paper

### Rewriting with ID compilation 

Ontology compilation into /tmp/example.idc with ID compilation:
java -jar pure-rewriter-*.jar compile /tmp/example.dlp -t ID -c /tmp/example.idc

Rewriting of a query with precompiled ontology:
java -jar pure-rewriter-*.jar rewrite /tmp/example.dlp -q "?(X):- criticalManager(X),woman(X)." -c /tmp/example.idc -t ID > /tmp/pivotal.dlp

Unfolding of the pivotal query:
java -jar pure-rewriter-*.jar unfold -c /tmp/myonto.idc -t ID -q
/tmp/pivotal.dlp

### Rewriting without compilation

java -jar pure-rewriter-*.jar rewrite /tmp/example.dlp -q "?(X):- criticalManager(X),woman(X)." -t NONE > /tmp/pivotal.dlp
