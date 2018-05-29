# Database Options

## PostgreSQL

* Relational database
* [Link](https://www.postgresql.org)
* Queried using SQL or an Object Relational Mapping (ORM) layer in Python/Django

### Pros

* Free and Open Source
* Mature and established technology
* We already use it for ELVIS 1.0
* Works well with Django
* SQL is nearly universal
  * Many in the project are familiar with it
* Simple queries are easy to write and fast
* Easier to enforce model integrity
* ACID support

### Cons

* Rigid data schema
  * Not as easy to change the schema for entities or to add new relationships
* Certain relationships are harder to model
* Searches that are deep (i.e. many joins) are a harder to do, both in terms of writing and in terms of speed (but I don't think speed is a focus for us right now)

## Neo4J

* Graph database
* [Link](https://neo4j.com)
* Queried using Cypher or an Object Graph Mapper (OGM) layer in Python/Django

### Pros

* Flexible
  * Does not impose any structure on the data
  * Easier to model sparse data
* Relationship focused
  * Queries that would be done with a ``JOIN`` in a relational database are easy to write
* ACID support
* Powerful query language, CYPHER
* Looks to me to be a more natural fit for a Linked Data approach
* Easy to create interesting and intuitive data visualizations

### Cons

* Technology not as mature
* New to project members
* Bad for aggregations (but are we going to do lots of aggregations?)
* Not good for versioning (implications for provenance?)
* Enterprise license is paid
* Implementing and "enforcing" an ontology

## Possible Solutions for the Ontology Problem

* Triggers
  * Every time someone adds a data, it triggers a procedure that triggers if the structure is valid
    * i.e., it does not have any relationships not defined in the ontology
  * The procedure would check that the relationships being entered conform to the ontology rather than checking for every possible wrong relationship, which is an exponential time problem

* Cypher query that validates against an imported ontology
  * Checks for consistency after data is added
  * Generic
  * Easy(ish) to implement
  * Slow for large graphs


* Java server side stored procedure
  * Checks for consistency after data is added
  * Generic
  * More difficult to implement
  * Faster than the option above

* Transaction level consistency checking
  * Won't let a transaction (adding/deleting/updating) happen if it breaks an ontology "rule"
  * More difficult to implement
  * Allows us to expose a ‘consistency-protected’ Cypher HTTP endpoint and invoke it from the client


* Python code
  * The OGM driver enforces (on the Python level) the cardinality and existence of relationships
  * Not a good solution from a software engineering perspective
    * We would have to always use the OGM or have very careful future programmers

* Meta-Graph validation (just an idea, not sure it can be done)
  * Neo4j generates a meta-graph (a graph of what the database looks like)
  * I'm currently exploring a way of having a "canonical" meta-graph that the database will validate against after every update (or every day if it's too computationally costly)

## AgensGraph

* Mixed database (Graph/Relational)
* [Link](http://bitnine.net/)
* Built on top of Postgresql
* Can be queried with both SQL and Cypher (even on the same query!)
* Open Source

### Pros

* Flexible
* Attributes represented as JSON
* Query it both ways!
* Support for label hierarchies
  * Contributor -Is A-> Author -Is A-> Person 

## Cons

* Very new
  * Released in 2017
* Not a lot of tutorials
* Documentation is not great

## Sample Queries

---

Get me the movements of all the pieces written by P. de la Rue which have both a XML file and an image

### SQL

```SQL
select composer, musicalwork.title, section.title as movement, image.file_name, symbolicmusic.file_name from musicalwork

inner join sectioninwork on musicalwork.id = sectioninwork.work_id
inner join instanceofsection on instanceofsection.section_id = sectioninwork.section_id
inner join symbolicmusic on symbolicmusic.musical_instance_id = instanceofsection.instance_id
inner join image on image.musical_instance_id = instanceofsection.instance_id
inner join section on section.id = sectioninwork.section_id

where symbolicmusic.file_type = '.xml' and composer = 'P. de la Rue'
```

## Cypher

```java
match (composer:Composer {name:'P. de la Rue'})
  -[:COMPOSED]->(work:MusicalWork)
  <-[:PART_OF]-(section:Section)<-[:INSTANCE_OF]-(instance:MusicalInstance)
  <-[MANIFESTS]-(symb:SymbolicMusic {file_type: '.xml'})

match (instance)<-[:MANIFESTS]-(image:Image)
return composer, work, section, instance, symb, image
```

---

Get me the name and composer of all the works that have both a Pleni and a Crucifixus

### SQL

```SQL
select distinct worktitle, composer, work_id_num from(
		select musicalwork.title as worktitle, section.title as pleni_title, work_id, 
				  composer, musicalwork.id as work_id_num from musicalwork
		inner join sectioninwork  on sectioninwork.work_id == musicalwork.id
		inner join section on sectioninwork.section_id == section.id
		where section.title == "Pleni") pleni 
inner join
		(select section.title as crux_title, work_id from musicalwork
		inner join sectioninwork  on sectioninwork.work_id == musicalwork.id
		inner join section on sectioninwork.section_id == section.id
		where section.title == "Crucifixus") crux			
on pleni.work_id == crux.work_id

```

### Cypher

```java
match (w:MusicalWork)
match (w)<-[:PART_OF]-(p: Section {title: "Pleni"}) 
match (w)<-[:PART_OF]-(c: Section {title: "Crucifixus"})
optional match (w)<-[r:COMPOSED]-(com: Composer)
return w, p, c, com
```

## Other Graph Databases

* ArangoDB (multi-model)

[What are the Benefits of Graph Databases in Data Warehousing?](https://sonra.io/2017/06/12/benefits-graph-databases-data-warehousing/)
[Graph Databases: Their Power and Limitations](https://link.springer.com/content/pdf/10.1007%2F978-3-319-24369-6_5.pdf)
[Building a Semantic Graph in Neo4J](https://jbarrasa.com/2016/04/06/building-a-semantic-graph-in-neo4j)