This tool connects to a source org and a target org. It selects the records from source org based on JSON object mapping (discussed in following sections) and inserts/upserts into the target org.

### Data Structure:
At the heart of the solution is one SforceObjectPair class. An instance of this class holds the references to each source and target record. Below diagram explains how pairing is established between source and target records for parent-child object relationships. In the below diagram, Approval_Process__c is parent object and Approval_Step__c is child object.

![Pairing Logic](https://github.com/forcedotcom/Data-Migration-Tool/blob/master/pairing-logic.jpeg)

With that structure in place, it becomes easy to replicate if for any number of related objects. Child object Approval_Step__c can in turn be parent of another child object and above structure will hold good for that relationship too.

In addition, tool provides multiple services.

* SfdcApiService: This is a SOQL service which handles querying/insert/update/deletion of data.
MetadataCompareService: Lets you compare the metadata for an object between source and target orgs.

* MappingGeneratorService: This service generates the JSON object relationship mapping. You may want to edit the mappings, specially the lookup keys. All fields are mapped unless they are excluded, also, make sure to review and edit JSON object relationship structure.
  Edit for lookups references.
  Edit for parents references.
  Any other references, like owner etc.

* ValidatorService: Using this service, once the data has been migrated, you can compare the records in source and target orgs.

![Design](https://github.com/forcedotcom/Data-Migration-Tool/blob/master/design.jpeg)

### Objects Mapping using JSON:
Given a list of object names, the tool generates the JSON object relationship mapping. However, you may want to edit the JSON mapping, specially for lookup keys.

Let’s consider the below object relationship between three objects. FulfillmentProvider__c and FulfillmentParameterDefinition__c are parent-child objects, FulfillmentProvider__c has a lookup to CloudServiceProvider object.

![Object Relationships](https://github.com/forcedotcom/Data-Migration-Tool/blob/master/objects-relationships.png)

The JSON object mapping for above related objects will look like this:

![JSON Mapping Mapping](https://github.com/forcedotcom/Data-Migration-Tool/blob/master/json-mapping.png)

Once you have your JSON mapping ready, you are good to experiment.

[Simple JSON Mapping](#Simple-JSON-Mapping)

[Lookup JSON Mapping](#Lookup-JSON-Mapping)

[Masterdetail JSON Mapping](#Masterdetail-JSON-Mapping)

[Hierarchical JSON Mapping](#Hierarchical-JSON-Mapping)

[Migrate Multiple Objects](#Migrate-Multiple-Objects)

[Delete data from Target Org](#Delete-From-Target-Org)

