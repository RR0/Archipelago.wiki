Strictly speaking, meta-data is data about data. That is, a way to <em>describe</em> data (specify its semantics, relationships with other data, and so on).

Archipelago uses 3 types of metadata :

1. the **database schema**, that describes the structure of some existing [database](Databases) and the way it can be accessed.
1. that **meta model**, that describes the structure of the data the user wants to handle. That is, the structure of the _view_ through which concrete data are to be viewed.
1. the database **mapping**, that describes the rules to link/match/convert between the 2.

The reference implementation of the Archipelago project will provide :

* databases schemas for several known databases
* A <a href="http://rr0.sourceforge.net/JavaDoc/org/rr0/im/business/doc-files/index.html">sample meta-model</a>
* mappings from those known databases to this meta model
