
**Q: Where data sources are supported?**

Please refer to: [Available Connectors](https://github.com/awslabs/aws-athena-query-federation/wiki/Available-Connectors) or look at the module list in the root of our [github repository](https://github.com/awslabs/aws-athena-query-federation).

***

**Q: What limitations come with using Lambda for _BigData_?**

A: The most relevant restrictions are the 15 minute max runtime and 3GB max memory available to any given Lambda Invocation. If the source system that your are federating to supports partitioning or parallel scans, Athena will use multiple Lambda invocations to extend both the max runtime and total working memory available to the connector. Since Athena's execution engine is only delegating Table Scan operations to your connector, your query can actually run much longer than 15 minutes and use considerably more memory than 3GB. These restrictions only apply to the fragments of the SQL Table Scan operations that Athena delegates to Lambda. 

***

**Q: What is a 'Connector'?**

A: A 'Connector' is a piece of code that can translate between your target data source and Athena. Today this code is expected to run in an AWS Lambda function but in the future we hope to offer more options. You can think of a connector as an extension of Athena's query engine. Athena will delegate portions of the federated query plan to your connector.

For more a more detailed explanation of the functionality that comprises a connector see: [MetadataHandler](MetadataHandler), [RecordHandler](RecordHandler), [UserDefinedFunctionHandler](UserDefinedFunctionHandler) 

***
