See also how [Graphity Processor works](../../graphity-processor/wiki/How-Graphity-Processor-works) on the server side.

User interface
--------------

On the presentation layer, XSLT transforms the RDF/XML loaded by the processor into XHTML, if that is what was requested. The stylesheet combines RDF payload with metadata from vocabularies and ontologies to build a [Bootstrap](http://twitter.github.io/bootstrap/)-based layout. Graphity includes a default layout as well as vocabulary-specific stylesheets that attempt to provide the best user experience.

Declarative Web components
----------------------
Graphity applications only need to override [XSLT templates](Templates#xslt) in order to change UI layout for specific resources or data shapes, but the bulk of the fine-grained default templates in the [Graphity XSLT library](../../ tree/master/src/main/webapp/static/org/graphity/client/xsl) can still be reused. In a similar fashion, Graphity Processor enables configuration of custom [Linked Data templates](../../graphity-processor/wiki/Templates) and queries in the application sitemap, but often the default ones can be reused. Furthermore, all of the templates can be reused across Graphity applications, and we hope to build an ecosystem and a community around them.

Dependencies
------------
Graphity Client depends on [Graphity Core](../../graphity-core) and on [Saxon](http://www.saxonica.com) which is used to perform XSLT transformations. Twitter [Bootstrap](http://twitter.github.io/bootstrap/) is used as CSS/JavaScript layout framework.