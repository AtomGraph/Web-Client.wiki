Processing
----------

Graphity is implemented as a processor, not unlike XSLT processor. Whereas XSLT processor transforms XML input
document using stylesheet templates into output XML, Graphity uses RDF data from a SPARQL endpoint and a
declarative ontology in order to respond to HTTP requests for Linked Data. The processing is based on the idea
that resources with the same URI pattern also share the same representation pattern and, in the case of a
triplestore-backed system, the same SPARQL query pattern. The webapp ontology (we call it a "sitemap ontology" for
a lack of better term) contains resource templates that map URI templates to SPARQL query templates and are used
for request matching and response building. [SPIN Modeling Vocabulary](http://spinrdf.org/spin.html) by
[TopQuadrant](http://www.topquadrant.com) is used to express SPARQL queries and their templates as RDF.

You can find more details in [Linked Data Processor specification](Linked-Data-Processor-specification).

User interface
--------------

On the presentation layer, XSLT kicks in as the last processing step to transform the RDF/XML loaded by the processor into XHTML, if that is what was requested. The stylesheet combines RDF payload with metadata from vocabularies and ontologies to build a Bootstrap-based layout. Graphity includes a default layout as well as vocabulary-specific stylesheets that attempt to provide the best user experience.

Declarative components
----------------------
Such architecture is robust and independent of programming language and platform. Ideally, when building a
data-oriented Web application on Graphity, it is configured fully declaratively and the Java code of the processor
is not touched. It is as simple as overriding XSLT templates to change the layout, entering URI templates to
change the sitemap, and attaching SPARQL queries to retrieve the right data. Furthermore, all of the templates can be reused across Graphity applications, and we hope to build an ecosystem and a community around them. If required however, relevant Client classes and templates can be easily included and extended to achieve custom functionality.

Dependencies
------------
Since Linked Data is a combination of HTTP/REST and RDF, Graphity's main dependencies are [Apache Jena](http://jena.apache.org) to manipulate RDF and [Jersey](http://jersey.java.net) (implementation of [JAX-RS](https://jax-rs-spec.java.net)) to handle HTTP and REST. Graphity's implementation can be seen as a bridge between the two frameworks. [Saxon](http://www.saxonica.com) is used to perform XSLT transformations.

Features
--------

What Graphity provides for developers:
* open-source code base built on established frameworks such as Jena, Jersey, and Saxon
* support of established vocabularies such as FOAF and SIOC
* fine-grained XLST templates for different Twitter Bootstrap layout components
* builder classes for XSLT transformation and SPARQL queries
* high- and low-level access to remote Linked Data resources and SPARQL endpoints
* input/output providers for RDF data (raw, via RDF/POST and/or XSLT transformations)
* behind-the-scenes access of non-Linked Data resources
* HTTP authentication support
