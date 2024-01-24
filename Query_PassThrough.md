## Query Passthrough (WIP -- NOT READY)

Athena Federation SDK now supports the ability to implement Query Passthrough (QPT) by implementing/changing few SDK APIs.
This is accomplished through Polymorphic Table Function.

### What are Polymorphic Table Functions (PTFs)?
PTFs are just table functions where the returned table’s schema is **unknown** at the invocation-time. One example of PTFs is query pass-through


### What are Query Passthrough (QPT)?
QPT is a type of polymorphic table function that allows the function author to pass data-source-based queries from users directly to the underlying data-source.

JDBC Example : 

```sql
SELECT * FROM TABLE(system.query(query => 'SOME SQL STRING'))
```

DocDB/MongoDB Example:
```sql
SELECT
  *
FROM
  TABLE(
    mongo-connector.system.query(
      query => "database => 'tpch',
                collection => 'region',
                filter => '{ regionkey: 0 }'"
    )
  );
```


-----
### How to extend QPT to your connector?
##### Step 1: Let the Engine know that the connector can support QPT (`XXXXXMetadataHandler`)

This can be done by `@override`-ing `doGetDataSourceCapabilities` method in you connector `XXXXXMetadataHandler` to include your QPT signature; For example; 
`MySQL` connector do that by utilziing the helper class as follows:

```java
    @Override
    public GetDataSourceCapabilitiesResponse doGetDataSourceCapabilities(BlockAllocator allocator, GetDataSourceCapabilitiesRequest request)
    {
        ImmutableMap.Builder<String, List<OptimizationSubType>> capabilities = ImmutableMap.builder();

        QueryPassthroughSignature qptSignature = JdbcQueryPassthrough.getInstance();
        capabilities.put(QueryPassthrough.QUERY_PASSTHROUGH_SCHEMA_NAME.withSchemaName(qptSignature.getName()));
        capabilities.put(QueryPassthrough.QUERY_PASSTHROUGH_NAME.withName(qptSignature.getDomain()));
        capabilities.put(QueryPassthrough.QUERY_PASSTHROUGH_ARGUMENTS.withArguments(qptSignature.arguments()));

        return new GetDataSourceCapabilitiesResponse(request.getCatalogName(), capabilities.build());
    }
```

This will let the engine now that your connector supports QPT with the following signature:

```sql
SELECT * FROM TABLE(system.query(query => "SELECT * FROM EXAMPLE"));
```

Where:
1. `system` is the namespace where the QPT function lives, we recommed using `system`.
2. `query` is the name of your table function; we recommend to use `query`.
3. `query` is the argument of the table function; in this example there is only one argument; however, you can imagine that this could be different and includes more than one argument, depending on the underlying data-source.

##### Step 2: Inform the engine of the expected schema  (`XXXXXMetadataHandler`)

Query passthrough by nature does not allow the engine now what would be the returned schema of the query. Therefore, the engine requires the connector author to
override `doGetQueryPassthroughSchema` in the connector `XXXXXMetadataHandler`. The main goal of this is to return the expected schema that would be resulted
from executing the QPT later in the connector `XXXXXRecordHandler`. For example; see the `JdbcMetadataHandler`. If your connector is JDBC based; then you are good to go.

**Note**: Connector authors might want to amend their `doGetSplits` method in the connector's `XXXXXMetadataHandler` to return one split. This is due to the fact that QPT query will always be one split.
For example on how to achieve this, look at how `MySqlMetadataHandler` handle this situation:

```java
    @Override
    public GetSplitsResponse doGetSplits(
            final BlockAllocator blockAllocator, final GetSplitsRequest getSplitsRequest) {
    LOGGER.info("{}: Catalog {}, table {}", getSplitsRequest.getQueryId(), getSplitsRequest.getTableName().getSchemaName(), getSplitsRequest.getTableName().getTableName());
    if (getSplitsRequest.getConstraints().isQueryPassThrough()) {
        LOGGER.info("QPT Split Requested");
        return setupQueryPassthroughSplit(getSplitsRequest);
    }
    // The rest of the code
    // ...
    // ...
    }
```


##### Step 3: QPT Execution and Record Handler  (`XXXXXRecordHandler`)
The final step is to execute on QPT parameters that are passed by the engine on behalf of your query analyst. This is a data-source-dependent; and [will be different from one connector to another.

How? There is no new API to override; this will occur in the connector's `XXXXXRecordHandler`; specifically in `readWithConstraint` method. If this is a JDBC-based connector that already extends 
`athena-jdbc` ; all you need to do is override `buildSplitSql`; for example in `MySqlRecordHandler`:

```java
    @Override
    public PreparedStatement buildSplitSql(Connection jdbcConnection, String catalogName, TableName tableName, Schema schema, Constraints constraints, Split split)
            throws SQLException
    {
        PreparedStatement preparedStatement;

        if (constraints.isQueryPassThrough()) {
            preparedStatement = buildQueryPassthroughSql(jdbcConnection, constraints);
        }
        else {
            preparedStatement = jdbcSplitQueryBuilder.buildSql(jdbcConnection, null, tableName.getSchemaName(), tableName.getTableName(), schema, constraints, split);
        }
        // Disable fetching all rows.
        preparedStatement.setFetchSize(Integer.MIN_VALUE);

        return preparedStatement;
    }
```

Where we are checking if the constraints are QPT based; if so; generate the prepared statement from a shared method in the base `JdbcRecordHandler` class.

If your class is not JDBC-based; the `readWithConstraint` method will need to extract the QPT arguments from the `Constraints constraints` objects and act upon them. 

**Note**: Connector author will need a way to differentiate between normal query and QPT query in the connector's `XXXXXRecordHandler` - This can be done by executing `constraints.isQueryPassThrough()` on the `Constraints` object.