# Available Connectors

1. [AWS CMDB](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-aws-cmdb) - This connector enables Amazon Athena to communicate with various AWS Services (EC2, RDS, EMR, S3, etc...), making your AWS Resource inventory accessible via SQL.
1. [Amazon Timestream](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-timestream) - This connector enables Amazon Athena to communicate with Timestream, making your tables accessible via Athena.
1. [Amazon Neptune](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-neptune) - This connector enables Amazon Athena to communicate with your Amazon Neptune instance(s), making your graph data accessible via SQL.
1. [DynamoDB](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-dynamodb) - This connector enables Amazon Athena to communicate with DynamoDB, making your tables accessible via SQL.
1. [DocumentDB](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-docdb) - This connector enables Amazon Athena to communicate with your DocumentDB instance(s), making your DocumentDB data accessible via SQL. The also works with any MongoDB compatible endpoint.
1. [ElasticSearch](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-elasticsearch) - This connector enabled Amazon Athena to communicate with your elasticsearch instance(s), making your elasticsearch data accessible via SQL.
1. [HBase](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-hbase) - This connector enables Amazon Athena to communicate with your HBase instance(s), making your HBase data accessible via SQL.
1. [JDBC](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-jdbc) - This connector enables Amazon Athena to access your JDBC compliant database. At launch this connector supports MySQL, Postgres, and Redshift. For the latest list, check the connector's README.md.
1. [Vertica](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-vertica) - This connector enables Amazon Athena to run queries over data housed in Vertica instance(s). 
1. [Redis](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-redis) - This connector enables Amazon Athena to communicate with your Redis instance(s), making your Redis data accessible via SQL.
1. [Cloudwatch Logs](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-cloudwatch) - This connector enables Amazon Athena to communicate with Cloudwatch, making your log data accessible via SQL.
1. [Cloudwatch Metrics](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-cloudwatch-metrics) - This connector enables Amazon Athena to communicate with Cloudwatch Metrics, making your metrics data accessible via SQL.
1. [TPCDS](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-tpcds) - This connector enables Amazon Athena to communicate with a source of randomly generated TPC-DS data for use in benchmarking and functional testing.
1. [Cloudera Hive](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-cloudera-hive/) This connector enables Amazon Athena to communicate with your Cloudera Hive instance(s), making your Cloudera Hive data accessible via SQL.
1. [Cloudera Impala](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-cloudera-impala/) This connector enables Amazon Athena to communicate with your Cloudera Impala instance(s), making your Cloudera Impala data accessible via SQL.
1. [DataLake Gen 2 (Azure)](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-datalakegen2/) This connector enables Amazon Athena to communicate with your DataLake Gen 2 (Azure) instance(s), making your DataLake Gen 2 (Azure) data accessible via SQL.
1. [Google BigQuery](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-google-bigquery/) This connector enables Amazon Athena to communicate with your Google BigQuery instance(s), making your Google BigQuery data accessible via SQL.
1. [Hortonworks Hive](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-hortonworks-hive/) This connector enables Amazon Athena to communicate with your Hortonworks Hive instance(s), making your Hortonworks Hive data accessible via SQL.
1. [Oracle](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-oracle/) This connector enables Amazon Athena to communicate with your Oracle instance(s), making your Oracle data accessible via SQL.
1. [SAP HANA](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-saphana/) This connector enables Amazon Athena to communicate with your SAP HANA instance(s), making your SAP HANA data accessible via SQL.
1. [Snowflake](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-snowflake/) This connector enables Amazon Athena to communicate with your Snowflake instance(s), making your Snowflake data accessible via SQL.
1. [SqlServer](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-sqlserver/) This connector enables Amazon Athena to communicate with your SqlServer instance(s), making your SqlServer data accessible via SQL.
1. [Synapse](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-synapse/) This connector enables Amazon Athena to communicate with your Synapse instance(s), making your Synapse data accessible via SQL.
1. [Teradata](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-teradata/) This connector enables Amazon Athena to communicate with your Teradata instance(s), making your Teradata data accessible via SQL.



Something missing? Have an idea for a source we should add? [Raise an issue](https://github.com/awslabs/aws-athena-query-federation/issues) and let us know.

### Deploying 'Official' Athena Connectors

The Amazon Athena team maintains and updates a set of connectors that can 1-Click deployed via [Serverless Application Repository](https://console.aws.amazon.com/serverlessrepo/home#/available-applications). Search for applications published with an Author of **Amazon Athena Federation**. This author name is reserved exclusively for Amazon Athena. When you see it, you can rest assured that the application was written, tested, and validated by the Amazon Athena team before being made available.

Below are links to Athena's Official Connectors in Severless Application Repository.

* [AthenaNeptuneConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaNeptuneConnector)
* [AthenaElasticsearchConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaElasticsearchConnector)
* [AthenaTimestreamConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaTimestreamConnector)
* [AthenaDocumentDBConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaDocumentDBConnector)
* [AthenaDynamoDBConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaDynamoDBConnector)
* [AthenaAwsCmdbConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaAwsCmdbConnector)
* [AthenaCloudwatchConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaCloudwatchConnector)
* [AthenaJdbcConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaJdbcConnector)
* [AthenaRedisConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaRedisConnector)
* [AthenaHBaseConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaHBaseConnector)
* [AthenaTPCDSConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaTPCDSConnector)
* [AthenaCloudwatchMetricsConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaCloudwatchMetricsConnector)
* [AthenaOracleConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaOracleConnector)
* [AthenaGoogleBigQueryConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaGoogleBigQueryConnector)
* [AthenaSqlServerConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaSqlServerConnector)
* [AthenaSynapseConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaSynapseConnector)
* [AthenaDataLakeGen2Connector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaDataLakeGen2Connector)
* [AthenaSnowflakeConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaSnowflakeConnector)
* [AthenaSaphanaConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaSaphanaConnector)
* [AthenaClouderaHiveConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaClouderaHiveConnector)
* [AthenaClouderaImpalaConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaClouderaImpalaConnector)
* [AthenaHortonworksHiveConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaHortonworksHiveConnector)
* [AthenaTeradataConnector](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaTeradataConnector)
* [AthenaUserDefinedFunctions](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:292517598671:applications/AthenaUserDefinedFunctions)


You can of course choose to build and deploy your own copy of these connectors from source by getting a copy of the code in this repository and then using our [Connector Publish Tool](Connector_Publish_Tool) to create your own Serverless Application Repository package.

Many connectors in this repository require access to the following AWS services in order to function correctly, please read the documentation for the connector you are deploying and then ensure you've configured your VPC accordingly.

1. Network connectivity to S3.
1. Network connectivity to Athena (for checking query status / preventing overscan).
1. Network connectivity to AWS Secrets Manager (if you are using it to store secrets for your connector).
1. Network connectivity to AWS Glue DataCatalog (if your connector uses Glue for supplemental or primary metadata).