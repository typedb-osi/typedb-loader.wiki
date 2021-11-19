## Maven:

Add jitpack and grakn as repositories:

```XML
<repositories>
    <repository>
        <id>typedb</id>
        <url>https://repo.vaticle.com/repository/maven/</url>
    </repository>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

Add TypeDB Loader as dependency:
```XML
<dependency>
    <groupId>io.github.bayer-science-for-a-better-life</groupId>
    <artifactId>TypeDBLoader</artifactId>
    <version>1.0.0</version>
</dependency>
```

## Gradle:

Add jitpack and grakn as repositories:
```
repositories {
    ...
    maven { url 'https://repo.vaticle.com/repository/maven/'}
    maven { url 'https://jitpack.io' }
}
```

Add GraMi as dependency:
```
dependencies {
    ...
    implementation 'com.github.bayer-science-for-a-better-life:typedbloader:1.0.0'
}
```

## Example Migration Class

In your favorite IDE, create a Class that will handle your migration (here: migration.Migration):

```Java
public class LoadingData {

    public void loadData() {
        String uri = "localhost:1729";
        String config = "path/to/your/config.json";
        String database = "databaseName";

        String[] args = {
                "load",
                "-tdb", uri,
                "-c", config,
                "-db", database,
                "-cm"
        };

        LoadOptions options = LoadOptions.parse(args);
        TypeDBLoader loader = new TypeDBLoader(options);
        loader.load();
    }
}
```

The "-cm" flag stands for "clean and migrate", which will delete the database, its schema and data, if exists, reapply the provided schema, 
and load the data according to the configuration.
