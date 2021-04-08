The following is the default order of migrating data using grami:

 1. separate / independent attributes (```"processorType": "attribute",```)
 2. entities (```"processorType": "entity",```)
 3. relations containing only entities (```"processorType": "relation",```)
 4. nested relations containing relations and optionally entities (```"processorType": "nested-relation",```)
 5. attributes to be appended to existing entities or relations (```"processorType": "append-attribute",```)
 6. relations that have attributes as players (```"processorType": "attribute-relation",```)

This sequence covers most use cases. For exceptions, you can do the following in your data config:

```JSON
"person-order3": {
    "orderAfter": 3,
    "dataPath": "src/test/resources/phone-calls/person3.csv",
    "separator": ",",
    "processor": "person",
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
        "generator": "phone-number"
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
    }]
},
"person-order1": {
    "orderAfter": 1,
    "dataPath": "src/test/resources/phone-calls/person1.csv",
    "separator": ",",
    "processor": "person",
    "batchSize": 50,
    "threads": 4,
    "attributes": [
    {
        "columnName": "first_name",
        "generator": "first-name"
    },
    {
        "columnName": "last_name",
        "generator": "last-name"
    },
    {
        "columnName": "phone_number",
        "generator": "phone-number"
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
    }]
},
"person-order2": {
    "orderAfter": 2,
    "dataPath": "src/test/resources/phone-calls/person2.csv",
    "separator": ",",
    "processor": "person",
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
        "generator": "phone-number"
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
    }]
}
```

Using the "orderAfter" attribute will let you determine the order of the all "orderAfter"-containing entries. Migration will processed from lowest to highest value.