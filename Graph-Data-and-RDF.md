# Graph -> RDF

* We're using the [neosemantics](https://github.com/jbarrasa/neosemantics) extension to produce and consume RDF data

## Publishing a Graph That Was Not Imported From RDF

* Any graph in neo4j can be exported to RDF
* However, since at graph creation URIs where not specified, they will be created using the internal ``nodeid`` property
  * Of course in our actual graph we would have an URI property for everything
* If you just want to know about a certain node, you can run the following code on the neo4j browser:

```java
:GET /rdf/describe/id?nodeid=<nodeid>
```
Or you can even just make an HTTP request

```
url -i http://localhost:7474/rdf/describe/id?nodeid=<nodeid> -H accept:text/plain
```