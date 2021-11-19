For each attribute in your schema that you want to migrate separately/that is independent of an entity/relation, do the following.

We will use the "is-in-use" attribute from the extended phone-calls example to illustrate:

## Schema

 ```GraphQL
is-in-use sub attribute, value string,
    plays in-use:status;
 ```

## Processor Config

Add the following processor object in your processor configuration file:

```
[
    {...},                                      // some other processor
    {
      "processor": "is-in-use",
      "processorType": "attribute",
      "schemaType": "is-in-use",
      "conceptGenerators": {
        "attributes": {
          "is-in-use": {
            "attributeType": "is-in-use",
            "valueType": "string"
          }
        }
      }
    }
]
```

GraMi will ensure that all values in your data files adhere to the value type specified or try to cast them.

## Data

Next, you need to add a data configuration entry into your data configuration file. For example, for the [is-in-use](https://github.com/bayer-science-for-a-better-life/grami/tree/master/src/test/resources/phone-calls/is-in-use.csv) data file, which looks like this:

```CSV
values
yes
no
```

## Data Config

The corresponding data config entry would be:

```
"is-in-use": {
    "dataPath": "src/test/resources/phone-calls/is-in-use.csv",
    "separator": ",",
    "processor": "is-in-use",
    "batchSize": 50,
    "threads": 4,
    "attributes": [
      {
        "columnName": "values",
        "generator": "is-in-use"
      }
    ]
}
```

For troubleshooting, it might be worth setting the troublesome data configuration entry to a single thread, as the log messages for error from grakn are more verbose and specific that way...

See the [full processor configuration file for phone-calls here](https://github.com/bayer-science-for-a-better-life/grami/tree/master/src/test/resources/phone-calls/processorConfig.json).
See the [full data configuration file for phone-calls here](https://github.com/bayer-science-for-a-better-life/grami/tree/master/src/test/resources/phone-calls/dataConfig.json).