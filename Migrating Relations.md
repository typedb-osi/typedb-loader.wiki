For each relation in your schema, define a processor object that specifies
- each relation attribute, its value type, and whether it is required
- each relation player of type entity, its role, identifying attribute in the data file and value type, as well as whether the player is required

We will use the call relation from the phone-calls example to illustrate. Given the schema:

## Schema

 ```GraphQL
call sub relation,
    relates caller,
    relates callee,
    owns started-at,
    owns duration,
    owns call-rating,
    ...;
 ```

## Processor Config

Add the following processor object:

```
[
    {...},                                      // some other processor
    {
        "processor": "call",                                // the ID of your processor
        "processorType": "relation",                        // creates a relation
        "schemaType": "call",                               // of type call
        "conceptGenerators": {
            "players": {                                        // with the following players according to schema
                "caller": {                                         // ID of player generator
                    "playerType": "person",                             // matches entity of type person
                    "uniquePlayerId": "phone-number",                   // using attribute phone-number as unique identifier for type person
                    "idValueType": "string",                            // of value type string
                    "roleType": "caller",                               // inserts person as player the role caller
                    "required": true                                    // which is a required role for each data record                
                },
                "callee": {                                         // ID of player generator
                    "playerType": "person",                             // matches entity of type person
                    "uniquePlayerId": "phone-number",                   // using attribute phone-number as unique identifier for type person
                    "idValueType": "string",                            // of value type string
                    "roleType": "calle",                                // inserts person as player the role callee
                    "required": true                                    // which is a required role for each data record                
                }
            },
            "attributes": {                                     // with the following attributes according to schema
                "started-at": {                                     // ID of attribute generator
                    "attributeType": "started-at",                      // creates "started-at" attributes
                    "valueType": "datetime",                            // of value type datetime
                    "required": true                                    // which is required for each data record
                },
                "duration": {                                       // ID of attribute generator
                    "attributeType": "duration",                        // creates "duration" attributes
                    "valueType": "long",                                // of value type long
                    "required": true                                    // which is required for each data record
                }
            }
        }
    }
]
```

Just as in the case for entities, GraMi will ensure that all values in your data files adhere to the value type specified or try to cast them. GraMi will also ensure that no data records enter grakn that are incomplete (missing required attributes/players).

We then create a mapping of the data file [call.csv](https://github.com/bayer-science-for-a-better-life/grami/tree/master/src/test/resources/phone-calls/call.csv) to the processor configuration:

## Data

Here is an excerpt of the data file:

```CSV
caller_id,callee_id,started_at,duration
+54 398 559 0423,+48 195 624 2025,2018-09-16T22:24:19,122
+263 498 495 0617,+48 195 624 2025,2018-09-18T01:34:48,514
+81 308 988 7153,+33 614 339 0298,2018-09-21T20:21:17,120
+263 498 495 0617,+33 614 339 0298,2018-09-17T22:10:34,144
+54 398 559 0423,+7 552 196 4096,2018-09-25T20:24:59,556
+81 308 988 7153,+351 515 605 7915,2018-09-23T22:23:25,336
...
```

## Data Config

The data config entry would be:

```
"calls": {
    "dataPath": "path/to/call.csv",             // the absolute path to your data file
    "separator": ",",                                   // the separation character used in your data file (alternatives: "\t", ";", etc...)
    "processor": "call",                                // processor from processor config file
    "batchSize": 100,                                   // batchSize to be used for this data file
    "threads": 4,                                       // # of threads to be used for this data file
    "players": [                                        // player columns present in the data file
        {
            "columnName": "caller_id",                      // column name in data file
            "generator": "caller"                           // player generator in processor call to be used for the column
        },
        {
            "columnName": "callee_id",                      // column name in data file
            "generator": "callee"                           // player generator in processor call to be used for the column
        }
    ],
    "attributes": [                                     // attribute columns present in the data file
        {
            "columnName": "started_at",                     // column name in data file
            "generator": "started-at"                       // attribute generator in processor call to be used for the column
        },
        {
            "columnName": "duration",                       // column name in data file
            "generator" : "duration"                        // attribute generator in processor call to be used for the column
        }
    ]
}
```

Let's not forget about a great design pattern in Grakn (adding multiple players of the same type to a single relation). To achieve this, you can also add a listSeparator for players that are in a list in a column:

Your data might look like:

```
company_name,person_id
Unity,+62 999 888 7777###+62 999 888 7778
```

```
"contract": {
    "dataPath": "src/test/resources/phone-calls/contract.csv",
    "separator": ",",
    "processor": "contract",
    "players": [
      {
        "columnName": "company_name",
        "generator": "provider"
      },
      {
        "columnName": "person_id",
        "generator": "customer",
        "listSeparator": "###"       // like this!
      }
    ],
    "batchSize": 100,
    "threads": 4
  }
```

For troubleshooting, it might be worth setting the troublesome data configuration entry to a single thread, as the log messages for error from grakn are more verbose and specific that way...

See the [full processor configuration file for phone-calls here](https://github.com/bayer-science-for-a-better-life/grami/tree/master/src/test/resources/phone-calls/processorConfig.json).
See the [full data configuration file for phone-calls here](https://github.com/bayer-science-for-a-better-life/grami/tree/master/src/test/resources/phone-calls/dataConfig.json).