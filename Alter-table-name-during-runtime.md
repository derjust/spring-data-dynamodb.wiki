By default, table names are statically defined via the entity class annotation:

```java
package com.acme.repository;

@DynamoDBTable(tableName = "someEntityTableName")
public class SomeEntity {
    ...
}
```

The table names can be altered via an altered `DynamoDBMapperConfig` bean: 

```java
@Configuration
@EnableDynamoDBRepositories(
    dynamoDBMapperConfigRef = "dynamoDBMapperConfig",  // This literal has to match the bean name - otherwise the default DynamoDBMapperConfig will be used
    basePackages = "com.acme.repository") // The package with the @DynamoDBTable entity classes
public class DynamoDBConfig {
    @Bean
    public DynamoDBMapperConfig dynamoDBMapperConfig(TableNameOverride tableNameOverrider) {
        // Create basic DynamoDBMapperConfig builder
        DynamoDBMapperConfig.Builder builder = new DynamoDBMapperConfig.Builder();
        // Inject the table name overrider bean
        builder.setTableNameOverride(tableNameOverrider);
        return DynamoDBMapperConfig.DEFAULT.merge(builder.build());
    }
    
    @Bean
    public TableNameOverride tableNameOverrider() {
        ...
    }
}
```

[`TableNameOverride`](http://docs.aws.amazon.com/AWSJavaSDK/latest/javadoc/com/amazonaws/services/dynamodbv2/datamodeling/DynamoDBMapperConfig.TableNameOverride.html) is a AWS SDK DynamoDB class and not exclusive to spring-data-dynamodb. There are `static` builder methods that expose some default behavior that is sufficient for most scenarios:

Prefix each table with a literal:
```java
    @Bean
    public TableNameOverride tableNameOverrider() {
        String prefix = ... // Use @Value to inject values via Spring or use any logic to define the table prefix
        return TableNameOverride.withTableNamePrefix(prefix);
    }
```

or resolve each table name to the same one:
```java
    @Bean
    public TableNameOverride tableNameOverrider() {
        String singleTableName = ... // Use @Value to inject values via Spring or use any logic to define the table prefix
        return TableNameOverride.withTableNameReplacement(singleTableName);
    }
```