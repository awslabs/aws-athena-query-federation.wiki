
The Athena Query Federation SDK currently support the following data types. The below table shows how these types map to Java and Athena type systems.


|ApacheArrow Type|Java Type|Athena Type|
|-------------|-----------------|----------|
|BIT|int, boolean|BOOLEAN|
|DATEMILLI|Date, long, int|TIMESTAMP|
|DATEDAY|Date, long, int|DATE|
|FLOAT8|double|DOUBLE|
|FLOAT4|float|REAL|
|INT|int, long|INTEGER|
|TINYINT|int, byte|TINYINT|
|SMALLINT|int, short|SMALLINT|
|BIGINT|long|BIGINT|
|VARBINARY|byte[]|VARBINARY|
|DECIMAL|double, BigDecimal|DECIMAL|
|VARCHAR|String, Text|VARCHAR|
|STRUCT|Object (w/ FieldResolver)|ROW|
|LIST|iterable<Object> (w/Optional FieldResolver)|LIST|

### Future Planned Types

1. [Timestamp With TimeZone](https://github.com/awslabs/aws-athena-query-federation/issues/21)