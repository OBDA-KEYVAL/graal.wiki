# Pure rewriter

Pure-rewriter program includes both the basic and the compilation-based version of Pure.

Download [pure-rewriter](https://github.com/graphik-team/downloads/raw/master/pure-rewriter-0.7.1.jar)

Download [example.dlp](https://github.com/graphik-team/downloads/raw/master/example.dlp)

There are three options for compilation:
* NONE: no compilation
* H: compilation of hierarchical rules
* ID: compilation of all compilable rules

## Running example from the paper

### Rewrite with ID compilation 

* Compile ontology into /tmp/example.idc:

`java -jar pure-rewriter-*.jar compile /tmp/example.dlp -t ID -f /tmp/example.idc`

* Rewrite the query using the compiled ontology file:

`java -jar pure-rewriter-*.jar rewrite /tmp/example.dlp -q "?(X):- criticalManager(X),woman(X)." -c /tmp/example.idc -t ID > /tmp/pivotal.dlp`

* Unfold the pivotal query:

`java -jar pure-rewriter-*.jar unfold -c /tmp/example.idc -t ID -q /tmp/pivotal.dlp`


### Rewrite without compilation

`java -jar pure-rewriter-*.jar rewrite /tmp/example.dlp -q "?(X):- criticalManager(X),woman(X)." -t NONE`


### Other useful options

* One line rewriting with compilation and unfolding:

`java -jar pure-rewriter-*.jar rewrite /tmp/example.dlp -q "?(X):- criticalManager(X),woman(X)." -t ID -u`

* Rewrite multiple queries from a file

`java -jar pure-rewriter-*.jar rewrite /tmp/example.dlp -q /tmp/queries.dlp -t ID`

