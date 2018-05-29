# Data Model Issues

* Placing some information in relationships instead of entities
  * i.e. Rage date composed in the ``COMPOSED`` relationship as opposed to in the Musical Work entity
  * That is the "best" way to do it in a relational and graph database but it makes it harder to export to RDF
    * Makes us have to reify a relationship
* Should a work be able to have multiple genres?
* Two ways of encoding geographical location
* Hornbostel–Sachs Number for instruments
* Name of the relationship for the ``CONTAINS`` relationship between instrument and symbolic music file
* Some of the attributes for files can be expressed in a relationship between the file and its encoder, but then we run into the same issue as above
* Can sources be in more than one language?
* Where would lyrics go?
* Editorial notes in a source, collection of sources or both?
* Representing workflows
* **How to represent and store provenance "chains"?**

---

* The meaning of ``NULL``
  * Since our data is heterogeneous, we need to have a convention on how to distinguish values that could exist but are missing (i.e. user enters a musical work without a date composed) vs. values that are not applicable (i.e. if we had a key signature field, it would not a apply to a medieval work)
