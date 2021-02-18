# Using GraMi in your Java Application:

## Add GraMi as dependency

### Maven:

Add jitpack and grakn as repositories:

```XML
<repositories>
    <repository>
        <id>grakn.ai</id>
        <url>https://repo.grakn.ai/repository/maven/</url>
    </repository>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

Add GraMi as dependency:
```XML
<dependency>
    <groupId>io.github.bayer-science-for-a-better-life</groupId>
    <artifactId>grami</artifactId>
    <version>0.0.1</version>
</dependency>
```

### Gradle:

Add jitpack and grakn as repositories:
```
repositories {
    ...
    maven { url 'https://repo.grakn.ai/repository/maven/'}
    maven { url 'https://jitpack.io' }
}
```

Add GraMi as dependency:
```
dependencies {
    ...
    implementation 'com.github.bayer-science-for-a-better-life:grami:0.0.1'
}
```

## Example Migration Class

In your favorite IDE, create a Class that will handle your migration (here: migration.Migration):

```Java
package migration;

import configuration.MigrationConfig;
import migrator.GraknMigrator;
import java.io.*;

public class Migration {

    private static final String schema = "/path/to/your/schema.gql";
    private static final String processorConfig = "/path/to/your/processorConfig.json";
    private static final String dataConfig = "/path/to/your/dataConfig.json";
    private static final String migrationStatus = "/path/to/your/migrationStatus.json";

    private static final String graknURI = "127.0.0.1:48555";               // defines which grakn server to migrate into
    private static final String keyspaceName = "yourFavoriteKeyspace";      // defines which keyspace to migrate into

    private static final MigrationConfig migrationConfig = new MigrationConfig(graknURI, keyspaceName, schema, dataConfig, processorConfig);

    public static void main(String[] args) throws IOException {
        GraknMigrator mig = new GraknMigrator(migrationConfig, migrationStatus, true);
        mig.migrate(true, true, true, true);
    }
}
```

The boolean flag cleanAndMigrate set to *true* as shown in:
```Java
GraknMigrator mig = new GraknMigrator(migrationConfig, migrationStatus, true);
```
will, if exists, delete the schema and all data in the given keyspace.
If set to *false*, GraMi will continue migration according to the migrationStatus file - meaning it will continue where it left off previously and leave the schema as it is.


As for
```Java
mig.migrate(true, true, true, true);
```
- setting all to false will only reapply the schema if cleanAndMigration is set to true - otherwise it will do nothing
- setting the first flag to true will migrate entities
- setting the second flag to true will migrate the relations in addition
- setting the third flag to true will migrate the relation-with-relations in addition
- setting the fourth flag to true will migrate the append-attributes in addition

These flags exist because it is sometimes convenient for debugging during early development of the database model to migrate the three different classes one after the other.