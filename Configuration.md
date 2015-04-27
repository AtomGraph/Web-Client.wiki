See also [Graphity Processor configuration](../../graphity-processor/wiki/Configuration).

Graphity Client is configured in [web.xml](../blob/master/src/main/webapp/WEB-INF/web.xml) (usually located at `/src/main/webapp/WEB-INF`) 

JAX-RS application
------------------

Each GC application is also JAX-RS application and must have a configured entry class (either `ApplicationBase` from Graphity Client or its subclass):

        <init-param>
            <param-name>javax.ws.rs.Application</param-name>
            <param-value>org.graphity.client.ApplicationBase</param-value>
        </init-param>

Currently supported parameters
------------------------------

Each parameter is declared as `<init-param>` under `<servlet>`, for example:

        <init-param>
            <param-name>http://graphity.org/gc#stylesheet</param-name>
            <param-value>/static/org/graphity/client/xsl/global-xhtml.xsl</param-value>
        </init-param>

  <dt><samp>http://graphity.org/gc#stylesheet</samp></dt>
  <dd>Path to the master XSLT stylesheet for this application. Relative to <a href="../blob/master/src/main/webapp">src/main/webapp</a> as well as the base URI of the deployed application.</dd>
  <dt><samp>http://graphity.org/gc#cacheXSLT</samp></dt>
  <dd><samp>false</samp> to switch of XSLT stylesheet caching. By default <samp>true</samp>
</dl>

_At some point we might move to native RDF configuration._