Graphity is configured in [web.xml](../blob/master/src/main/webapp/WEB-INF/web.xml) (usually located at `/src/main/webapp/WEB-INF`) using `<context-param>`, for example:

        <context-param>
            <param-name>http://rdfs.org/ns/void#sparqlEndpoint</param-name>
            <param-value>http://dydra.com/graphity/client/sparql</param-value>
        </context-param>

Currently supported parameters
------------------------------

<table>
  <thead>
    <tr>
      <th>Property</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>http://rdfs.org/ns/void#sparqlEndpoint</code></td>
      <td>(Remote) SPARQL endpoint Graphity is operating on. This endpoint is also accessible via local endpoint proxy,
e.g. <code><a href="http://localhost:8080/sparql">http://localhost:8080/sparql</a></code>. By default, none is specified, in which case Graphity is serving its own sitemap ontology on the local endpoint</td>
    </tr>
    <tr>
      <td><code>http://jena.hpl.hp.com/Service#queryAuthUser</code></td>
      <td>Username for authentication against the SPARQL endpoint (so far only HTTP Basic authentication is supported)</td>
    </tr>
    <tr>
      <td><code>http://jena.hpl.hp.com/Service#queryAuthPwd</code></td>
      <td>Password for authentication against the SPARQL endpoint (so far only HTTP Basic authentication is supported)</td>
    </tr>
    <tr>
      <td><code>http://server.graphity.org/ontology#resultLimit</code></td>
      <td><code>LIMIT</code> value Graphity sets on <code>SELECT</code> queries executed against the local SPARQL endpoint, in order to limit the number of results</td>
    </tr>
    <tr>
      <td><code>http://processor.graphity.org/ontology#ontologyPath</code></td>
      <td>Path (relative to webapp base URI) on which ontology graph will be accessible. It resolves to e.g. <code><a href="http://localhost:8080/ontology">http://localhost:8080/ontology</a></code>.</td>
    </tr>
    <tr>
      <td><code>http://processor.graphity.org/ontology#ontologyLocation</code></td>
      <td>Location of the sitemap ontology RDF file</td>
    </tr>
    <tr>
      <td><code>http://client.graphity.org/ontology#stylesheet</code></td>
      <td>Location of the master XSLT stylesheet that transforms RDF/XML to XHTML user interface</td>
    </tr>
    <tr>
      <td><code><a href="https://jersey.java.net/nonav/apidocs/1.16/jersey/com/sun/jersey/spi/container/servlet/ServletContainer.html#PROPERTY_WEB_PAGE_CONTENT_REGEX">com.sun.jersey.config.property.WebPageContentRegex</a></code></td>
      <td>RegExp templates of relative paths on which static content (such as CSS and JavaScript files) will be served</td>
    </tr>
  </tbody>
</table>

As opposed to [Graphity Server configuration](../../graphity-ldp/blob/master/src/main/webapp/WEB-INF/web.xml) which specifies <code>Cache-Control</code> response header value for the whole application, the Client allows it to be configured in the sitemap per each [resource template](Templates).

_At some point we might move to native RDF configuration._