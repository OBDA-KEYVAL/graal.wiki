# Pure rewriter

The following program (Pure-rewriter) includes both the basic and the compilation-based versions of Pure.

Download [pure-rewriter](https://github.com/graphik-team/downloads/raw/master/pure-rewriter-0.7.1.jar)

Download [example.dlp](https://github.com/graphik-team/downloads/raw/master/example.dlp)

There are three options for compilation:
* NONE: no compilation
* H: compilation of hierarchical rules
* ID: compilation of all compilable rules

## Running example from the paper on Graal at RuleML 2015

### Rewrite with ID compilation 

* Compile ontology into ./example.idc:

`java -jar pure-rewriter-*.jar compile ./example.dlp -t ID -f ./example.idc`

* Rewrite the query using the compiled ontology file:

`java -jar pure-rewriter-*.jar rewrite ./example.dlp -q "?(X):- criticalManager(X),woman(X)." -c ./example.idc -t ID > ./pivotal.dlp`

* Unfold the pivotal query:

`java -jar pure-rewriter-*.jar unfold -c ./example.idc -t ID -q ./pivotal.dlp`


### Rewrite without compilation

`java -jar pure-rewriter-*.jar rewrite ./example.dlp -q "?(X):- criticalManager(X),woman(X)." -t NONE`


### Other useful options

* One line rewriting with compilation and unfolding:

`java -jar pure-rewriter-*.jar rewrite ./example.dlp -q "?(X):- criticalManager(X),woman(X)." -t ID -u`

* Rewrite multiple queries from a file

`java -jar pure-rewriter-*.jar rewrite ./example.dlp -q ./queries.dlp -t ID`

