When using it in your own application:
```Java
package migration;

import configuration.MigrationConfig;
import migrator.GraknMigrator;
import java.io.*;

public class Migration {

    private static final String schema = "/path/to/your/updated-schema.gql";
    private static final String graknURI = "127.0.0.1:1729";               // defines which grakn server to migrate into
    private static final String databaseName = "yourFavoriteDatabase";      // defines which keyspace to migrate into

    private static final SchemaUpdateConfig suConfig = new SchemaUpdateConfig(graknURI, databaseName, schema);

    public static void main(String[] args) throws IOException {        
        SchemaUpdater su = new SchemaUpdater(suConfig);
        su.updateSchema();
    }
}
```

or using the CLI:

```Shell
./bin/grami schema-update \
-s /path/to/schema.gql \
-k yourFavoriteKeyspace
```