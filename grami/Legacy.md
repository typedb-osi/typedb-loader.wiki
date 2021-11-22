# Migrating Attributes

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


# Migrating Entities

For each entity in your schema, define a processor object that specifies for each entity attribute
- its concept name
- its value type
- whether it is required

Please note that for each entity, at least one attribute should be required to avoid inserting empty entites into grakn. All attributes declared as keys need also be required or you will get many error messages in your logs.

We will use the "person" entity from the phone-calls example to illustrate:

## Schema

 ```GraphQL
person sub entity,
    ...,
    owns first-name,
    owns last-name,
    owns phone-number,
    owns city,
    owns age,
    owns nick-name;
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
    "batchSize": 50,                                  // batchSize to be used for this data file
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

# Migrating Relations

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
    "batchSize": 50,                                   // batchSize to be used for this data file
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

# Migrating Attribute Player Relations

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

# Migrating Nested Relations

Grakn comes with the powerful feature of using relations as players in other relations. Just remember that a nested relation must be added AFTER the relations that will act as players in the relation have been migrated. GraMi will migrate all nested relations after having migrated entities and relations - but keep this in mind as you are building your graph - relations are only inserted as expected when all its players are already present.

There are two ways to add relations into other relations:

1. Either by an identifying attribute (similar to adding an entity as described above)
2. By providing players that are used to match the relation that will be added to the relation

Be aware of unintended side-effects! Should your attribute be non-unique or your two players be part of more than one relation, you will add a nested relation for each matching player relation!

## Schema

For example, given the following additions to our example schema:

```GraphQL
person sub entity,
    ...,
    plays communication-channel:peer;

call sub relation,
    ...,
    plays communication-channel:past-call;

# This is the new relation-with-relation:
communication-channel sub relation,
    relates peer,
    relates past-call; # this is a call relation playing past-call
```

## Processor Config

We define the following processor object that will allow for adding a call as a past-call either by an identifying attribute or matching via its players (caller and callee):

```
[
    {...},                                      // some other processor
    {
      "processor": "communication-channel",
      "processorType": "Relation-with-Relation",
      "schemaType": "communication-channel",
      "conceptGenerators": {
        "players": {
          "peer": {
            "playerType": "person",
            "uniquePlayerId": "phone-number",
            "idValueType": "string",
            "roleType": "peer",
            "required": true
          }
        },
        "relationPlayers": {                        // this is new!
          "past-call": {                            // past-call will be the relation in the communication-channel relation
            "playerType": "call",                   // it is of relation type "call"
            "roleType": "past-call",                // and plays the role of past-call in communication-channel
            "required": true,                       // it is required
            "matchByAttribute": {                       // we can identify a past-call via its attribute
              "started-at": {                           // this is the name of the attribute processor
                "attributeType": "started-at",              // we identify by "started-at" attribute of a call
                "valueType": "datetime"                     // which is of type datetime
              }
            },
            "matchByPlayer": {                          // we can also identify a past-call via its players
              "caller": {                                   // the name of the player processor
                "playerType": "person",                         // the player is of type person
                "uniquePlayerId": "phone-number",               // is identified by a phone number
                "idValueType": "string",                        // which is of type string
                "roleType": "caller",                           // the person is a caller in the call
                "required": true                                // and its required
              },
              "callee": {                                   // the name of the player processor
                "playerType": "person",                         // the player is of type person
                "uniquePlayerId": "phone-number",               // is identified by a phone number
                "idValueType": "string",                        // which is of type string
                "roleType": "callee",                           // the person is a callee in the call
                "required": true                                // and its required
              }
            }
          }
        }
      }
    }
]
```


1. This is how you can add a relation based on an identifying attribute:

## Data - Attribute Matching

Given the data file [communication-channel.csv](https://github.com/bayer-science-for-a-better-life/grami/tree/master/src/test/resources/phone-calls/communication-channel.csv):

```CSV
peer_1,peer_2,call_started_at
+54 398 559 0423,+48 195 624 2025,2018-09-16T22:24:19
+263 498 495 0617,+33 614 339 0298,2018-09-11T22:10:34### 2018-09-12T22:10:34###2018-09-13T22:10:34 ###2018-09-14T22:10:34###2018-09-15T22:10:34###2018-09-16T22:10:34
+370 351 224 5176,+62 533 266 3426,2018-09-15T12:12:59
...
```

## Data Config - Attribute Matching

The data config entry would be:

```
"communication-channel": {
    "dataPath": "path/to/communication-channel.csv",      // the absolute path to your data file
    "separator": ",",                                         // the separation character used in your data file (alternatives: "\t", ";", etc...)
    "processor": "communication-channel",                     // processor from processor config file
    "batchSize": 50,                                   // batchSize to be used for this data file
    "threads": 4,                                       // # of threads to be used for this data file
    "players": [                                        // player columns present in the data file
        {
            "columnName": "peer_1",                      // column name in data file
            "generator": "peer"                          // player generator in processor call to be used for the column
        },
        {
            "columnName": "peer_2",                      // column name in data file
            "generator": "peer"                          // player generator in processor call to be used for the column
        }
    ],
    "relationPlayers": [
      {
        "columnName": "call_started_at",                // this is the column in your data file containing the "matchByAttribute"
        "generator": "past-call",                       // it will use the past-call generator in your processor config
        "matchByAttribute": "started-at",               // it will use the started-at matchByAttribute processor
        "listSeparator": "###"                          // it is a list-like column with "###" as a separator
      }
    ]
}
```

## Data - Player Matching

2. This is how you can add a relation based on player matching:

Given the data file [communication-channel-pm.csv](https://github.com/bayer-science-for-a-better-life/grami/tree/master/src/test/resources/phone-calls/communication-channel-pm.csv):

```CSV
peer_1,peer_2
+81 308 988 7153,+351 515 605 7915
+7 171 898 0853,+57 629 420 5680
...
```

## Data Config - Player Matching

The data config entry would be identical to the one above, except for:

```
"communication-channel-pm": {
    "dataPath": "path/to/communication-channel-pm.csv",
    ...
    "relationPlayers": [                            // each list entry is a relationPlayer
      {
        "columnNames": ["peer_1", "peer_2"],        // two players will be used to identify the relation - these are the column names containing the attribute specified in the matchByPlayer object in the processor generator "past-call" 
        "generator": "past-call",                   // the generator in the processor configuration file to be used is "past-call"
        "matchByPlayers": ["caller", "callee"]      // the two player generators specified in the matchByPlayer object in the processor generator "past-call"
      }
    ]
}
```

For troubleshooting, it might be worth setting the troublesome data configuration entry to a single thread, as the log messages for error from grakn are more verbose and specific that way...

See the [full processor configuration file for phone-calls here](https://github.com/bayer-science-for-a-better-life/grami/tree/master/src/test/resources/phone-calls/processorConfig.json).
See the [full data configuration file for phone-calls here](https://github.com/bayer-science-for-a-better-life/grami/tree/master/src/test/resources/phone-calls/dataConfig.json).

# Append Attributes to Entities

It is often convenient to be able to append attributes to existing entities/relations that have already been inserted.

Given [append-twitter.csv](https://github.com/bayer-science-for-a-better-life/grami/tree/master/src/test/resources/phone-calls/append-twitter.csv):

```CSV
phone_number,twitter
+7 171 898 0853,@jojo
+263 498 495 0617,@hui###@bui
+370 351 224 5176,@lalulix
+81 308 988 7153,@go34
...
```

We can match a person entity on the phone-number attribute, and then insert the twitter-username as an additional attribute.

Given the following in our schema:

```GraphQL
twitter-username sub attribute,
      value string;

person sub entity,
        ...
        owns twitter-username;
```

### Processor Configuration

We create an append-attribute processor, which should look very familiar:

```
{
  "processor": "append-twitter-to-person",
  "processorType": "append-attribute",      // the append-attribute processor type must be set
  "schemaType": "person",                   // concept to which the attributes will be appended
  "conceptGenerators": {
    "attributes": {
    "phone-number": {                           // the attribute generator for the attribute used for identifying the entity/relation
        "attributeType": "phone-number",
        "valueType": "string"
      },
      "twitter-username": {                     // the attribute generator for the attribute to be migrated
        "attributeType": "twitter-username",
        "valueType": "string",
        "required": true
      }
    }
  }
}
```

### Data Configuration

The data config entry would look like:

```
"append-twitter": {
    "dataPath": "src/test/resources/phone-calls/append-twitter.csv",
    "separator": ",",
    "processor": "append-twitter-to-person",
    "attributes": [
      {
        "columnName": "phone_number",
        "generator": "phone-number",
        "match": true                       // the identifying attribute must contain the match flag
      },
      {
        "columnName": "twitter",
        "generator": "twitter-username",
        "listSeparator": "###"
      }
    ],
    "batchSize": 100,
    "threads": 4
  }
```


# Append Attributes or Insert Entities

If data for an entity has already been imported and you have another data source for the same entity, you might run into one of two use cases:

1. If you know all things of the entity type have already been imported, and you want to simply "fill" up the existing ones with more attributes from the additional data file. In this case, refer to [Appending Attributes](https://github.com/bayer-science-for-a-better-life/grami/wiki/Append-Attributes)
2. It is also possible, however, that you know that the second data source can either contain additional attributes for already inserted things, but also things of your type of interest that have not been inserted.

For example [person-append-or-insert.csv](https://github.com/bayer-science-for-a-better-life/grami/tree/master/src/test/resources/phone-calls/person-append-or-insert.csv)::

```
first_name,last_name,phone_number,city,age,nick_name
Melli,Winchcum,+7 171 898 0853,London,55,Mel
Sakura,,,Fire Village,13
Xylina,D'Alesco,+7 690 597 4443,Cambridge,51,Xyl
Sasuke,,+62 107 666 3334,Fire Village,13
Elenore,Stokey,+62 107 530 7500,Oxford,35,Elen
Naruto,Uzamaki,+62 107 321 3333,Fire Village,12
```

If you have already inserted person.csv, the following should happen:

1. Melli, Xylina and Elenore, which are already migrated, gain the additional attributes that are not in person.csv (in this case the nick_name column in each case). You want to uniquely identify them in the graph by using the phone_number column.
2. Sakura, Sasuke, and Naruto need to be inserted as new things because they either have no phone_number (Sakura), or they do have a phone_number but it does not match any existing thing migrated previously

This is how you do it:

Given the following in our schema:

```GraphQL
person sub entity,
        ...
        owns first-name,
        owns last-name,
        owns phone-number,
        owns city,
        owns age,
        owns nick-name,
        owns twitter-username,
        owns fakebook-link,
        ...;
```

### Processor Configuration

We create an append-or-insert processor, which looks like this:

```
{
  "processor": "person-append-or-insert",
  "processorType": "append-or-insert",
  "referenceProcessor": "person"
}
```

Note that we simply give it a unique ID, the correct processorType, and a reference to an already existing processor for "person"

### Data Configuration

The data config contains the "magic":

```
"person-insert-or-append": {
    "dataPath": [
        "src/test/resources/phone-calls/person-append-or-insert.csv"
    ],
    "separator": ",",
    "processor": "person-append-or-insert",                             // chose the correct processor
    "batchSize": 50,
    "threads": 4,
    "attributes": [
        {
            "columnName": "first_name",
            "generator": "first-name"
        },
        {
            "columnName": "last_name",
            "generator" : "last-name"
        },
        {
            "columnName": "phone_number",
            "generator": "phone-number",
            "match": true                                               // mark which column should be used to attempt a match
        },
        {
            "columnName": "city",
            "generator": "city"
        },
        {
            "columnName": "age",
            "generator": "age"
        },
        {
            "columnName": "nick_name",
            "generator": "nick-name",
            "listSeparator": ";"
        }
    ]
}
```

grami will then, for each row:

1. if the ```"match": true``` column contains an empty string/no value, insert as new thing
2. if the ```"match": true``` column contains a value, try to match an existing thing in the graph using that value
    1. if found, append all attributes in row that are not already present in the graph to the matched thing
    2. if not found, insert as new thing

Please note that when using the append-or-insert generator, one or more attributes must contain a ```"match": true``` entry, which implicitely means you can perform your match on more than one attribute per row.

# Column Preprocessing

Sometimes your data comes in an almost useful format. GraMi allows you to pre-process attribute columns using a regex preprocessor (any other ideas welcome!). It works like so:

After slightly extending our example schema by another attribute:
```GraphQL
fakebook-link sub attribute,
      value string;

person sub entity,
        ...
        owns fakebook-link;
```

### Data Config
```
"append-pp-fakebook": {
    "dataPath": "src/test/resources/phone-calls/append-fb-preprocessed.csv",
    "separator": ",",
    "processor": "append-pp-fb-to-person",
    "attributes": [
      {
        "columnName": "phone_number",
        "generator": "phone-number",
        "match": true
      },
      {
        "columnName": "fb",
        "generator": "fakebook-link",
        "listSeparator": "###",
        "preprocessor": {                               // add a preprocessor to an attribute
          "type": "regex",                              // there is currently only this type available
          "params": {                                   // the parameters the preprocessor requires
            "regexMatch" : "^.*(fakebook\\.com.*)/$",   // the regex to match on
            "regexReplace": "$1"                        // the regex to replace with
          }
        }
      }
    ],
    "batchSize": 100,
    "threads": 4
  }
```

### Processor Config

The processor config does not have to be modified in order to use the preprocessor:

```
{
"processor": "append-pp-fb-to-person",
  "processorType": "append-attribute",
  "schemaType": "person",
  "conceptGenerators": {
    "attributes": {
      "phone-number": {
        "attributeType": "phone-number",
        "valueType": "string"
      },
      "fakebook-link": {
        "attributeType": "fakebook-link",
        "valueType": "string",
        "required": true
      }
    }
  }
}
```

This will turn the following [append-fb-preprocessed.csv](https://github.com/bayer-science-for-a-better-life/grami/tree/master/src/test/resources/phone-calls/append-fb-preprocessed.csv):

```
phone_number,fb
+36 318 105 5629,https://www.fakebook.com/personOne/
+63 808 497 1769,https://www.fakebook.com/person-Two/
+62 533 266 3426,https://www.fakebook.com/person_three/
```

Using the first line as an example: it will insert only <fakebook.com/personOne> as the fakebook-link attribute.


# Custom Migration Order

The following is the default order of migrating data using grami:

1. separate / independent attributes (```"processorType": "attribute",```)
2. entities (```"processorType": "entity",```)
3. relations containing only entities (```"processorType": "relation",```)
4. nested relations containing relations and optionally entities (```"processorType": "nested-relation",```)
5. attributes to be appended to existing entities or relations (```"processorType": "append-attribute",```)
6. relations that have attributes as players (```"processorType": "attribute-relation",```)

This sequence covers most use cases. For exceptions, you can do the following in your data config:

```
"person-order3": {
    "orderAfter": 3,
    "dataPath": "src/test/resources/phone-calls/person3.csv",
    "separator": ",",
    "processor": "person",
    ...
},
"person-order1": {
    "orderAfter": 1,
    "dataPath": "src/test/resources/phone-calls/person1.csv",
    "separator": ",",
    "processor": "person",
    ...
},
"person-order2": {
    "orderAfter": 2,
    "dataPath": "src/test/resources/phone-calls/person2.csv",
    "separator": ",",
    "processor": "person",
    ...
}
```

Using the "orderAfter" attribute will let you determine the order of the all "orderAfter"-containing entries. Migration will processed from lowest to highest value.

# GraMi as a Dependency

## Maven:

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
    <version>0.1.1</version>
</dependency>
```

## Gradle:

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
    implementation 'com.github.bayer-science-for-a-better-life:grami:0.1.1'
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

    private static final String graknURI = "127.0.0.1:1729";               // defines which grakn server to migrate into
    private static final String databaseName = "yourFavoriteDatabase";      // defines which keyspace to migrate into

    private static final MigrationConfig migrationConfig = new MigrationConfig(graknURI, databaseName, schema, dataConfig, processorConfig);

    public static void main(String[] args) throws IOException {
        GraknMigrator mig = new GraknMigrator(migrationConfig, migrationStatus, true);
        mig.migrate();
    }
}
```

The boolean flag cleanAndMigrate set to *true* as shown in:

```Java
GraknMigrator mig = new GraknMigrator(migrationConfig, migrationStatus, true);
```

will, if exists, delete the schema and all data in the given keyspace.
If set to *false*, GraMi will continue migration according to the migrationStatus file - meaning it will continue where it left off previously and leave the schema as it is.


# GraMi as an Executable CLI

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
  -V, --version              Print version information and exit.
```

### grami schema update help:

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


# Schema Updating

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

# Configure Logging

For control of GraMi logging, add the following to your log4j2.xml configuration:

```XML
<Configuration>
    <Appenders>
        <Console name="Console">
            <PatternLayout pattern="%d{HH:mm:ss.SSS} [%t] %-5level %logger{36} - %msg%n"/>
        </Console>
        <File name="logFile" fileName="grami-log.log">      <!-- change log file path here -->
            <PatternLayout pattern="%d{HH:mm:ss.SSS} [%t] %-5level %logger{36} - %msg%n"/>
        </File>
        <File name="dataLogFile" fileName="grami-data-warn.log">    <!-- change data issue log file path here -->
            <PatternLayout pattern="%d{HH:mm:ss.SSS} [%t] %-5level %logger{36} - %msg%n"/>
        </File>
        <Async name="AsyncLog">
            <AppenderRef ref="logFile"/>
        </Async>
        <Async name="AsyncData">
            <AppenderRef ref="dataLogFile"/>
        </Async>
    </Appenders>
    <Loggers>
        <Logger name="com.bayer.dt.grami.data" level="WARN">
            <AppenderRef ref="AsyncData"/>
        </Logger>
        <Logger name="com.bayer.dt.grami" level="INFO">     <!-- change level to DEBUG or TRACE for more information. Set to INFO for large imports -->
            <AppenderRef ref="Console"/>
            <AppenderRef ref="AsyncLog"/>
        </Logger>
        <Root level="OFF" />
    </Loggers>
</Configuration>
```

For tracking the progress of your importing, the suggested logging level for GraMi is "INFO". For more detailed output, set the level to DEBUG or TRACE at your convenience.
