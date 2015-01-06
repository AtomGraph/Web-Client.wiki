# DEPRECATED #

Rewrite is pending.

This document describes the use of HTTP for accessing, updating, creating and deleting resources from servers that expose their resources as Linked Data [[Linked Data](#ref-linked-data)].

# 1 Terminology

* **Client**, **Server**, **Proxy**, **Origin server**, **User agent**, **Request**, **Response**, **Content negotiation**, **Variant**, **Entity**, **Request-URI** as defined by [[HTTP](#ref-http)]
* **Resource** as defined by both [[RDF](#ref-rdf-sem)] and [[HTTP](#ref-http)]
* **Description** of resource and **Dataset** as defined by [[SPARQL](#ref-sparql)]
* **Service** as defined by [[SPARQLDESC](#ref-sparql-desc)]
* **RDF media type** as defined by [[MEDIATYPES](#ref-media-types)]

_Context resource_ is a resource identified by Request-URI. It may or may not exist in the dataset. In case the dataset contains no resource identified by Request-URI, the description of context resource is empty.

_External resource_ is a resource that is contained in the dataset of the server but is defined by external authority, i.e. the host component of its URI reference is not equal to the host of the server. External resource will never be identified by Request-URI, i.e. the classes of context resources and external resources are disjoint on a given server. However, external resources on one server may be context resources on another server.

_RDF representation_ is a representation of resource serialized using one of RDF media types.

# 2 Server

This section overrides standard HTTP method semantics with minimal Linked Data semantics based on the RDF data model. Linked Data servers MUST conform to the HTTP specification [[HTTP](#ref-http)] and use its semantics and method definitions, unless otherwise specified in this section.

Server MUST have only one dataset (but one dataset MAY have multiple servers). At least one RDF media type MUST be supported by the server.

## 2.1 GET

2.1.1 If context resource exists in the dataset, server MUST return RDF representation of context resource description, using content negotiation to select the most appropriate one, and **200 OK** status code.

2.1.2 If there are multiple matching variants of the representation, server MUST return **text/turtle** representation.

2.1.3 The RDF representation MAY include relative URIs, which MUST be resolved against Request-URI as base URI.

2.1.4 If the context resource does not exist in the dataset (its description is empty), server MUST return **404 Not Found** response.

2.1.5 Server MUST set `ETag` header value in each response. It MAY be computed using a hash function on the context resource description.

## 2.2 POST

2.2.1 If context resource exists in the dataset, server MUST append the RDF entity included with the request to the dataset by performing merge operation [[RDF](#ref-rdf)] and return **200 OK** response.

2.2.2 If the entity included with the request does not use one of the supported RDF media types, server MUST return **406 Not Acceptable** response.

2.2.3 If the entity included with the request is invalid in respect to its RDF media type, server MUST return **400 Bad Request** response.

2.2.4 The RDF entity included with the request MUST NOT include relative URIs. Request-URI has no significance in the merge operation. Clients can operate on operate on URIs relative to the Request-URI, but need to resolve them before the request.

2.2.5 The request RDF entity MAY include external RDF resources that will not be accessible by subsequent requests to the server. If such resources are not connected to any internal resources in the request entity, the server MAY choose to ignore them by excluding their descriptions from the request entity before performing the merge.

2.2.6 If the context resource does not exist in the dataset (its description is empty), server MUST return **404 Not Found** response.

## 2.3 PUT

2.3.1 If the context resource exists in the dataset, server MUST replace its description (by removing the current description from the dataset and appending the RDF entity included with the request to the dataset by performing merge operation [[RDF](#ref-rdf)]) and return **200 OK** response.

2.3.2 If the context resource does not exist in the dataset, server MUST append the RDF entity included with the request to the dataset by performing merge operation [RDF] and return **201 Created** response.

2.3.3 If the entity included with the request does not use one of the supported RDF media types, server MUST return **406 Not Acceptable** response.

2.3.4 If the entity included with the request is invalid in respect to its RDF media type, server MUST return **400 Bad Request** response.

2.3.5 The RDF entity included with the request MUST NOT include relative URIs. Request-URI has no significance in the merge operation. Clients can operate on operate on URIs relative to the Request-URI, but need to resolve them before the request.

2.3.6 The request RDF entity MAY include external RDF resources that will not be accessible by subsequent requests to the server. If such resources are not connected to any internal resources in the request entity, the server MAY choose to ignore them by excluding their descriptions from the RDF request entity before performing the merge.

## 2.4 DELETE

2.4.1 If context resource exists in the dataset, server MUST remove its description from the dataset and return **204 No Content** response.

2.4.2 If context resource does not exist in the dataset (its description is empty), server MUST return **404 Not Found** response.

## 2.5 PATCH

2.5.1 SPARQL Update `INSERT`/`DELETE`

# 3 SPARQL service

3.1 If server's dataset has SPARQL service capability, server SHOULD provide SPARQL endpoint access to its dataset conforming to SPARQL Protocol [[SPARQLPROT](#ref-sparql-protocol)].

3.2 If server's dataset has SPARQL service capability, the default RDF description of context resource SHOULD be produced using `DESCRIBE` SPARQL query.

# 4 Service processor

Linked Data _service processor_ is a non-transparent HTTP proxy application that extends functionality of Linked Data [server](#2-server) and provides added service to the user agent, such as custom RDF representations of origin server resources, pagination etc. It functions by transforming Linked Data request into Linked Data response. The transformation is achieved by a SPARQL service and a set of resource template rules.

The transformation is initiated by a request as defined in HTTP method definitions. This section overrides the Linked Data server HTTP method semantics with minimal service processor semantics. Linked Data service processors MUST conform to the Linked Data server specification and use its semantics and method definitions, unless otherwise specified in this section.

_Sitemap ontology_ is an ontology containing OWL resource template rules. Service processor MUST have only one active sitemap ontology. Service-specific sitemap ontologies can be (remotely) loaded, shared, and extended by processors.

## 4.1 Resource templates

_Resource template_ defines a class of Linked Data resources. Resource template consists of two sub-templates:
* URI template that defines a class of resources which are identified by a matching URI [[JAXRS](#ref-jax-rs)]
* SPARQL query template that defines a class of queries used to generate representations of said resources [[SPIN](#ref-spin)]

URI templates MUST be relative, and thus independent of the host of the server (or context path on which the server is deployed). URI templates are matched against the _relative Request-URI_, which is obtained by relativizing Request-URI against the base URI of the server. If there are several matching templates, the most specific one MUST be chosen using a priority algorithm [[JAX-RS](#rdf-jax-rs)].

SPIN template calls (instances of the template class) can have arguments. At execution time, the query will already have the variables declared in the argument descriptors pre-assigned with the arguments in the template call. `?this` variable has a special meaning (following the convention of SPIN): it represents the context resource, and its value MUST always be bound to the absolute Request-URI. For the purposes of Linked Data serving, the query templates MUST only be `DESCRIBE` or `CONSTRUCT` templates.

Resource templates SHOULD be defined in a sitemap ontology using OWL class restrictions [[OWL](#ref-owl)], Linked Data API vocabulary [[LDA](#ref-linked-data-api)], and SPIN vocabulary [[SPIN](#ref-spin)]. The following example defines a catch-all class of Linked Data resources, as it defines a URI template matching all Request-URIs, and will result in the default `DESCRIBE` description of the resource:
```
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix gp: <http://processor.graphity.org/ontology#> .
@prefix sp: <http://spinrdf.org/sp#> .
@prefix spin: <http://spinrdf.org/spin#> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .

:Resource a owl:Class, gp:Template ;
    rdfs:subClassOf foaf:Document ,
    gp:uriTemplate "/{path: .*}" ;
    spin:query :Describe .

:Describe a sp:Query, sp:Describe ;
    sp:text """DESCRIBE ?this"""^^xsd:string .
```

## 4.2 GET

4.2.1 If relative Request-URI matches one or more URI templates in the sitemap ontology, the most specific one is chosen and related query template (attached to the same resource template) is used to generate a SPARQL query. The query is executed against the SPARQL service, and if the RDF result is not empty, processor MUST return it as the representation of context resource with **200 OK** status code.

4.2.2 If the relative Request URI does not match any URI template in the sitemap ontology, processor MUST return **404 Not Found** response.

4.2.3 If the RDF result of the query is empty, processor MUST return **404 Not Found** response.

## Containers and pagination

_Container_ is a resource which representation is paginated and served as multiple page resources by the processor. Containers MUST be explicitly identified in the sitemap ontology by specifying RDF type. Containers MUST redirect to the first page.

Page resources MUST have their own resource templates in the sitemap ontology. Page description SHOULD include descriptions of the container and previous/next pages, as required by HATEOS [[REST](#ref-rest)].

Page description SHOULD be obtained by dynamically setting `LIMIT` and `OFFSET` on the generated SPARQL query. Query templates SHOULD NOT include explicit `LIMIT` or `OFFSET` clauses.

The following example shows a template of container resource:
```
# namespace prefixes not repeated

:Container a owl:Class, gp:Template ;
    rdfs:subClassOf foaf:Document, ldp:Container, sioc:Container ;
    gp:limit 0 ; # required
    gp:offset 20 ;
    gp:orderBy "title"^^xsd:string ;
    gp:desc true ;
    gp:uriTemplate "/container" ;
    spin:query :DescribeResources .

:DescribeResources a sp:Query, sp:Describe ;
      sp:text """DESCRIBE ?subject WHERE {
    {
        SELECT ?subject
        WHERE {
            ?subject ?property ?object .
        }
    } .
}"""^^xsd:string .
```

When processor will be transforming request with a relative Request-URI matching the above template such as `/container`, it will redirect to ``/container?limit=0&offset=20&order-by=title&`` and execute the following SPARQL query:
```
DESCRIBE ?subject WHERE {
    {
        SELECT ?subject
        WHERE {
            ?subject ?property ?object .
        }
        LIMIT 0
        OFFSET 20
        ORDER BY ?title
    } .
}
```

# References

<dl>
  <dt><a id="ref-http">[HTTP]</a></dt>
  <dd><a href="http://www.w3.org/Protocols/rfc2616/rfc2616.html">Hypertext Transfer Protocol -- HTTP/1.1</a></dd>
  <dt><a id="ref-jax-rs">[JAXRS]</a></dt>
  <dd><a href="http://jcp.org/aboutJava/communityprocess/final/jsr311/index.html">JSR-000311 JAX-RS: The Java API for RESTful Web Services</a></dd>
  <dt><a id="ref-linked-data">[LINKEDDATA]</a></dt>
  <dd><a href="http://www.w3.org/DesignIssues/LinkedData.html">Linked Data</a></dd>
  <dt><a id="ref-linked-data-api">[LDA]</a></dt>
  <dd><a href="https://code.google.com/p/linked-data-api/wiki/API_Vocabulary">Vocabulary & Configuration</a></dd>
  <dt><a id="ref-media-types">[MEDIATYPES]</a></dt>
  <dd><a href="http://www.w3.org/2008/01/rdf-media-types">Media Types Issues for Text RDF Formats</a></dd>
  <dt><a id="ref-owl">[OWL]</a></dt>
  <dd><a href="http://www.w3.org/TR/2004/REC-owl-features-20040210/">OWL Web Ontology Language
Overview</a></dd>
  <dt><a id="ref-rdf">[RDF]</dt>
  <dd><a href="http://www.w3.org/TR/rdf-mt/">RDF Semantics</a></dd>
  <dt><a id="ref-rest">[REST]</dt>
  <dd><a href="http://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm">Architectural Styles and
the Design of Network-based Software Architectures</a></dd>
  <dt><a id="ref-sparql">[SPARQL]</a></dt>
  <dd><a href="http://www.w3.org/TR/sparql11-query/">SPARQL 1.1 Query Language</a></dd>
  <dt><a id="ref-sparql-desc">[SPARQLDESC]</a></dt>
  <dd><a href="http://www.w3.org/TR/sparql11-service-description/">SPARQL 1.1 Service Description</a></dd>
  <dt><a id="ref-sparql-protocol">[SPARQLPROT]</a></dt>
  <dd><a href="http://www.w3.org/TR/rdf-sparql-protocol/">SPARQL Protocol for RDF</a></dd>
  <dt><a id="ref-spin">[SPIN]</a></dt>
  <dd><a href="http://spinrdf.org/spin.html">SPIN - Modeling Vocabulary</a></dd>
</dl>