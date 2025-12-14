Polyglot persistence - using different types of databases in a single application

When document dbs are handling one-to-many relationships they save those data in the parent document it self. (ex: contact no) For many-to-one and many-to-many relationships They use foreign keys just like in relational dbs. And they are resolved either in read time by joins or follow up queries from the code.

Relational vs Document DBs

- Document DBs can have simple code when there are not many many-to-one and many-to-many relationships. Otherwise it can be complex. Relational DBs on the other hand can handle the scenario comparatively better
- Document models has schema flexibility which can be helpful when data is depended on systems where we cannot predict the data model or in cases where it is likely to change. It can be cumbersome to change the relational db structure.
- Data locality is an advantage which document DBs have. But if the documents are quite large then even to fetch a small portion of the data, the db had to load the whole document. And also when updating the whole document is rewritten. There when documents get quite large this can become a problem in some cases. In relational DBs having to join multiple tables to fetch data can be slow.

Imperative languages: Languages which tells the computer what needs to be done exactly. Check for something, assign to this variable, change reference again, etc. (ex: Programming languages)

Declarative languages: Tells the pattern of the output, does not tell what algorithm to use or how exactly it needs to be done (ex: SQL, CSS)

Declarative languages can be better for DBs since DB engine can optimise performance under the hood without any changes to the query it self. And also it can use parallel processing to speed up execution under the hood where as this can be hard for imperative languages since most of the time they contain specific set of instructions which needs to be run in a specific order.

As a rule of thumb
- Data is mostly no relationship or one to many relationships - Document DBs
- Mostly many to one and many to many simple scenarios - Relational DBs
- Complex many to many data - Graph DBs

Graph DBs
2 popular apporaches
- Property graph (vertices and edges)
	- each vertices and edges has unique ids, other key value pairs. Each vertice has coming in and leving edges, each edge has head and tail making easier to traverse starting at any point. Also edges has a label indicating what the relationship is
- Triple stores (subject, predicate, object)
	- subject and object is either a primary value or another vertex. Predicate is the label of the edge