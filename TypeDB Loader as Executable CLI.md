Download a released [.zip/.tar file](https://github.com/bayer-science-for-a-better-life/grami/releases). After unpacking, you can run it directly out of the /bin directory:

```Shell
./bin/typedbloader load \
        -tdb localhost:1729, \
        -c /path/to/your/config.json \
        -db databaseName \
        -cm
```

### TypeDB Loader help:

```Shell
./bin/typedbloader load -h
Usage: typedbloader load [-hV] [-cm] [-ls] -c=<dataConfigFilePath>
                          -db=<databaseName> [-tdb=<typedbURI>]
load data
  -c, --config=<dataConfigFilePath>
                          config file in JSON format
      -cm, --cleanMigration
                          optional - delete old schema and data and restart
                            migration from scratch - default: continue previous
                            migration, if exists
      -db, --database=<databaseName>
                          target database in your grakn instance
  -h, --help              Show this help message and exit.
      -ls, --loadSchema   optional - reload schema when continuing a migration
                            (ignored when clean migration)
      -tdb, --typedb=<typedbURI>
                          optional - TypeDB server in format: server:port
                            (default: localhost:1729)
  -V, --version           Print version information and exit.
```

