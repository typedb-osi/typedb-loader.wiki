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

