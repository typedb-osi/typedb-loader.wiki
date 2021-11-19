For each relation with attribute players in your schema, define a processor object that specifies
- each relation attribute, its value type, and whether it is required
- each relation player of type entity/attribute, its role, identifying attribute in the data file and value type, as well as whether the player is required

We will use the call relation from the phone-calls example to illustrate. Given the schema:

## Schema

 ```GraphQL
is-in-use sub attribute, value string,
    plays in-use:status;

phone-number sub attribute,
      value string,
      plays in-use:account;

in-use sub relation,
    relates status,
    relates account;
 ```

## Processor Config

Add the following processor object:

```
[
    {...},                                      // some other processor
    {
      "processor": "in-use",
      "processorType": "attribute-relation",
      "schemaType": "in-use",
      "conceptGenerators": {
        "players": {
          "account": {
            "playerType": "phone-number",
            "uniquePlayerId": "_attribute_player_",
            "idValueType": "string",
            "roleType": "account",
            "required": true
          },
          "status": {
            "playerType": "is-in-use",
            "uniquePlayerId": "_attribute_player_",
            "idValueType": "string",
            "roleType": "status",
            "required": true
          }
        }
      }
    }
]
```

Just as in the case for entities, GraMi will ensure that all values in your data files adhere to the value type specified or try to cast them. GraMi will also ensure that no data records enter grakn that are incomplete (missing required attributes/players).

We then create a mapping of the data file [in-use.csv](https://github.com/bayer-science-for-a-better-life/grami/tree/master/src/test/resources/phone-calls/in-use.csv) to the processor configuration:

## Data

Here is an excerpt of the data file:

```CSV
pn,in_use
+7 171 898 0853,yes
+370 351 224 5176,no
+81 308 988 7153,yes
+54 398 559 0423,yes
+263 498 495 0617,yes
+81 746 154 2598,no
+63 815 962 6097,yes
...
```

## Data Config

The data config entry would be:

```
"in-use": {
    "dataPath": "src/test/resources/phone-calls/in-use.csv",
    "separator": ",",
    "processor": "in-use",
    "batchSize": 50,
    "threads": 4,
    "players": [
      {
        "columnName": "pn",
        "generator": "account"
      },
      {
        "columnName": "in_use",
        "generator": "status"
      }
    ]
  },
```

For troubleshooting, it might be worth setting the troublesome data configuration entry to a single thread, as the log messages for error from grakn are more verbose and specific that way...

See the [full processor configuration file for phone-calls here](https://github.com/bayer-science-for-a-better-life/grami/tree/master/src/test/resources/phone-calls/processorConfig.json).
See the [full data configuration file for phone-calls here](https://github.com/bayer-science-for-a-better-life/grami/tree/master/src/test/resources/phone-calls/dataConfig.json).