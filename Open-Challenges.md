These are some of the challenges which were left open to be worked upon in future.

* ### Expansion to Multi-lingual. 
At present the DBTax project only caters to English, it should be expanded to support other languages. The main concern in this challenge is the lack of proper stemmers and lemmitizers for other languages.

* ### Pruning instances in Taxonomy
We use the instances, redirects, labels links to prune instances from taxonomy. Though we have pruned many instances, its not completely done. 

* ### Multi-level Multi-parent
Currently we just take the first parent for the taxonomy purpose, this works well for now.[LeafToRootGraphGeneration](https://github.com/dbpedia/DBTax/root/DBTaxProject/src/main/java/org/dbpedia/dbtax/categories/LeafToRootGraphGeneration.java)
We need to develop a proper algo to select best parent may be by NLP or relations in Wiki tables. Else may be we can check having multi-parents taxonomy depending on the results.  