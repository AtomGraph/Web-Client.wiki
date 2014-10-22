Graphity is configured in [web.xml](../blob/master/src/main/webapp/WEB-INF/web.xml) (usually located at `/src/main/webapp/WEB-INF`) using `<context-param>`, for example:

        <context-param>
            <param-name>http://graphity.org/gp#datasetLocation</param-name>
            <param-value>org/graphity/client/dataset/dataset.trig</param-value>
        </context-param>

All context parameters can be [overridden in the servlet container](http://tomcat.apache.org/tomcat-7.0-doc/config/context.html#Defining_a_context) by using `<Context>` descriptor:

        <Context antiJARLocking="true" path="/graphity-server">
            <Parameter name="http://graphity.org/gp#datasetLocation" value="org/graphity/client/dataset/dataset.trig" override="false"/>
        </Context>

Currently supported parameters
------------------------------

<dl>
  <dt><samp>http://graphity.org/gp#datasetLocation</samp></dt>
  <dd>Location of the RDF quad file which will be served as the webapp's dataset. Relative to the <a href="../blob/master/src/main/resources/">src/main/resources</a> folder</dd>
  <dt><samp>http://graphity.org/gp#ontology</samp></dt>
  <dd>URI for sitemap OWL ontology for this application. Needs to refer to <samp>owl:Ontology</samp> instance, not the ontology file. Can be mapped to a local file using <a href="../blob/master/src/main/resources/prefix-mapping.n3">prefix-mapping.n3</a>.</dd>
  <dt><samp>http://graphity.org/gc#stylesheet</samp></dt>
  <dd>Master XSLT stylesheet for this application. Relative to <a href="../blob/master/src/main/webapp">src/main/webapp</a> as well as the base URI of the deployed application.</dd>
  <dt><samp>http://www.w3.org/ns/sparql-service-description#endpoint</samp></dt>
  <dd>SPARQL endpoint the server is operating on. This endpoint is also accessible via local endpoint proxy,
e.g. <samp><a href="http://localhost:8080/sparql">http://localhost:8080/sparql</a></samp></dd>
  <dt><samp>http://graphity.org/gs#graphStore</samp></dt>
  <dd>Graph Store the server is operating on. This endpoint is also accessible via local endpoint proxy,
e.g. <samp><a href="http://localhost:8080/service">http://localhost:8080/service</a></samp></dd>
  <dt><samp>http://jena.hpl.hp.com/Service#queryAuthUser</samp></dt>
  <dd>Username for authentication against the SPARQL endpoint/graph store (so far only HTTP Basic authentication is supported)</dd>
  <dt><samp>http://jena.hpl.hp.com/Service#queryAuthPwd</samp></dt>
  <dd>Password for authentication against the SPARQL endpoint/graph store (so far only HTTP Basic authentication is supported)</dd>
  <dt><samp>http://graphity.org/gs#preemptiveAuth</samp></dt>
  <dd>If set to <samp>true</samp>, preemptive HTTP Basic authentication for SPARQL endpoint and Graph Store is enabled. In this mode, credentials are included in the request even without challenge</dd>
  <dt><samp>http://graphity.org/gs#cacheControl</samp></dt>
  <dd>Value of <samp>Cache-Control</samp> response header for all responses</dd>
  <dt><samp>http://graphity.org/gs#resultLimit</samp></dt>
  <dd><samp>LIMIT</samp> value Graphity sets on <samp>SELECT</samp> queries executed against the local SPARQL endpoint, in order to limit the number of results</dd>
</dl>

As opposed to [Graphity Server configuration](../../graphity-ldp/blob/master/src/main/webapp/WEB-INF/web.xml) which specifies <code>Cache-Control</code> response header value for the whole application, the Client allows it to be configured in the sitemap per each [resource template](Templates).

_At some point we might move to native RDF configuration._