There are no known issues at this time, please consult our [FAQ](https://github.com/awslabs/aws-athena-query-federation/wiki/FAQ) for answers to commonly asked questions.

1. [Federated Identity Not Always Populated](https://github.com/awslabs/aws-athena-query-federation/issues/26) - Certain call patterns will result in calls to your UDF or Connector which lack a principal arn or contain a principal arn of 'unknown'.
1. Sources that do not support parallel scans and are limited to a single Lambda invocation which can only achieve ~250mbps (~1,000,000 rows/sec) transfer speed. We have two open tasks to improve this by reducing heap churn and unnecessary/repeated field lookups in sources that do not support columnar access. For more details please see #6 and #1 . 
1. There is a known issue with the jdbc connector that limits it to 64mbps scan rate for tables/engine which are not partitioned. Using partitioned tables unlocks significantly greater parallelism but unpartitioned tables appear to be running into some performance limit related to the JDBC driver (or its config). We are aware and investigating.
1. JDBC Connector has issues pushing down filters on certain data types, tacked under [#60](https://github.com/awslabs/aws-athena-query-federation/issues/60) and [#62](https://github.com/awslabs/aws-athena-query-federation/issues/62):
 * real data type in redshift
 * float4 data type in mysql
 * char column in redshift