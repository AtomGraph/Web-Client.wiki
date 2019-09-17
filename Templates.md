See also server side [Linked Data Templates](../../Processor/wiki/Linked-Data-Templates) implemented in [AtomGraph Processor](../../Processor).

XSLT
----

AtomGraph Web-Client XSLT stylesheets work by transforming raw RDF/XML. Each layout mode is usually produced by transforming RDF result with a group templates for each level of RDF/XML elements, using additional metadata from vocabularies to improve user experience. The default stylesheets are implemented for Jena's ["plain" RDF/XML](https://jena.apache.org/documentation/io/rdfxml_howto.html#rdfxml-rdfxml-abbrev) layout which groups statements by subject and does not nest resource descriptions:
* `/rdf:RDF` which represents the RDF graph
* `/rdf:RDF/rdf:Description` resource description which contains properties
* `/rdf:RDF/rdf:Description/@rdf:about` (subject) resource URI
* `/rdf:RDF/rdf:Description/@rdf:nodeID` (subject) blank node ID
* `/rdf:RDF/rdf:Description/*` predicate (e.g. `rdf:type`) which URI is `concat(namespace-uri(), local-name())`
* `/rdf:RDF/rdf:Description/*/@rdf:resource` object resource
* `/rdf:RDF/rdf:Description/*/@rdf:nodeID` object blank node ID

There are currently following default template modes that should be reused by AtomGraph applications, if possible:
* `rdf:RDF` - model and resource level templates found in the master layout stylesheet
    * `bs2:Block` which renders full resource description
    * `bs2:List` renders a list of resources (possibly with descriptions)
    * `xhtml:Table` renders a table with resources as rows and properties as columns
    * `bs2:Grid` renders a gallery of thumbnails
    * `bs2:Form` which renders an [RDF/POST](http://www.lsrn.org/semweb/rdfpost.html) form for for creation of new resources (when `$ac:forClass` is set) or editing of existing resource
* `rdf:Description` - resource level templates found in the per-vocabulary import stylesheets
    * default one which renders full resource description (by default header and property list)
    * `bs2:Header` renders resource header (by default with type information)
    * `bs2:PropertyList` renders definition list with property names and values (by default grouped by resource types)

The default XSLT 2.0 stylesheets can be found under [src/main/webapp/static/com/atomgraph/client/xsl](../tree/master/src/main/webapp/static/com/atomgraph/client/xsl). The master layout stylesheet imports vocabulary-specific resource-level stylesheets, and XSLT [import precedence](http://www.w3.org/TR/xslt20/#dt-import-precedence) affects selection of the matching template. They use [Bootstrap](http://getbootstrap.com) as the front-end HTML/CSS framework. XSLT keys are used to lookup resource descriptions in the RDF/XML tree, for example `key('resources-by-page-of', $ac:uri)` where the key definition is:

    <xsl:key name="resources" match="*[*][@rdf:about] | *[*][@rdf:nodeID]" use="@rdf:about | @rdf:nodeID"/>

JAX-RS `MessageBodyWriter`
------------------------

The transformations are plugged into the application using [`DatasetXSLTWriter`](../blob/master/src/main/java/com/atomgraph/client/writer/DatasetXSLTWriter.java) which implements JAX-RS [`MessageBodyWriter`](https://jsr311.java.net/nonav/javadoc/javax/ws/rs/ext/MessageBodyWriter.html) and has to be registered as a provider in [`Application`](../blob/master/src/main/java/com/atomgraph/client/Application.java). The main stylesheet that gets invoked by `DatasetXSLTWriter` to produce response body (in case (X)HTML is requested) is [configurable in web.xml](Configuration). `DatasetXSLTWriter` passes a number of JAX-RS parameters into the [`XSLTBuilder`](../blob/master/src/main/java/com/atomgraph/client/util/XSLTBuilder.java), such as:

* `$ldt:base`
* `$ac:uri`
* `$ldt:lang`
* `$ac:mode`

JAXP `URIResolver`
-----------

[`DataManager`](../blob/master/src/main/java/com/atomgraph/client/util/DataManager.java) implements [`URIResolver`](http://docs.oracle.com/javase/7/docs/api/javax/xml/transform/URIResolver.html) to resolve known URIs accessed from XSLT into locally cached copies of ontologies that are stored under [`/src/main/resources/com/atomgraph/client/vocabulary`](../tree/master/src/main/resources/com/atomgraph/client/vocabulary). Other URIs are ignored by default, but `DataManager` could be extended so that XSLT would load ontologies and execute queries over HTTP. However, this could dramatically increase transformation time.