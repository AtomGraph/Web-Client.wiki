Resource templates
------------------

Graphity sitemap ontology contains resource templates expressed in RDF/OWL. Resource template defines a class of resources that:
* their URI identifiers share the same URI pattern (match specified URI template)
* their RDF representation was generated from SPARQL queries sharing the same pattern (match specified SPIN template)

An example of a resource template for the ontology document:

    :OntologyDocResource a owl:Class ;
        rdfs:subClassOf foaf:Document ,
    	[ a owl:Restriction ;
    		owl:onProperty lda:uriTemplate ;
    		owl:hasValue "/ontology{mode: (\\?mode=[^&]+)?}"
    	] ;
        spin:constraint [ a gp:ConstructResourcesTemplate ] ;
        rdfs:label "Ontology document resource" ;
        rdfs:isDefinedBy : .

In this example, resource with `/ontology{mode: (\\?mode=[^&]+)?}` URI template is mapped to a SPARQL query built from `gp:ConstructResourcesTemplate` SPIN template. URI template is modeled as OWL retriction subclass, while the SPIN template is attached directly using `spin:constraint` property.

During [request processing](How-Graphity-works) in Graphity, if a resource with relative URI `ontology` (relativized against webapps base URI) is requested, the following query from GP vocabulary will be executed:

    CONSTRUCT {
        ?subject ?property ?object .
    }
    WHERE {
        ?subject ?property ?object .
    }

Graphity is currently using JAX-RS `@Path` [URI template syntax](http://docs.oracle.com/cd/E19798-01/821-1841/ginpw/index.html), which is based on [Java-style regexp pattern](http://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html). The `lda:uriTemplate` property is borrowed from the [Linked Data API vocabulary](http://code.google.com/p/linked-data-api/wiki/API_Vocabulary). We are also considering reusing [POWDER](http://www.w3.org/TR/powder-dr/) for OWL modelling based on URI templates.

[Graphity Processor vocabulary](https://github.com/Graphity/graphity-browser/blob/master/src/main/resources/org/graphity/processor/vocabulary/gp.ttl) contains some pre-defined, commonly used SPIN templates such as `gp:ConstructResourcesTemplate` that you can reuse (by importing the GP OWL vocabulary and referencing them). You can of course define your own SPIN templates and queries in your own ontology, by adding their RDF representations.

Like in SPIN API, `?this` variable has a special meaning in Graphity. When processsing SPARQL query, it is always bound to the URI of the request (including query string). In other words, if you define a template with query `DESCRIBE ?this`, what will be executed is `DESCRIBE <http://localhost:8080/>` if request to [http://localhost:8080](http://localhost:8080) matches this template.

SPIN
----

Read more about SPIN templates: [SPIN - Modeling Vocabulary](http://spinrdf.org/spin.html). 

XSLT
----