See also how [Graphity Processor works](../../../graphity-processor/wiki/How-Graphity-Processor-works).

User interface
--------------

On the presentation layer, XSLT kicks in as the last processing step to transform the RDF/XML loaded by the processor into XHTML, if that is what was requested. The stylesheet combines RDF payload with metadata from vocabularies and ontologies to build a [Bootstrap](http://twitter.github.io/bootstrap/)-based layout. Graphity includes a default layout as well as vocabulary-specific stylesheets that attempt to provide the best user experience.

Declarative components
----------------------
Such architecture is robust and independent of programming language and platform. Ideally, when building a
data-oriented Web application on Graphity, it is configured fully declaratively and the Java code of the processor
is not touched. It is as simple as overriding [XSLT templates](Templates#xslt) to change the layout, entering [URI templates](../../../graphity-processor/wiki/Templates#uri-templates) to change the sitemap, and attaching [SPARQL templates](../../../graphity-processor/wiki/Templates#query-templates) to retrieve the right data. Furthermore, all of the templates can be reused across Graphity applications, and we hope to build an ecosystem and a community around them. If required however, relevant Client classes and templates can be easily included and extended to achieve custom functionality.

Dependencies
------------
Graphity Client depends on [Graphity Processor](../../graphity-processor) and on [Saxon](http://www.saxonica.com) which is used to perform XSLT transformations. Twitter [Bootstrap](http://twitter.github.io/bootstrap/) is used as CSS/JavaScript layout framework.