# Graph -> RDF

* We're using the [neosemantics](https://github.com/jbarrasa/neosemantics) extension to produce and consume RDF data

## Publishing a Graph That Was Not Imported From RDF

* Any graph in neo4j can be exported to RDF, no matter what it looks like
* However, since at graph creation URIs where not specified, they will be created using the internal ``nodeid`` property
  * Of course in our actual graph we would have an URI property for everything
* If you just want to know about a certain node, you can run the following code on the neo4j browser:

  ```java
  :GET /rdf/describe/id?nodeid=<nodeid>
  ```
   Or you can just make an HTTP request

  ```
  curl -i http://name:passwordlocalhost:7474/rdf/describe/id?nodeid=<nodeid> -H accept:text/plain
  ```
  Note that this link is for a local instance of neo4j used for development purposes

* I know that in my graph, the node for Josquin Des Pres has a ``nodeid`` equal to ``0``
* So I can look for information about him

  ```
  curl -i http://name:passwordlocalhost:7474/rdf/describe/id?nodeid=0 -H accept:text/plain
  ```
  Which would return:
  ```
  <neo4j://indiv#0> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <neo4j://vocabulary#Composer> .
  <neo4j://indiv#0> <neo4j://vocabulary#uid> "7b20de889d4c4ef5827beecd73a7a7d3" .
  <neo4j://indiv#0> <neo4j://vocabulary#name> "Josquin Des Pres" .
  <neo4j://indiv#0> <neo4j://vocabulary#COMPOSED> <neo4j://indiv#328> .
  <neo4j://indiv#0> <neo4j://vocabulary#COMPOSED> <neo4j://indiv#324> .
  <neo4j://indiv#0> <neo4j://vocabulary#COMPOSED> <neo4j://indiv#316> .
  <neo4j://indiv#0> <neo4j://vocabulary#COMPOSED> <neo4j://indiv#308> .
  <neo4j://indiv#0> <neo4j://vocabulary#COMPOSED> <neo4j://indiv#304> .
  <neo4j://indiv#0> <neo4j://vocabulary#COMPOSED> <neo4j://indiv#296> .
  <neo4j://indiv#0> <neo4j://vocabulary#COMPOSED> <neo4j://indiv#284> .
  <neo4j://indiv#0> <neo4j://vocabulary#COMPOSED> <neo4j://indiv#274> .
  <neo4j://indiv#0> <neo4j://vocabulary#COMPOSED> <neo4j://indiv#264> .
  <neo4j://indiv#0> <neo4j://vocabulary#COMPOSED> <neo4j://indiv#57> .
  <neo4j://indiv#0> <neo4j://vocabulary#COMPOSED> <neo4j://indiv#254> .
  <neo4j://indiv#0> <neo4j://vocabulary#COMPOSED> <neo4j://indiv#250> .
  ```

* Getting the info using a nodeid is cumbersome, because we would have to know the ``nodeid`` of what we are looking for
* However, we can query the graph using Cypher and get the result in RDF form, which is much more useful
* Run this in the neo4j browser:
  
  ```java
  :POST /rdf/cypher "<cypher query here>"
  ```
 
  Again you can just make an HTTP request:

  ```
  curl http://name:password@localhost:7474/rdf/cypher -H accept:text/plain -d "<cypher query here>"
  ```

References:

[Building a Semantic Graph in Neo4j](https://jbarrasa.com/2016/04/06/building-a-semantic-graph-in-neo4j)

[Neo4j is Your RDF Store](https://jbarrasa.com/2016/11/17/neo4j-is-your-rdf-store-part-1/)