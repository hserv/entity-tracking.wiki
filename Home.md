Welcome to the entity-tracking wiki!

* Learn about our [Linked Data Platform using Apache Marmotta for Human Services Entity Tracking](https://github.com/hserv/entity-tracking/wiki/How-to-Use-Linked-Data-Platform-APIs-(LDP)-in-Apache-Marmotta). 
* See some API examples: [https://github.com/hserv/entity-tracking/wiki/How-to-Use-Linked-Data-Platform-APIs-(LDP)-in-Apache-Marmotta](https://github.com/hserv/entity-tracking/wiki/How-to-Use-Linked-Data-Platform-APIs-(LDP)-in-Apache-Marmotta)

See our ontologies visualized: 
# Case Management
This is the start of a draft case management vocabulary: http://www.visualdataweb.de/webvowl/#iri=https://raw.githubusercontent.com/hserv/entity-tracking/master/case-management-ontology/case-management.ttl  So everything can have notes at any stage (that's why it's in the center).  First you create a Case.  Then set Goals, which have can have Plans to reach that goal.  Within a plan are Milestones, and within Milestones can be many NeedIdentifications.  NeedIdentifications are from the external vocabulary 
# Service Transactions
http://www.visualdataweb.de/webvowl/#iri=https://raw.githubusercontent.com/hserv/entity-tracking/master/service_transaction_ontology/service_transaction.ttl and they can point to a ServiceTransaction.  Should we alow ServiceTransactions to be independent of a NeedIdentification? 

# Service Resources [External Site]
http://www.visualdataweb.de/webvowl/#iri=https://raw.githubusercontent.com/airsalliance/lov/master/src/airs_vocabulary.ttl