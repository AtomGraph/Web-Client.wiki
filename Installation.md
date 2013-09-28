Running standalone Client
-------------------------

To run Graphity Client:
* checkout the source code from this Git repository
* checkout the source code of [Graphity Server](https://github.com/Graphity/graphity-ldp/) dependency (it is not available on Maven yet)
* build Client as a [Maven Web application](http://maven.apache.org/guides/mini/guide-webapp.html) (as specified by the default `standalone` Maven profile)
* run the webapp in an IDE or deploy the `.war` on a servlet container such as Tomcat
* open the webapp in a browser (on an address such as [http://localhost:8080/](http://localhost:8080/); depends on host, Tomcat port and application context path)

Using Client in your [Maven Web application](http://maven.apache.org/guides/mini/guide-webapp.html)
------------------------

To add Graphity Client dependency:
* checkout the source code from this Git repository
* checkout the source code of [Graphity Server](https://github.com/Graphity/graphity-ldp/) dependency (it is not available on Maven yet)
* switch to `dependency` Maven profile (it NetBeans, this is done under "Set Configuration" in project menu). Alternatively, you can change POM to build a `.jar` like this:

        <packaging>jar</packaging>

* build it as a Maven Java application
* add Graphity Client as a Maven dependency in your project using an IDE, or in the 'pom.xml' file. The `<type>war</type>` dependency enables reuse of static resources from Graphity Client, such as [Twitter Bootstrap](http://twitter.github.io/bootstrap/) 

        <dependency>
            <groupId>org.graphity</groupId>
            <artifactId>client</artifactId>
            <version>1.0.8-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>org.graphity</groupId>
            <artifactId>client</artifactId>
            <version>1.0.8-SNAPSHOT</version>
            <type>war</type>
        </dependency>

* to import static resources enabled by the `<type>war</type>` dependency, add a [Maven overlay](http://maven.apache.org/plugins/maven-war-plugin/overlays.html) under `<configuration>` of `maven-war-plugin`: 

        <overlays>
            <overlay>
                <groupId>org.graphity</groupId>
                <artifactId>client</artifactId>
            </overlay>
        </overlays>

* add `main/webapp/WEB-INF/web.xml` with this JAX-RS config:

        <filter>
            <filter-name>index</filter-name>
            <filter-class>com.sun.jersey.spi.container.servlet.ServletContainer</filter-class>
            <init-param>
                <param-name>javax.ws.rs.Application</param-name>
                <param-value>org.graphity.client.ApplicationBase</param-value>
            </init-param>
        </filter>

* pom.xml execution