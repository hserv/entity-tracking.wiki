# LDP in Apache Marmotta

[Apache Marmotta 3.4.0](http://marmotta.apache.org/) supports LDP (_Linked Data Platform_) with the restriction that only supports a Basic Container (_LDP-BC_). LDP writes and reads RDF using HTTP methods (i.e. _GET, POST, PUT, DELETE_). In addition, LDP supports resources (_LDPR_) that contain RDF (_LDP-RS_) or non-RDF resources (_LDP-NR_) such as binary sources.

The LDP functionalities live in Apache Marmotta under `/ldp`. If you need more information, you can jump at the official [documentation](http://marmotta.apache.org/platform/ldp-module.html).

This tutorial will walk you through the functionalities that Apache Marmotta provides for LDP. **We will use the following dataset in case you want to try on your own.**

## Create
### LDP-RS
LDP-RS is a resource that is represented as RDF only. In order to create a resource in Apache Marmotta, we could do the following: 
```
 curl -iX POST \
      -H "Content-Type: text/turtle" \
      -H "Slug: My Case" \
      --data @hs/case.ttl http://localhost:8080/ldp
```
> **Note:** If the format provided in the ``Content-Type`` header is not recognized, the resource will be stored as an LDP-NR.

> The `Slug` header suggests LDP how to create the URI for the resource. 

* **Data** (`hs/case.ttl`)
```
@prefix hslynk: <http://hslynk.com/ontologies/case-management/> .
@prefix dct:  <http://purl.org/dc/terms/> .

<> a hslynk:Case ;
    dct:title "This is my Case"^^xsd:string .
```
* **Result**
```
HTTP/1.1 201 Created
Server: Apache Marmotta/3.4.0 (build 0)
ETag: W/"1532298797000"
Last-Modified: Sun, 22 Jul 2018 22:33:17 GMT
Link: <http://wiki.apache.org/marmotta/LDPImplementationReport/2014-09-16>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
Location: http://localhost:8080/ldp/My-Case
Content-Length: 0
Date: Sun, 22 Jul 2018 22:33:17 GMT
```

### LDP-NR
LDP-NR are those resources that are not RDF. These data can vary from binary data to images or text files. For example, let's insert an image: 
```sh
curl -iX POST -H "Content-Type: image/png" \
     -H "Slug: hslynk logo" \
     --data-binary @hs/logo.png http://localhost:8080/ldp/My-Case
```
* **Data** (_hs/logo.png_)
![logo.png](http://www.servinglynk.com/images/TopLogo.png)

* **Result**
```
HTTP/1.1 100 Continue

HTTP/1.1 201 Created
Server: Apache Marmotta/3.4.0 (build 0)
ETag: W/"1532299631000"
Last-Modified: Sun, 22 Jul 2018 22:47:11 GMT
Link: <http://wiki.apache.org/marmotta/LDPImplementationReport/2014-09-16>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
Link: <http://localhost:8080/ldp/My-Case/hslynk-logo>; rel="describedby"; anchor="http://localhost:8080/ldp/My-Case/hslynk-logo.png"
Location: http://localhost:8080/ldp/My-Case/hslynk-logo.png
Content-Length: 0
Date: Sun, 22 Jul 2018 22:47:11 GMT
```

#### Interaction Model
By default, LDP creates a container (_LDPC_) that accepts (_POST_) new resources. However, you can create a a resource LDPR (default for LDP-NR) if you don’t want to accept new resources. To do so, you can specify the type while creating resources, just add a `Link` header while creating.
```
 -H 'Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"'
```

## Read
In general for reading, you can make a `HTTP GET` to the resource you are looking for. So, let's read our `:Case` resource.

```
curl -i -H "Accept: text/turtle" http://localhost:8080/ldp/My-Case
```
> **Note:** You need to provide a supported format in the `Accept` header.

* **Result**
```
HTTP/1.1 200 OK
Server: Apache Marmotta/3.4.0 (build 0)
Accept-Patch: application/rdf-patch
Accept-Post: text/turtle, application/ld+json, application/rdf+xml, text/n3, */*
Allow: POST, PATCH, GET, DELETE, OPTIONS, PUT, HEAD
ETag: W/"1532298797000"
Last-Modified: Sun, 22 Jul 2018 22:33:17 GMT
Link: <http://wiki.apache.org/marmotta/LDPImplementationReport/2014-09-16>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
Content-Type: text/turtle
Transfer-Encoding: chunked
Date: Sun, 22 Jul 2018 22:37:20 GMT

@prefix ldp: <http://www.w3.org/ns/ldp#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix parent: <http://localhost:8080/ldp/> .
@prefix child: <http://localhost:8080/ldp/My-Case/> .
@prefix this: <http://localhost:8080/ldp/My-Case#> .

parent:My-Case a ldp:Resource , ldp:RDFSource , ldp:Container , ldp:BasicContainer ;
	ldp:interactionModel ldp:Container ;
	dcterms:created "2018-07-22T17:33:17.000-05:00"^^xsd:dateTime ;
	dcterms:modified "2018-07-22T17:33:17.000-05:00"^^xsd:dateTime ;
	a <http://hslynk.com/ontologies/case-management/Case> ;
	dcterms:title "This is my Case"^^xsd:string .
```

But wait a moment, why did LDP returned `ldp` types in the RDF. By default, when reading, LDP returns all data, but you can retrieve only the content of the resource by providing the `Prefer` header. For example:
```
curl -i -H "Accept: text/turtle" \
     -H 'Prefer: return=representation; omit="http://www.w3.org/ns/ldp#PreferMinimalContainer http://www.w3.org/ns/ldp#PreferContainment"' \
     http://localhost:8080/ldp/My-Case
```

* **Result**
```
HTTP/1.1 200 OK
Server: Apache Marmotta/3.4.0 (build 0)
Accept-Patch: application/rdf-patch
Accept-Post: text/turtle, application/ld+json, application/rdf+xml, text/n3, */*
Allow: POST, PATCH, GET, DELETE, OPTIONS, PUT, HEAD
ETag: W/"1532300554000"
Last-Modified: Sun, 22 Jul 2018 23:02:34 GMT
Link: <http://wiki.apache.org/marmotta/LDPImplementationReport/2014-09-16>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
Preference-Applied: return="representation"
Content-Type: text/turtle
Transfer-Encoding: chunked
Date: Sun, 22 Jul 2018 23:13:39 GMT

@prefix ldp: <http://www.w3.org/ns/ldp#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix parent: <http://localhost:8080/ldp/> .
@prefix child: <http://localhost:8080/ldp/My-Case/> .
@prefix this: <http://localhost:8080/ldp/My-Case#> .

parent:My-Case a <http://hslynk.com/ontologies/case-management/Case> ;
	<http://xmlns.com/foaf/0.1/depiction> child:hslynk-logo.png ;
	dcterms:title "This is my Case"^^xsd:string .
```

We can also read non-RDF resources (LDP-NR). For example:
```
curl -I http://localhost:8080/ldp/My-Case/hslynk-logo.png
```

* **Result**
```
HTTP/1.1 200 OK
Server: Apache Marmotta/3.4.0 (build 0)
Allow: GET, DELETE, OPTIONS, PUT, HEAD
ETag: "8b1bb6bcbe1a8b1dcb2e9e111cc0f7a8"
Last-Modified: Sun, 22 Jul 2018 22:47:11 GMT
Link: <http://wiki.apache.org/marmotta/LDPImplementationReport/2014-09-16>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
Link: <http://www.w3.org/ns/ldp#NonRDFSource>; rel="type"
Link: <http://localhost:8080/ldp/My-Case/hslynk-logo>; rel="describedby"
Link: <http://localhost:8080/ldp/My-Case/hslynk-logo>; rel="meta"
Content-Type: image/png
Content-Length: 0
Date: Sun, 22 Jul 2018 22:49:14 GMT
```

## Update
In order to update a resource, we need the `ETag` number of a resource. The `ETag` number is returned in the headers while reading a resource (_go ahead and look for the `Etag` field in the results of the read examples_).

So now, let's add the `foaf:depiction` property to our `:Case`.
```
curl -iX PUT -H "Content-Type: text/turtle" \
     -H 'If-Match: W/"1532300047000"' \
     -d @hs/case_edited.ttl http://localhost:8080/ldp/My-Case
```

* **Data** (`hs/case_edited.ttl`)
```
@prefix hslynk: <http://hslynk.com/ontologies/case-management/> .
@prefix dct:  <http://purl.org/dc/terms/> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .

<> a hslynk:Case ;
    foaf:depiction <My-Case/hslynk-logo.png>;
    dct:title "This is my Case"^^xsd:string .
```

* **Result**
```
HTTP/1.1 200 OK
Server: Apache Marmotta/3.4.0 (build 0)
ETag: W/"1532300554000"
Last-Modified: Sun, 22 Jul 2018 23:02:34 GMT
Link: <http://wiki.apache.org/marmotta/LDPImplementationReport/2014-09-16>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
Content-Length: 0
Date: Sun, 22 Jul 2018 23:02:34 GMT
```

## Delete
In order to delete a container, we just need the container identifier (URI) which might be constructed with the `Slug` header (see the _Create_ section). 
```
curl -iX DELETE http://localhost:8080/ldp/My-Case
```
* **Result**
```
HTTP/1.1 204 No Content
Server: Apache Marmotta/3.4.0 (build 0)
Link: <http://wiki.apache.org/marmotta/LDPImplementationReport/2014-09-16>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Date: Wed, 25 Jul 2018 04:13:21 GMT
```

This operation will delete all data from the container and mark it as ‘used’, so future requests will respond with the HTTP 410 Gone header.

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
curl --head http://localhost:8080/marmotta/ldp/My-Case
```

* **Result**
```
HTTP/1.1 200 OK
Server: Apache Marmotta/3.4.0 (build 0)
Accept-Patch: application/rdf-patch
Accept-Post: text/turtle, application/ld+json, application/rdf+xml, text/n3, */*
Allow: HEAD, DELETE, POST, GET, OPTIONS, PUT, PATCH
ETag: W/"1532492812000"
Last-Modified: Wed, 25 Jul 2018 04:26:52 GMT
Link: <http://wiki.apache.org/marmotta/LDPImplementationReport/2014-09-16>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
Content-Type: text/turtle
Content-Length: 0
Date: Wed, 25 Jul 2018 04:28:10 GMT
```
