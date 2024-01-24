# Amazon Athena Query Federation

The Amazon Athena Query Federation SDK allows you to customize Amazon Athena with your own code. This enables you to integrate with new data sources, proprietary data formats, or build in new user defined functions. Initially these customizations will be limited to the parts of a query that occur during a TableScan operation but will eventually be expanded to include other parts of the query execution plan using the same easy to understand interface. 

We've written integrations with more than 20 databases, storage formats, and live APIs in order to refine this interface and balance flexibility with ease of use. We hope that making this SDK and initial set of connectors Open Source will allow us to continue to improve the experience and performance of Athena Query Federation.

### Useful Pages

1. [AWS Docs: Athena Query Federation](https://docs.aws.amazon.com/athena/latest/ug/connect-to-a-data-source.html)
1. [AWS Docs: Athena UDFs](https://docs.aws.amazon.com/athena/latest/ug/querying-udf.html)
1. [Quick Start Guide](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-example)
1. [Available Connectors](https://github.com/awslabs/aws-athena-query-federation/wiki/Available-Connectors)
1. [Federation Features](Features)
1. [How To Build A Connector or UDF](How_To_Build_A_Connector_or_UDF)
1. [Deploy a Connector without Serverless Application Repository](https://github.com/awslabs/aws-athena-query-federation/wiki/Deploy-a-Connector-without-Serverless-Application-Repository)
1. [Gathering diagnostic info for support](Gather_Diagnostic_Info)
1. [Frequently Asked Questions](FAQ)
1. [Common Problems](Common_Problems)
1. [Installation Pre-requisites](Installation_Prerequisites)
1. [Known Limitations & Open Issues](Limitations_And_Issues)
1. [Predicate Pushdown How-To](Predicate-Pushdown-How-To)
1. [Java Doc](https://awslabs.github.io/aws-athena-query-federation/)
1. [Query Passthrough](Query_PassThrough)
### Helpful Videos

1. [Intro Video](https://youtu.be/tZia_5qxPkY)
1. Workshop Video - TBD
1. DocumentDB Video - TBD
1. Athena Talk Video - TBD
1. Analytics Talk Video - TBD

#### We Are Hiring!

One of our goals in making this project Open Source was to empower our customers to customize/extend/contribute. If you'd like the opportunity to contribute even more, we have openings for Software Engineers, Managers, and Solutions Architects in Seattle and NYC. [Here are just a few of available opportunities](https://www.amazon.jobs/en/search?offset=0&result_limit=10&sort=relevant&category=software-development&cities[]=Seattle%2C%20Washington%2C%20USA&cities[]=New%20York%2C%20New%20York%2C%20USA&business_category[]=amazon-web-services&distanceType=Mi&radius=24km&latitude=&longitude=&loc_group_id=&loc_query=&base_query=athena&city=&country=&region=&county=&query_options=&) to work with our team and shape this and other projects.