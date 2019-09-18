For a sample `Hello World` kind of application using Web-Client, check out sample [blog app](../../blog-app).

XSLT
-------

* `xsl:import` [external.xsl](../blob/master/src/main/webapp/static/com/atomgraph/client/xsl/bootstrap/2.3.2/external.xsl) from your stylesheet (e.g. `layout-xhtml.xsl`)
* configure the location of that stylesheet in `web.xml`:

        <init-param>
            <param-name>http://atomgraph.com/ns/client#stylesheet</param-name>
            <param-value>static/com/atomgraph/blog/xsl/layout-xhtml.xsl</param-value>
        </init-param>
* see what kinds of [templates](Templates) you can reuse or override