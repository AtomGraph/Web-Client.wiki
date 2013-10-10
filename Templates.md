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
            owl:hasValue "/ontology"
    	] ,
        [ a owl:Restriction ;
            owl:onProperty gp:cacheControl ;
            owl:hasValue "public, max-age=3600"
        ] ;
        spin:query [ a gp:ConstructResourcesTemplate ] ;
        rdfs:label "Ontology document resource" ;
        rdfs:isDefinedBy : .

In this example, resource with `/ontology` URI template is mapped to a SPARQL query built from `gp:ConstructResourcesTemplate` SPIN template. URI template is modeled as OWL retriction subclass, while the SPIN template is attached directly using `spin:query` property.

During [request processing](How-Graphity-works) in Graphity, if a resource with relative URI `ontology` (relativized against webapps base URI) is requested, the following query from GP vocabulary will be executed:

    CONSTRUCT {
        ?subject ?property ?object .
    }
    WHERE {
        ?subject ?property ?object .
    }

URI templates
-------------

Graphity is currently using JAX-RS `@Path` [URI template syntax](http://docs.oracle.com/cd/E19798-01/821-1841/ginpw/index.html), which is based on [Java-style regexp pattern](http://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html). JAX-RS defines a priority algorithm which Graphity is using to select the best match even if the request URI is matching multiple templates. For example, more specific `/ontology` takes precedence over the catch-all `/{path: .*}`.

The `lda:uriTemplate` property is borrowed from the [Linked Data API vocabulary](http://code.google.com/p/linked-data-api/wiki/API_Vocabulary). We are also considering reusing [POWDER](http://www.w3.org/TR/powder-dr/) for OWL modelling based on URI templates.

SPIN templates
--------------

Graphity is using TopBraid [SPIN API](http://topbraid.org/spin/api/) to store and manage SPARQL queries as RDF. Queries are attached to resource classes as [SPIN templates](http://spinrdf.org/spin.html#spin-templates) using the `spin:query` property. It expects a query resource, i.e. an instance of `sp:Ask`, `sp:Describe` etc., usually as a blank node. SPIN also allows using instances of [SPIN Templates](http://spinrdf.org/spin.html#spin-templates) wherever a query is expected (they are known as "template calls").

Templates are instances of `spin:Template` and have query attached to them using the `spin:body` property. It is possible to define arguments for SPIN templates using `spin:constraint`, and set them in the template call. SPIN template example with `type` as an argument :

	:DescribeInstancesTemplate a spin:Template ;
	    spin:body :DescribeInstances ;
	    spin:constraint [ a       spl:Argument ;
			spl:predicate :type ;
			spl:valueType rdfs:Resource
		] ;
	    rdfs:isDefinedBy : .

	:DescribeInstances    a       sp:Describe, sp:Query ;
	      sp:text """DESCRIBE ?instance WHERE {
	    {
		SELECT ?instance
		WHERE {
		    ?instance a ?type .
		}
	    } .
	}"""^^xsd:string .

A call to this template (e.g. `spin:query [ a :DescribeInstancesTemplate ]`) without arguments will produce a query as shown above in `:DescribeInstances`, where `?type` is a variable. However, the `type` argument can be set in the template call, for example:

	spin:query [ a :DescribeInstancesTemplate ;
	    :type void:Dataset
	] ;

Variable `?type` is bound to a value, which is a URI resource `void:Dataset` in this case. This template call produces such query:

	DESCRIBE ?instance WHERE {
	    {
		SELECT ?instance
		WHERE {
		    ?instance a <http://rdfs.org/ns/void#Dataset> .
		}
	    } .
	}

It is useful to have SPIN templates for a class of SPARQL queries that have the same structure and only differ by values being bound. In the example above, a query returning descriptions of instances of some type is defined as a template with the type as an argument, instead of having a version of the query for each of the types.

The examples above assume both the templates, the queries and the calls are in the same RDF graph. However, queries, templates and arguments can also be defined in an external document and/or using a different namespace. [Graphity Processor vocabulary](https://github.com/Graphity/graphity-browser/blob/master/src/main/resources/org/graphity/processor/vocabulary/gp.ttl) contains some pre-defined, commonly used SPIN templates such as `gp:ConstructResourcesTemplate` that you can reuse (by importing the GP OWL vocabulary and referencing them). You can of course define your own SPIN templates and queries in your own ontology, by adding their RDF representations.

Like in SPIN API, `?this` variable has a special meaning in Graphity. When processsing SPARQL query, it is always bound to the URI of the request (including query string). In other words, if you define a template with query `DESCRIBE ?this`, what will be executed is `DESCRIBE <http://localhost:8080/>` if request to [http://localhost:8080](http://localhost:8080) matches this template.

Read more about SPIN templates: [SPIN - Modeling Vocabulary](http://spinrdf.org/spin.html). 

XSLT
----

Graphity Client XSLT stylesheets work by transforming raw RDF/XML. Each layout mode is usually produced by transforming RDF result with a group templates for each level of RDF/XML elements, using additional metadata from vocabularies to improve user experience. The default stylesheets are implemented for [Jena's RDF/XML](http://jena.apache.org/documentation/io/rdfxml_howto.html) layout which groups statements by subject but does not nest:
* `/rdf:RDF` which represents the RDF model
* `/rdf:RDF/rdf:Description` resource description which contains properties
* `/rdf:RDF/rdf:Description/@rdf:about` (subject) resource URI
* `/rdf:RDF/rdf:Description/@rdf:nodeID` (subject) blank node ID
* `/rdf:RDF/rdf:Description/*` predicate (e.g. `rdf:type`) which URI is `concat(namespace-uri(), local-name())`
* `/rdf:RDF/rdf:Description/*/@rdf:resource` object resource
* `/rdf:RDF/rdf:Description/*/@rdf:nodeID` object blank node ID

There are currently following default template modes that should be reused by Graphity applications, if possible:
* `rdf:RDF` - model level templates found in the master layout stylesheet
    * default one which renders full resource description
    * `gc:ListMode` renders a list of resources (possibly with descriptions)
    * `gc:TableMode` renders a table with resources as rows and properties as columns
    * `gc:ThumbnailMode` renders a gallery of thumbnails
* `rdf:Description` - resource level templates found in the per-vocabulary import stylesheets
    * default one which renders full resource description (by default header and property list)
    * `gc:LabelMode` renders resource label
    * `gc:DescriptionMode` renders resource description
    * `gc:HeaderMode` renders resource header (by default with type information)
    * `gc:PropertyListMode` renders definition list with property names and values (by default grouped by resource types)
    * `gc:CreateMode` which renders an RDF/POST form for creation of new resource
    * `gc:EditMode` which renders an RDF/POST form for editing of existing resource

The default XSLT 2.0 stylesheets can be found under [src/main/resources/org/graphity/client/writer](../tree/master/src/main/resources/org/graphity/client/writer). The master layout stylesheet imports vocabulary-specific resource-level stylesheets, and XSLT [import precedence](http://www.w3.org/TR/xslt20/#dt-import-precedence) affects selection of the matching template. They use [Bootstrap](http://getbootstrap.com) as the front-end HTML/CSS framework. XSLT keys are used to lookup resource descriptions in the RDF/XML tree, for example `key('resources-by-page-of', $absolute-path)` where the key definition is:

    <xsl:key name="resources-by-page-of" match="*[@rdf:about]" use="ldp:pageOf/@rdf:resource"/>

The transformations are plugged into the application using [`ModelXSLTWriter`](../blob/master/src/main/java/org/graphity/client/writer/ModelXSLTWriter.java) which implements JAX-RS [`MessageBodyWriter`](https://jsr311.java.net/nonav/javadoc/javax/ws/rs/ext/MessageBodyWriter.html) and has to be registered as a provider in [`ApplicationBase`](../blob/master/src/main/java/org/graphity/client/ApplicationBase.java). The main stylesheet that gets invoked by `ModelXSLTWriter` to produce response body (in case (X)HTML is requested) is [configurable in web.xml](Configuration). `ModelXSLTWriter` passes a number of JAX-RS parameters into the [`XSLTBuilder`](../blob/master/src/main/java/org/graphity/client/util/XSLTBuilder.java), such as `$base-uri`, `$request-uri`, `$lang`, `$mode`, `$order-by` etc.

[`DataManager`](../blob/master/src/main/java/org/graphity/client/util/DataManager.java) implements [`URIResolver`](http://docs.oracle.com/javase/7/docs/api/javax/xml/transform/URIResolver.html) to resolve known URIs accessed from XSLT into locally cached copies of ontologies that are stored under [`/src/main/resources/org/graphity/client/vocabulary`](../tree/master/src/main/resources/org/graphity/client/vocabulary). Other URIs are ignored by default, but `DataManager` could be extended so that XSLT would load ontologies and execute queries over HTTP. However, this could dramatically increase transformation time.