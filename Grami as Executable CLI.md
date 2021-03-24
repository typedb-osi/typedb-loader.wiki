Download a released [.zip/.tar file](https://github.com/bayer-science-for-a-better-life/grami/releases). After unpacking, you can run it directly out of the /bin directory:

```Shell
./bin/grami migrate \
-g localhost:1729 \
-dc /path/to/dataConfig.json \
-pc /path/to/processorConfig.json \
-ms /path/to/migrationStatus.json \
-s /path/to/schema.gql \
-db yourFavoriteDatabase
```

grami will create two log files (one for the application progress/warnings/errors, one concerned with data validity) in the grami directory for your convenience. 

### grami migrate help:

```Shell

Usage: grami migrate [-hV] [-cm] -db=<databaseName> -dc=<dataConfigFilePath>
                     [-g=<graknURI>] -ms=<migrationStatusFilePath>
                     -pc=<processorConfigFilePath> -s=<schemaFilePath>
                     [-sc=<scope>]
run a migration
      -cm, --cleanMigration  optional - delete old schema and data and restart
                               migration from scratch - default: continue
                               previous migration, if exists
      -db, --database=<databaseName>
                             target database in your grakn instance
      -dc, --dataConfigFile=<dataConfigFilePath>
                             data config file in JSON format
  -g, --grakn=<graknURI>     optional - grakn DB in format: server:port
                               (default: localhost:1729)
  -h, --help                 Show this help message and exit.
      -ms, --migrationStatusFile=<migrationStatusFilePath>
                             file to track migration status in
      -pc, --processorConfigFile=<processorConfigFilePath>
                             processor config file in JSON format
  -s, --schemaFile=<schemaFilePath>
                             your schema file as .gql
      -sc, --scope=<scope>   optional - set migration scope: 0 - apply schema
                               only (Note: this has no effect unless you also
                               set the cleanMigration flag to true.); 1 -
                               migrate entities; 2 - migrate entities &
                               relations; 3 - migrate entites, relations, &
                               relation-with-relations; everything else
                               defaults to 4 - migrate all (entities,
                               relations, relation-with-relations,
                               append-attributes
  -V, --version              Print version information and exit.
```

### grami schema update help:
``
```Shell
Usage: grami schema-update [-hV] -db=<databaseName> [-g=<graknURI>]
                           -s=<schemaFilePath>
update a schema using a .gql file
      -db, --database=<databaseName>
                           target database in your grakn instance
  -g, --grakn=<graknURI>   optional - grakn DB in format: server:port (default:
                             localhost:1729)
  -h, --help               Show this help message and exit.
  -s, --schemaFile=<schemaFilePath>
                           your schema file as .gql
  -V, --version            Print version information and exit
``