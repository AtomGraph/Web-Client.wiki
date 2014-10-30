Reinventing Web applications
============================

The year is 2013, and you are still writing source code to build Web applications? We at Graphity want to show
you that the current Web application architectural approaches are obsolete, ineffective, and cost more than you
probably realize. We want to help you on the way to the [Semantic Web](http://www.w3.org/2001/sw/), which is
already imminent. But more on that later.

Before you jump on the next Web application framework or another key-value store bandwagon, let's take a step
back and look at what the Web and its applications are made of.

The Web
-------

The Web as we know it consists of network of webpages, or more generally of human-readable documents and services.
Web 2.0 also brought a network of APIs, or machine-readable documents and (mostly RESTful) services.
Unfortunately, the human- and machine-readable networks exist largely in parallel. First of all, not all websites
provide an API access. There is a bigger problem however -- the one of standardization.

We all know what standards the webpages are made of -- HTML, CSS, and JavaScript are the technologies that
enable any web browser to talk to almost any website on the human-readable Web. It does not matter what domain
the website represents -- an online bookshop, a dating site, a netbank, or a failblog for the lulz -- thanks to
the standards, we can communicate with them through the same browser software and uniform components such as
hyperlinks and form controls.

The APIs
--------

What about the machine-readable Web 2.0? Sure, we have HTTP and REST, JSON and XML -- they make up the majority
of modern APIs. Does that mean that any Web 2.0 API can talk to any other API? Sadly, the answer is _no_. The
APIs use different data models and serialization formats, and even if they use the same ones, the data cannot be
directly mapped from one domain model to the other.

![API growth 2005-2012](http://blog.programmableweb.com/wp-content/api-growth-6k-600x343.png)

_Exponential API growth. Source: The Programmable Web_

As a result, you cannot have your faiblog entries reposted on Twitter or vica versa, unless there is a built-in
connector or 3rd party software that integrates this specific pair of services. If you run your own site or
application, you need a connector for each of the services you want to integrate, and as it likely has its own
API, it provides yet another custom-made format and/or specification.

What we have here, is a fundamental problem of standardization: Web 2.0 APIs are machine-readable, but they
cannot _natively_ communicate with each other as the is no standard communication protocol. Surely, a
standardization problem never stopped developers and businesses from getting things done, and Web services and
APIs get integrated all the time. From glue-code hacked in 10 minutes, to specialized connector services, to
full-blown industries built around data integration (see [IPaaS](http://www.gartner.com/it-glossary/information-platform-as-a-service-ipaas/)),
massive amounts of software are developed worldwide just to get the this ever-growing network of machine-readable
nodes to intercommunicate.

The costs
---------

You probably already knew all of the above. By looking at the state of the machine-readable Web, it is safe to
predict that the demand for data integration is rapidly increasing, internally in organizations as well as
globally. Consider that for a moment with the following factors:
* pair-wise integration with N service nodes requires N connectors, the total sum approaching N^2 in a global increasingly interconnected network
* implementation of service connectors consume expensive developer hours and deal with data conversions code
* source code is prone to bugs: more source code means more bugs
* proprietary integration platforms make the process easier and more user-friendly, but still provide the old many-to-many solution and also put the customer in a lock-in with switching-costs
* data conversion code is also prone to poor performance, as there are theoretical and practical mismatches between data models (such as object-oriented, relational, XML, JSON, RDF etc.) that eventually lead to leaky abstractions
* imperative languages suffer from poor concurrency, while declarative languages are becoming popular (see [The Downfall of Imperative Programming](http://fpcomplete.com/the-downfall-of-imperative-programming/)).

Many-to-many data integration approach does not scale and leads to exponential costs over the long term. The general "(Web) application is domain-specific source code" paradigm has become obsolete. Software cannot be un-written and billions of dollars are already spent on systems that were outdated before they even got installed. But how can we avoid this in the future? We need to take a fresh look at Web applications. The solution consists of the following:

* _uniform data model_. It is the hub in the scalable [spoke-hub distribution](http://en.wikipedia.org/wiki/Spoke-hub_distribution_paradigm) where different incompatible data models are the spokes, and through which universal [pivotal data conversion](http://en.wikipedia.org/wiki/Data_conversion#Pivotal_conversion) occurs. It is the [Unicode](http://en.wikipedia.org/wiki/Unicode) of data models.
* _generic Web applications_. Implemented in a declarative fashion, they work natively on the uniform data model.
* _quality data!_ The quality of data determines the quality of the application that is free of domain logic.

The above points are no less than a recipe for the implementation of the bottom layer of Semantic Web: data
integration on a global scale. We will show how Graphity helps you with all of the options, so you can focus on
building great apps and enriching your data.

Linked Data
-----------

We do not need to invent the uniform data model, as it has been around for almost 10 years and is very
well-standardized. It is the W3C [Resource Description Framework](http://www.w3.org/standards/techs/rdf), or RDF.

The shape of RDF data model is a graph, or a network of nodes (by comparison, XML data model is tree-shaped).
The graph is formed from statements that have a stable triple form. RDF has its own standard query language called
[SPARQL](http://www.w3.org/standards/techs/sparql) (just like the relational model has SQL), which operates on
graph pattern matching. Related RDF terms are usually grouped into [ontologies](http://www.w3.org/standards/semanticweb/ontology) (semantic vocabularies).

When published on the Web, RDF data (usually in conjunction with SPARQL endpoints) is called [Linked Data](http://www.w3.org/standards/semanticweb/data).
RDF and Linked Data have the following advantages:
* explicit global identifiers (URIs) allow linking databases at an unprecedented level of granularity
* databases are schema-less and effortless to merge (when was the last time you effortlessly merged relational
databases?)
* various pair-wise incompatible data models and formats can be reconciled using RDF as the uniform intermediary
* the vocabularies used to describe the data can be globally shared, extended, and reused
* application logic can be moved to data, making them more generic, and the data -- more explicit and reusable
* standard technologies and extensive tool support make the switching-costs negligible

URIs can identify both informational and real-world resources, which means that RDF can be used to encode
metadata about documents, systems, other data, as well as the real world (although there is a [special case](http://www.w3.org/TR/cooluris/#semweb)
in Linked Data access, as real-world objects obviously cannot be retrieved as information).

In other words, Linked Data is the native fabric of the machine-readable Web. It is the only standard solution to
global data integration for which the demand is increasing, and the first one to transcend the decades-long data
silos while providing linear costs over the long term.
In fact, Google and Facebook have both developed proprietary closed-wall platforms as alternatives to Linked Data: [Knowledge Graph](http://www.google.com/insidesearch/features/search/knowledge.html) and
[Open Graph](http://developers.facebook.com/docs/concepts/opengraph/), respectively. If you're not using Linked Data yet, we strongly encourage you to do yourself a favor and start now!

Linked Data platform
--------------------

For the first time, RDF and Linked Data enable an era of generic semantic Web applications. Generic applications
operate on data independently of its domain (as long as it is provided in the uniform data model), and lay the
background for the Semantic Web vision of intelligent agents. Given growing data volumes and domain specialization,
genericness results in scalability and flexibility.

First, we need to establish that only applications natively operating on RDF can be made generic on a global scale.
It means that applications operating on different data models, including applications that operate on RDF by
mapping it onto intermediate models such as object-oriented, cannot be made generic and scale, as the data model
mismatch discards the uniformity and flexibility of RDF.

Secondly, we need to interpret Linked Data as an application of the [REST](http://en.wikipedia.org/wiki/Representational_state_transfer)
architectural style, which is the reason why the modern Web is so scalable. REST was developed in conjunction with
HTTP and URI, the two specifications that define the generic interface used by all component interactions on the
Web.

Linked Data, as a combination of RDF and REST, forms the prerequisites for generic Web applications. What is
missing, however, is a specification of how exactly the HTTP methods map to operations on RDF data. The W3C is
currently addressing this issue with the [Linked Data Platform](http://www.w3.org/2012/ldp/) effort. Unfortunately, the specification is too general and too complex at the same time. For example, it covers binary resources, but does not take into account SPARQL, which after all is _the_ query language for the Semantic Web. We clearly need a different approach.

We propose a much more focused Linked Data platform architecture: instead of specifying general Linked Data platform behavior, we only specify how Linked Data access maps to SPARQL access on triplestores. The actual configuration of both the Linked Data resources and the SPARQL queries should be left to the application. This architecture closely couples Linked Data with triplestores, but we believe this is an advantage, as volumes of RDF data are growing thanks to its uniformity.

Templates
---------

As it turns out, it is possible to express the Linked Data platform configuration using declarative technologies only, and the key to that is _templates_.

The components of such architecture are:
* a _resource_, which is identified by a URI and has an RDF representation
* a _representation_, either RDF serialization such as RDF/XML or Turte, or (X)HTML
* a _query_, which retrieves RDF representation from a triplestore

RDF resources are often defined in terms of classes. We can define a class of resources which URIs match the same URI template. We can also define a class of RDF resources that share the same shape of RDF representation by attaching it to a template for SPARQL queries. Now, if we assume that resources with the same URI shape have the same representation shape, which is true in RESTful applications, we can consider those two classes of resources equivalent and have a mapping between URI templates and SPARQL templates.

For every request to such platform, it should be able to map the request URI to a SPARQL query, execute it on the triplestore, and return the result as representation of the requested resource. What exactly is the mapping between URI and SPARQL templates is configured in the application. Since there is a simple regex-like syntax for URI templates, and a [SPIN RDF](http://spinrdf.org) syntax for SPARQL queries, we can define the mapping declaratively in an RDF ontology or vocabulary. The Linked Data platform needs to specify some extra rules on how to modify the SPARQL queries in some cases before executing them. One such example is modifying the base query for pagination.

The application might also need to produce representation types other than RDF, usually (X)HTML. This case can also be handled declaratively by using XSLT stylesheets (made of templates) to transform RDF/XML directly into other textual representations. As with all native-RDF approaches, such transformations are not trivial but extremely generic and powerful.

Writing RDF data can also be implemented in the same declarative fashion, using templates, class restrictions, and data quality constraints. The last piece of the declarative read-write Linked Data loop is retrieving user input natively as RDF. Luckily, that is covered by [RDF/POST](http://www.lsrn.org/semweb/rdfpost.html) which provides a way to encode RDF as standard HTML form inputs.

Implications
------------

The implications of such Linked Data platform architecture are far-reaching.

The core specification can be implemented as a generic program, which processes declarative RDF configurations of applications. This is similar to an XSLT processor transforming XML, but the Linked Data processor is instead transforming HTTP requests into HTTP responses. Such program can be implemented in a state-less and functional fashion, as a state machine trough which the configuration runs. Such properties have positive effect on scalability, memory management and parallelism.

The processor is generic, and can be applied for any kind of Linked Data applications regardless of the nature of its data. Its code base is finite, since application logic moves from source code to declarative data. Such logic can again be managed as RDF, for example by building (generic) user interfaces for it, which is a much more intuitive and cheaper approach than writing, building, and debugging source code. Over the long-term, such architecture results in exponentially less source code and lower developer costs compared to current Web applications. If necessary, the generic program can be extended to implement specialized processing.

Declarative Web applications open even more new possibilities. They can be imported from remote locations, merged, forked, managed collaboratively, transformed, queried and so forth. Even the user interface can be developed collaboratively, as generic XSLT stylesheets. It is possible to build a native, multi-tenant RDF meta-platform, which would host multiple such declarative applications and provide user-friendly means to manage them.

Specification
-------------

We are looking for community feedback and support to create a specification for the Linked Data platform architecture explained above. W3C [Declarative Linked Data Apps](http://www.w3.org/community/declarative-apps/) Community Group was created with the purpose of discussing and developing ideas outlined here. Please join!

The goal is to submit the specification to the W3C and reach some kind of official status. The first draft of the specification can be found under [Linked Data Processor specification](Linked-Data-Processor-specification).

Graphity
--------

Graphity is a reference read-write Linked Data platform implementation, from which the processor specification can be extracted. It does not invent any new technology, it simply combines RDF, SPARQL, SPIN, RDF/POST, XSLT and other established technologies into a new Linked Data processing model.

Besides basic processing, Graphity adds features necessary to modern Web applications, such as authentication and authorization, as well as Linked Data features such as browser mode. The full list of Graphity features can be found under [Features](Features).

If you're interested in Linked Data and its applications, give Graphity a go!