For a sample `Hello World` kind of application using Graphity, check out [sample webapp](../../client-sample-app).

In Java
-------

* extend Resource from [org.graphity.client.model.ResourceBase](../blob/master/src/main/java/org/graphity/client/model/ResourceBase.java). Alternatively, you can extend [org.graphity.client.model.GlobalResourceBase](../blob/master/src/main/java/org/graphity/client/model/GlobalResourceBase.java) which includes Linked Data browser/client functionality.
* override the JAX-RS-compatible constructor and remember to add annotations its arguments

        public ResourceBase(@Context UriInfo uriInfo, @Context Request request, @Context HttpHeaders httpHeaders, @Context ResourceConfig resourceConfig,
            @Context OntModel sitemap, @Context SPARQLEndpoint endpoint,
            @QueryParam("limit") @DefaultValue("20") Long limit,
            @QueryParam("offset") @DefaultValue("0") Long offset,
            @QueryParam("order-by") String orderBy,
            @QueryParam("desc") @DefaultValue("false") Boolean desc,
            @QueryParam("graph") URI graphURI,
            @QueryParam("mode") URI mode)
        {
            super(uriInfo, request, httpHeaders,
                resourceConfig, sitemap, endpoint,
                limit, offset, orderBy, desc,
                graphURI, mode);

            // custom logic
        }

* override `@Path` class annotation

* extend Application from [org.graphity.client.ApplicationBase](../blob/master/src/main/java/org/graphity/client/ApplicationBase.java)
* configure JAX-RS application class in web.xml

        <init-param>
            <param-name>javax.ws.rs.Application</param-name>
            <param-value>com.sample.Application</param-value>
        </init-param>

* register your Resource class in your Application constructor and/or `getClasses()` method

In sitemap ontology
-------------------

* `owl:import` [Graphity Client ontology](../blob/master/src/main/resources/org/graphity/client/ontology/sitemap.ttl) or [Graphity Processor ontology](../blob/master/src/main/resources/org/graphity/processor/vocabulary/gp.ttl)

        <http://graphity.org/gcs#> a owl:Ontology, gp:Sitemap ;
            owl:imports gc:, sp:, spin:, lda:, foaf:, sioc: .

* create `/src/main/resources/prefix-mapping.n3` to configure mappings to locally cached copies of vocabularies, if any
* configure sitemap ontology location in web.xml

        <context-param>
            <param-name>http://graphity.org/gp#ontology</param-name>
            <param-value>http://graphity.org/gcs#</param-value>
        </context-param>

In XSLT
-------

* `xsl:import` [org/graphity/client/writer/local-xhtml.xsl](../blob/master/src/main/resources/org/graphity/client/writer/local-xhtml.xsl) to use default local webapp layout

        <xsl:import href="../../../org/graphity/client/writer/functions.xsl"/>
        <xsl:import href="../../../org/graphity/client/writer/group-sort-triples.xsl"/>
        <xsl:import href="../../../org/graphity/client/writer/local-xhtml.xsl"/>

* `xsl:import` [org/graphity/client/writer/global-xhtml.xsl](../blob/master/src/main/resources/org/graphity/client/writer/global-xhtml.xsl) to use default layout with LD browser capabilities
* make copies of local-xhtml.xsl and/or layout.xsl and remove/change the templates for custom layout
* configure stylesheet location in web.xml

        <init-param>
            <param-name>http://client.graphity.org/ontology#stylesheet</param-name>
            <param-value>org/graphity/client/writer/global-xhtml.xsl</param-value>
        </init-param>