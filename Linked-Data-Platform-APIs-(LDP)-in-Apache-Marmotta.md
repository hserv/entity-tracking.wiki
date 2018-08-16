# LDP in Apache Marmotta

[Apache Marmotta 3.4.0](http://marmotta.apache.org/) supports [LDP](https://www.w3.org/TR/ldp/) (_Linked Data Platform_) with the restriction that only supports a Basic Container (_LDP-BC_). LDP writes and reads RDF using HTTP methods (i.e. _GET, POST, PUT, DELETE_). In addition, LDP supports resources (_LDPR_) that contain RDF (_LDP-RS_) or non-RDF resources (_LDP-NR_) such as binary sources.

The LDP functionalities live in Apache Marmotta under `/ldp`. If you need more information, you can jump at the official [documentation](http://marmotta.apache.org/platform/ldp-module.html).

This tutorial will walk you through the functionalities that Apache Marmotta provides for LDP. Also, take a look at some [examples](https://www.w3.org/TR/ldp-primer/) provided by the W3C. 

> In this tutorial, you can copy and paste the data and commands, but you can [download](https://ufile.io/9u9mg) the data folder if you want.

> We will use the Case Management ontology for the examples provided. Go ahead and take a look at the ontology [here](https://github.com/hserv/entity-tracking/wiki).

# LDP Operations 

## Create
### LDP-RS
LDP-RS is a resource that is represented as RDF only. In order to create a resource in Apache Marmotta, we could make a `POST` to the `/ldp` service. 

Let's create a Case Management. First, we define our case management as follows.

* **Data** (`hs/case.ttl`)
```
@prefix hslynk: <http://hslynk.com/ontologies/case-management/> .
@prefix dct:  <http://purl.org/dc/terms/> .

<> a hslynk:Case ;
    dct:title "Contract personal with the skills for Case Management."^^xsd:string .
```

Once defined the RDF data, we tell the service that the RDF we are trying to store has the format `text/turtle`, and later we suggest to LDP how to create the URI with the `Slug` header (in this case _Contractor_)
```
 curl -iX POST \
      -H "Content-Type: text/turtle" \
      -H "Slug: Contractor" \
      --data @hs/case.ttl http://localhost:8080/ldp
```
> **Note:** If the format provided in the ``Content-Type`` header is not recognized, the resource will be stored as an LDP-NR.

> The `Slug` header suggests LDP how to create the URI for the resource. 

Congrats, we have successfully created our Case Management. Now, the `Contractor` case lives under the URI `http://localhost:8080/ldp/Contractor`.

* **Result**
```
HTTP/1.1 201 Created
Server: Apache Marmotta/3.4.0 (build 0)
ETag: W/"1533502251000"
Last-Modified: Sun, 05 Aug 2018 20:50:51 GMT
Link: <http://wiki.apache.org/marmotta/LDPImplementationReport/2014-09-16>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
Location: http://localhost:8080/ldp/Contractor
Content-Length: 0
Date: Sun, 05 Aug 2018 20:50:51 GMT
```

### LDP-NR
LDP-NR are those resources that are not RDF. These data can vary from binary data to images or text files. 

So, we can store not only RDF in Apache Marmotta. So let's add our company picture to our _contractor_ case. 
* **Data** (_hs/logo.png_)

![logo.png](http://www.servinglynk.com/images/TopLogo.png)

As before, we specify the file format and suggest a name for URI (_hslyn logo_).
```sh
curl -iX POST -H "Content-Type: image/png" \
     -H "Slug: hslynk logo" \
     --data-binary @hs/logo.png http://localhost:8080/ldp/Contractor
```
That's all, we have added our logo to the LDP container.
* **Result**
```
HTTP/1.1 100 Continue

HTTP/1.1 201 Created
Server: Apache Marmotta/3.4.0 (build 0)
ETag: W/"1533503038000"
Last-Modified: Sun, 05 Aug 2018 21:03:58 GMT
Link: <http://wiki.apache.org/marmotta/LDPImplementationReport/2014-09-16>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
Link: <http://localhost:8080/ldp/Contractor/hslynk-logo>; rel="describedby"; anchor="http://localhost:8080/ldp/Contractor/hslynk-logo.png"
Location: http://localhost:8080/ldp/Contractor/hslynk-logo.png
Content-Length: 0
Date: Sun, 05 Aug 2018 21:03:58 GMT
```

#### Interaction Model
By default, LDP creates a container (_LDPC_) that accepts (_POST_) new resources. However, you can create a resource LDPR (default for LDP-NR) if you don’t want to accept new resources. To do so, you can specify the type while creating resources, just add a `Link` header while creating.
```
 -H 'Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"'
```

## Read
For reading the content of a resource, you can make a `HTTP GET` to the resource you are looking for. 

Let's read our contractor `Case` resource.

```
curl -i -H "Accept: text/turtle" http://localhost:8080/ldp/Contractor
```
> **Note:** You need to provide a supported format in the `Accept` header.

* **Result**
```
HTTP/1.1 200 OK
Server: Apache Marmotta/3.4.0 (build 0)
Accept-Patch: application/rdf-patch
Accept-Post: text/turtle, application/ld+json, application/rdf+xml, text/n3, */*
Allow: HEAD, DELETE, POST, GET, OPTIONS, PUT, PATCH
ETag: W/"1533503038000"
Last-Modified: Sun, 05 Aug 2018 21:03:58 GMT
Link: <http://wiki.apache.org/marmotta/LDPImplementationReport/2014-09-16>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
Content-Type: text/turtle
Transfer-Encoding: chunked
Date: Sun, 05 Aug 2018 21:08:32 GMT

@prefix ldp: <http://www.w3.org/ns/ldp#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix parent: <http://localhost:8080/ldp/> .
@prefix child: <http://localhost:8080/ldp/Contractor/> .
@prefix this: <http://localhost:8080/ldp/Contractor#> .

parent:Contractor a ldp:Resource , ldp:RDFSource , ldp:Container , ldp:BasicContainer ;
	ldp:interactionModel ldp:Container ;
	dcterms:created "2018-08-05T15:50:51.000-05:00"^^xsd:dateTime ;
	dcterms:modified "2018-08-05T16:03:58.000-05:00"^^xsd:dateTime ;
	ldp:contains child:hslynk-logo.png ;
	a <http://hslynk.com/ontologies/case-management/Case> ;
	dcterms:title "Contract personal with the skills for Case Management."^^xsd:string 
```

Wait a moment... That is a lot of information! Why did LDP return `ldp` types in the RDF (information of the container)? By default, when reading, LDP returns all data, but you can retrieve only the content of the resource by providing the `Prefer` header.

So, now let's only retrieve the information that we need:
```
curl -i -H "Accept: text/turtle" \
     -H 'Prefer: return=representation; omit="http://www.w3.org/ns/ldp#PreferMinimalContainer http://www.w3.org/ns/ldp#PreferContainment"' \
     http://localhost:8080/ldp/Contractor
```

* **Result**
```
HTTP/1.1 200 OK
Server: Apache Marmotta/3.4.0 (build 0)
Accept-Patch: application/rdf-patch
Accept-Post: text/turtle, application/ld+json, application/rdf+xml, text/n3, */*
Allow: HEAD, DELETE, POST, GET, OPTIONS, PUT, PATCH
ETag: W/"1533503038000"
Last-Modified: Sun, 05 Aug 2018 21:03:58 GMT
Link: <http://wiki.apache.org/marmotta/LDPImplementationReport/2014-09-16>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
Preference-Applied: return="representation"
Content-Type: text/turtle
Transfer-Encoding: chunked
Date: Sun, 05 Aug 2018 21:11:03 GMT

@prefix ldp: <http://www.w3.org/ns/ldp#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix parent: <http://localhost:8080/ldp/> .
@prefix child: <http://localhost:8080/ldp/Contractor/> .
@prefix this: <http://localhost:8080/ldp/Contractor#> .

parent:Contractor a <http://hslynk.com/ontologies/case-management/Case> ;
	dcterms:title "Contract personal with the skills for Case Management."^^xsd:string .
```

That is exactly what we were looking for, but I want also to see what content our logo has. Easy, we can also read non-RDF resources (LDP-NR) in the same way. For example:
```
curl -I http://localhost:8080/ldp/Contractor/hslynk-logo.png
```

* **Result**
```
HTTP/1.1 200 OK
Server: Apache Marmotta/3.4.0 (build 0)
Allow: HEAD, DELETE, GET, OPTIONS, PUT
ETag: "8b1bb6bcbe1a8b1dcb2e9e111cc0f7a8"
Last-Modified: Sun, 05 Aug 2018 21:03:58 GMT
Link: <http://wiki.apache.org/marmotta/LDPImplementationReport/2014-09-16>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
Link: <http://www.w3.org/ns/ldp#NonRDFSource>; rel="type"
Link: <http://localhost:8080/ldp/Contractor/hslynk-logo>; rel="describedby"
Link: <http://localhost:8080/ldp/Contractor/hslynk-logo>; rel="meta"
Content-Type: image/png
Content-Length: 0
Date: Sun, 05 Aug 2018 21:13:17 GMT
```
As expected, we can see that our logo has a non resource (LDR-NR) type. It also has a content-length zero since we didn't store any RDF.

Additionally, if we take a look to our Contractor case again, we can see that LDP added a `ldp:contains` property to our logo. This is because Marmotta cross-references an LDP-NR with its associated LDP-RS using `meta` and `content` links.
```
curl -i -H "Accept: text/turtle" http://localhost:8080/ldp/Contractor
```
* **Result**
```
HTTP/1.1 200 OK
Server: Apache Marmotta/3.4.0 (build 0)
Accept-Patch: application/rdf-patch
Accept-Post: text/turtle, application/ld+json, application/rdf+xml, text/n3, */*
Allow: HEAD, DELETE, POST, GET, OPTIONS, PUT, PATCH
ETag: W/"1533503038000"
Last-Modified: Sun, 05 Aug 2018 21:03:58 GMT
Link: <http://wiki.apache.org/marmotta/LDPImplementationReport/2014-09-16>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
Content-Type: text/turtle
Transfer-Encoding: chunked
Date: Sun, 05 Aug 2018 21:23:18 GMT

@prefix ldp: <http://www.w3.org/ns/ldp#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix parent: <http://localhost:8080/ldp/> .
@prefix child: <http://localhost:8080/ldp/Contractor/> .
@prefix this: <http://localhost:8080/ldp/Contractor#> .

parent:Contractor a ldp:Resource , ldp:RDFSource , ldp:Container , ldp:BasicContainer ;
	ldp:interactionModel ldp:Container ;
	dcterms:created "2018-08-05T15:50:51.000-05:00"^^xsd:dateTime ;
	dcterms:modified "2018-08-05T16:03:58.000-05:00"^^xsd:dateTime ;
	ldp:contains child:hslynk-logo.png ;
	a <http://hslynk.com/ontologies/case-management/Case> ;
	dcterms:title "Contract personal with the skills for Case Management."^^xsd:string .
```

## Update
In order to update a resource, we need the *`ETag`* number of a resource. The `ETag` number is returned in the headers while reading or inserting a resource (_go ahead and look for the `Etag` header in the above results_). We use the `ETag` number with the `If-Match` header to update our resource.

So now, let's add our logo to the contractor case. To do so, we are going to use the `foaf:depiction` property. 
* **Data** (`hs/case_with_logo.ttl`)
```
@prefix hslynk: <http://hslynk.com/ontologies/case-management/> .
@prefix dct:  <http://purl.org/dc/terms/> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .

<> a hslynk:Case ;
    foaf:depiction <Contractor/hslynk-logo.png>;
    dct:title "Contract personal with the skills for Case Management."^^xsd:string .
```

After doing a `HTTP GET` to our Contractor, we see that our `ETag` is the number 1533503038000. So, we update our case using the header `If-Match`.
```
curl -iX PUT -H "Content-Type: text/turtle" \
     -H 'If-Match: W/"1533503038000"' \
     -d @hs/case_with_logo.ttl http://localhost:8080/ldp/Contractor
```

* **Result**
```
HTTP/1.1 200 OK
Server: Apache Marmotta/3.4.0 (build 0)
ETag: W/"1533505007000"
Last-Modified: Sun, 05 Aug 2018 21:36:47 GMT
Link: <http://wiki.apache.org/marmotta/LDPImplementationReport/2014-09-16>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
Content-Length: 0
Date: Sun, 05 Aug 2018 21:36:47 GMT
```
If we see our contractor (see read section), we see that our logo has being added using `foaf` ontology.
```
@prefix ldp: <http://www.w3.org/ns/ldp#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix parent: <http://localhost:8080/ldp/> .
@prefix child: <http://localhost:8080/ldp/Contractor/> .
@prefix this: <http://localhost:8080/ldp/Contractor#> .

parent:Contractor a ldp:Resource , ldp:RDFSource , ldp:Container , ldp:BasicContainer ;
	ldp:interactionModel ldp:Container ;
	dcterms:created "2018-08-05T15:50:51.000-05:00"^^xsd:dateTime ;
	dcterms:modified "2018-08-05T16:36:47.000-05:00"^^xsd:dateTime ;
	ldp:contains child:hslynk-logo.png ;
	a <http://hslynk.com/ontologies/case-management/Case> ;
	<http://xmlns.com/foaf/0.1/depiction> child:hslynk-logo.png ;
	dcterms:title "Contract personal with the skills for Case Management."^^xsd:string .
```

## Delete
In order to delete a container, we just need the container identifier (URI) which might be constructed with the `Slug` header (see the _Create_ section). 
```
curl -iX DELETE http://localhost:8080/ldp/Contractor
```
* **Result**
```
HTTP/1.1 204 No Content
Server: Apache Marmotta/3.4.0 (build 0)
Link: <http://wiki.apache.org/marmotta/LDPImplementationReport/2014-09-16>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Date: Wed, 25 Jul 2018 04:13:21 GMT
```

This operation will delete all data from the container and mark it as ‘used’, so future requests will respond with the HTTP `410 Gone` header.

```
HTTP/1.1 410 Gone
Server: Apache Marmotta/3.4.0 (build 0)
Link: <http://wiki.apache.org/marmotta/LDPImplementationReport/2014-09-16>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Content-Length: 0
Date: Wed, 25 Jul 2018 04:15:04 GMT
```

## Head
The head method can be used in order to obtain basic information from the container such as supported `HTTP methods`, `Etag` header, and accepted mime types. This information is also returned in the `GET` requests.
```
curl --head HEAD http://localhost:8080/ldp/Contractor
```

* **Result**
```
HTTP/1.1 200 OK
Server: Apache Marmotta/3.4.0 (build 0)
Accept-Patch: application/rdf-patch
Accept-Post: text/turtle, application/ld+json, application/rdf+xml, text/n3, */*
Allow: HEAD, DELETE, POST, GET, OPTIONS, PUT, PATCH
ETag: W/"1533505007000"
Last-Modified: Sun, 05 Aug 2018 21:36:47 GMT
Link: <http://wiki.apache.org/marmotta/LDPImplementationReport/2014-09-16>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
Content-Type: text/turtle
Content-Length: 0
Date: Sun, 05 Aug 2018 21:51:08 GMT
```
## PATCH
`PATCH` is another alternative that can be used to update a resource. It follows the same strategy that the `PUT` method, using the `Etag` and `If-Match` headers, but `PATCH` submits an RDF-patch instead of an RDF file. In other words, `PATCH` allows to add or remove triples without the need to resend all the triples. This means that the information sent within the requests correspond only to adding/deleting operations rather than a complete RDF file with modifications.

`PATCH` requires the header `Accept-Patch` in order to define the format file to be used in the request. Currently, Apache Marmotta only supports RDF-patch (`MIME Type: application/rdf-patch`). A complete description of this file format, its syntaxis and features can be accessed on the working draft of its [specification](https://afs.github.io/rdf-patch/).

Back to our example, let's suppose we want to replace the title of our Case. This action can be split into two RDF-patch operations. Delete the old title triple and add a new one with the correct title. So, in the file `case_edit.rdfp`, we delete (`D`) the triple with the title `Contract personal with the skills for Case Management.`, and add the triple with the title `Contract personal with the skills for Case Management. This is a primordial task.`.

* **Data** (`hs/case_edit.rdfp`)
```
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix hslynk: <http://hslynk.com/ontologies/case-management/> .
@prefix dct:  <http://purl.org/dc/terms/> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .

D <http://localhost:8080/ldp/Contractor> dct:title "Contract personal with the skills for Case Management."^^xsd:string .
A <http://localhost:8080/ldp/Contractor> dct:title "Contract personal with the skills for Case Management. This is a primordial task."^^xsd:string .
```
And to update the title triple in the Marmotta triplestore, we just have to look for the `ETag` (e.g. `ETag` = `1534114207000`) number and send a `PATCH` request as follows:
```
curl -iX PATCH -H "Content-Type: application/rdf-patch" \                                         
     -H 'If-Match: W/"1534114207000"' \
     -d @hs/case_edit.rdfp http://localhost:8080/ldp/Contractor
```

And that's all, we have updated our Contractor case title, and we will get a response as follows:
* **Result**
```
HTTP/1.1 204 No Content
Server: Apache Marmotta/3.4.0 (build 0)
ETag: W/"1534114802000"
Last-Modified: Sun, 12 Aug 2018 23:00:02 GMT
Link: <http://wiki.apache.org/marmotta/LDPImplementationReport/2014-09-16>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
Date: Sun, 12 Aug 2018 23:00:11 GMT
```

> Notice that due the Marmotta's implementation of RDF-patch it is not possible to use the diamond operator `<>`, it is mandatory to use the complete URI of the resources.


# Using the Case Management Ontology
Okay, we have created a Case Contractor, but wait a minute we can have goals, plans, or milestones. So let's start by setting a goal for our case now that we are experts on LDP.

```

```
Next, let's add a plan to our goal.

Finally, we will add a milestone to our plan.


# Using the Service Transactions Ontology
In order to continue with the LDP explanation, we are going to make use of the [Service Transactions Ontology](http://www.visualdataweb.de/webvowl/#iri=https://raw.githubusercontent.com/hserv/entity-tracking/master/service_transaction_ontology/service_transaction.ttl). Let’s first define our LDP containers.

_In this tutorial we will create three containers based on the main classes of the ontology, however, in a real application scenario, the number and granularity of the containers should be analyzed more consciously._

## ServiceTransaction
This container handles the information of ServiceTransactions, referrals, services and siteServices. The base URI for this container is `localhost:8080/ldp/serviceTransaction`.

In order to create the container, we execute the following request.
```
curl -iX POST \
  	-H "Content-Type: text/turtle" \
  	-H "Slug: serviceTransaction" \
  	--data @hs/baseServiceTransaction.ttl http://localhost:8080/ldp
```
* **Data (hs/baseServiceTransaction.ttl)**
```
@prefix ldp: <http://www.w3.org/ns/ldp#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
 
<> a ldp:Container, ldp:BasicContainer ;
	dcterms:title "Service Transations Container" ;
	dcterms:description "This container handles the information of ServiceTransactions, referrals, services and siteServices." .
```
This operation should return a `201 Created response` meaning that the container was created sucessfully.

Now that the container is created we can our first ServiceTransaction record. That could be perform by adding a new resource to the container as follows:
```
curl -iX POST \
  	-H "Content-Type: text/turtle" \
  	-H "Slug: st1" \
     -H 'Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"' \
  	--data @st1.ttl http://localhost:8080/ldp/serviceTransaction
```
