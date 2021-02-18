For each entity in your schema, define a processor object that specifies for each entity attribute
- its concept name
- its value type
- whether it is required

Please note that for each entity, at least one attribute should be required to avoid inserting empty entites into grakn. All attributes declared as keys need also be required or you will get many error messages in your logs.

We will use the "person" entity from the phone-calls example to illustrate:

## Schema

 ```GraphQL
person sub entity,
    plays customer,
    plays caller,
    plays callee,
    has first-name,
    has last-name,
    has phone-number,
    has city,
    has age,
    has nick-name;
 ```

## Processor Config

Add the following processor object in your processor configuration file:

```
[
    {...},                                      // some other processor
    {
        "processor": "person",                  // the ID of your processor
        "processorType": "entity",              // creates an entity
        "schemaType": "person",                 // of type person
        "conceptGenerators": {
            "attributes": {                             // with the following attributes according to schema
                "first-name": {                             // ID of attribute generator
                    "attributeType": "first-name",              // creates "first-name" attributes
                    "valueType": "string",                      // of value type string (other possibilities: long, double, boolean, or datetime)
                    "required": false                           // which is not required for each data record
                },
                < lines omitted >
                "phone-number": {                           // ID of attribute generator
                    "attributeType": "phone-number",            // creates "phone-number" attributes
                    "valueType": "string",                      // of value type string
                    "required": true                            // which is required for each data record
                },
                < lines omitted >
                "nick-name": {                              // ID of attribute generator
                    "attributeType": "nick-name",               // creates "phone-number" attributes
                    "valueType": "string",                      // of value type string
                    "required": false                           // which is required for each data record
                }
            }
        }
    }
]
```

GraMi will ensure that all values in your data files adhere to the value type specified or try to cast them. GraMi will also ensure that no data records enter grakn that are incomplete (missing required attributes).

## Data

Next, you need to add a data configuration entry into your data configuration file. For example, for the [person](https://github.com/bayer-science-for-a-better-life/grami/tree/master/src/test/resources/phone-calls/person.csv) data file, which looks like this:

```CSV
first_name,last_name,phone_number,city,age,nick_name
Melli,Winchcum,+7 171 898 0853,London,55,
Celinda,Bonick,+370 351 224 5176,London,52,
Chryste,Lilywhite,+81 308 988 7153,London,66,
...
```

## Data Config

The corresponding data config entry would be:

```
"person": {
    "dataPath": "path/to/person.csv",                   // the absolute path to your data file
    "separator": ",",                                   // the separation character used in your data file (alternatives: "\t", ";", etc...)
    "processor": "person",                              // processor from processor config file
    "batchSize": 2000,                                  // batchSize to be used for this data file
    "threads": 4,                                       // # of threads to be used for this data file
    "attributes": [                                     // attribute columns present in the data file
        {
            "columnName": "first_name",                         // column name in data file
            "generator": "first-name"                           // attribute generator in processor person to be used for the column
        },
        < lines omitted >
        {
            "columnName": "phone_number",                       // column name in data file
            "generator": "phone-number"                         // attribute generator in processor person to be used for the column
        },
        < lines omitted >
        {
            "columnName": "nick_name",                          // column name in data file
            "generator": "nick-name",                           // attribute generator in processor person to be used for the column
            "listSeparator": ";"                                // separator within column separating a list of values per data record
        }
    ]
}
```

For troubleshooting, it might be worth setting the troublesome data configuration entry to a single thread, as the log messages for error from grakn are more verbose and specific that way...

See the [full processor configuration file for phone-calls here](https://github.com/bayer-science-for-a-better-life/grami/tree/master/src/test/resources/phone-calls/processorConfig.json).
See the [full data configuration file for phone-calls here](https://github.com/bayer-science-for-a-better-life/grami/tree/master/src/test/resources/phone-calls/dataConfig.json).