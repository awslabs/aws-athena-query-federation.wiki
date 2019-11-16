As part of forming a query execution plan that includes a federated data source, Athena needs a way to obtain key metadata from your source. More precisely, Athena needs a way to obtain:

1. list of schemas (aka databases).
1. list of tables in a given schema.
1. Table definitions (e.g. column names, column types).
1. Partitions that should be queried for a given Schema, Table, and Predicate.
1. How to split-up/parallelize reads of a partitions.

The Athena Query Federation SDK provides an [MetadataHandler](https://github.com/awslabs/aws-athena-query-federation/blob/master/athena-federation-sdk/src/main/java/com/amazonaws/athena/connector/lambda/handlers/MetadataHandler.java) as an abstract class that you can extend in order to implement the above functionality via the below functions:

1. doListSchemas(...) - lists available schemas.
1. doListTables(...) - lists available tables in a schema.
1. doGetTable(...) - get the definition of a Table.
1. doGetTableLayout(...)  - provides partition information and optionally performs partition pruning.
1. doGetSplits(...) - tells Athena how it can split up and parallelize reads of a Partition.

Also provided is a partial implementation of these methods which uses the AWS Glue DataCatalog for metadata. The [GlueMetadataHandler](https://github.com/awslabs/aws-athena-query-federation/blob/master/athena-federation-sdk/src/main/java/com/amazonaws/athena/connector/lambda/handlers/GlueMetadataHandler.java) can jump start your MetadataHandler if your source lacks its own metadata source. The [athena-redis](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-redis) is an example of a connector that uses AWS Glue DataCatalog since Redis lacks a traditional metastore for helping Athena understand how to interpret your Redis keys/prefixes/zsets as Tables and Columns. 

### Advanced Usage

In most cases you will deploy a [MetadataHandler](MetadataHandler) and [RecordHandler](RecordHandler) together in the same Lambda function by using a [CompositeHandler](https://github.com/awslabs/aws-athena-query-federation/blob/master/athena-federation-sdk/src/main/java/com/amazonaws/athena/connector/lambda/handlers/CompositeHandler.java). There are however some unique cases where you may want to deploy them independently. This is supported by Athena and most often done for one of the below reasons:

1. You have a centralized source of meta-data for all your data sources (e.g. a Single Source of Truth) which is in its own VPC.
1. Your data sources themselves are in separate VPC which do not contain the meta-data source.
1. Your meta data operations and data reads require different scale or languages in their lambda function.
