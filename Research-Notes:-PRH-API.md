Useful querystring params:
```
// don't populate links[]
suppressLinks=true
```

Reference Params:

```
"division": {
   "code": "5K",
   "description": "Disney - RHCB"
},
"imprint": {
   "code": "317",
   "description": "Random House/Star Wars"
},
"publisher": {
   "code": "5K5K",
   "description": "Disney - RHCB"
},
```

```
// Random House Worlds
"division": {
   "code": "14",
   "description": "Random House Worlds"
 },
 "imprint": {
   "code": "142",
   "description": "Random House Worlds"
 },
 "publisher": {
   "code": "1414",
   "description": "Random House Worlds"
 },
```


Search Authors by authorLastInitial
```
https://api.penguinrandomhouse.com/resources/v2/title/domains/PRH.US/authors?authorLastInitial=z&api_key=<api-key>
```

Search Title by isbn
```
https://api.penguinrandomhouse.com/resources/v2/title/domains/PRH.US/titles/9798217302536?api_key=<api-key>
```

Search Titles by imprintCode
```
https://api.penguinrandomhouse.com/resources/v2/title/domains/PRH.US/titles?imprintCode=317&api_key=<api-key>
```

Search Coming Soon Titles by imprintCode
```
https://api.penguinrandomhouse.com/resources/v2/title//domains/PRH.US/titles?showComingSoon=true&imprintCode=317&&api_key=<api-key>
```

Search Series by seriesCode
```
// request
https://api.penguinrandomhouse.com/resources/v2/title/domains/PRH.US/series?seriesCode=NSW&api_key=<api-key>

// response
"series": [
    {
        "seriesCode": "NSW",
        "seriesName": "Star Wars",
        "description": null,
        "seriesCount": 6,
        "seriesDate": "2026-06-02",
        "isNumbered": true,
        "isKids": false,
        "seoFriendlyUrl": "/series/NSW/star-wars",
        "_embeds": null,
        "_links": [...]
    }
]
```

Search for Authors using onTour = true and propertyName = Star Wars (R)
```
https://api.penguinrandomhouse.com/resources/v2/title/domains/PRH.US/authors?suppressLinks=true&propertyName=Star+Wars+%28R%29&onTour=true&api_key=<api-key>
```

Response
```
{
    "status": "ok",
    "recordCount": 2,
    "startTimestamp": "2026-06-05T03:50:51Z",
    "endTimestamp": "2026-06-05T03:50:51Z",
    "timeTaken": 54,
    "data": {
        "authors": [{
            "authorId": 258110,
            "display": "Kiersten White",
            "first": "Kiersten",
            "last": "White",
            "company": {
                "key": "R_H",
                "value": null
            },
            "clientSourceId": 0,
            "seoFriendlyUrl": "/authors/258110/kiersten-white",
            "contribRoleCode": null,
            "contribRoleDesc": null,
            "primaryFlag": null,
            "_embeds": null,
            "_links": []
        }, {
            "authorId": 2142582,
            "display": "Ashley Poston",
            "first": "Ashley",
            "last": "Poston",
            "company": {
                "key": "R_H",
                "value": null
            },
            "clientSourceId": 0,
            "seoFriendlyUrl": "/authors/2142582/ashley-poston",
            "contribRoleCode": null,
            "contribRoleDesc": null,
            "primaryFlag": null,
            "_embeds": null,
            "_links": []
        }],
        "_embeds": null,
        "_links": [{
            "rel": "https://api.penguinrandomhouse.com/title/domains/definition",
            "href": "https://api.penguinrandomhouse.com/title",
            "method": "GET",
            "parameters": null
        }, {
            "rel": "https://api.penguinrandomhouse.com/title/views/featured/definition",
            "href": "https://api.penguinrandomhouse.com/title/client/Public/domains/PRH.US/authors/views/featured?api_key=vcmwrmvv24hdkjssnshj4vjp&propertyName=Star+Wars+%28R%29&onTour=true",
            "method": "GET",
            "parameters": null
        }, {
            "rel": "https://api.penguinrandomhouse.com/title/views/list-display/definition",
            "href": "https://api.penguinrandomhouse.com/title/client/Public/domains/PRH.US/authors/views/list-display?api_key=vcmwrmvv24hdkjssnshj4vjp&propertyName=Star+Wars+%28R%29&onTour=true",
            "method": "GET",
            "parameters": null
        }]
    },
    "error": null,
    "params": {
        "onTour": true,
        "suppressLinks": true,
        "propertyName": "Star Wars (R)",
        "clientGroup": "Public",
        "domain": "PRH.US"
    },
    "requestedMethod": "listAuthors"
}
```


Search for Events by author Id
```
// test authorId = 2136249 (Zirin from the example above)
https://api.penguinrandomhouse.com/resources/v2/title/domains/PRH.US/events?suppressLinks=true&authorId=2136249&api_key=<api-key>
```

Results - returns all the events for the author
```
{
    "status": "ok",
    "recordCount": 14,
    "startTimestamp": "2026-06-05T03:21:20Z",
    "endTimestamp": "2026-06-05T03:21:20Z",
    "timeTaken": 12,
    "data": {
        "events": [{
            "eventId": 4914551,
            "eventDate": "2018-05-17",
            "location": "BUSBOYS AND POETS 14TH AND V INC\r\nDBA: BUSBOYS AND POETS",
            "eventTime": "6:30",
            "address1": "2021 14TH ST NW",
            "address2": null,
            "city": "WASHINGTON",
            "state": "DC",
            "zip": "20009-4436",
            "status": "Confirmed",
            "eventDateEnd": null,
            "eventTimeEnd": null,
            "description": "Dave Zirin in conversation with Howard Bryant",
            "comments": null,
            "referenceUrl": null,
            "_embeds": null,
            "_links": []
        }, {
            "eventId": 5035620,
            "eventDate": "2018-05-16",
            "location": "20 Jay St, \r\nSuite 1010",
            "eventTime": "7PM",
            "address1": null,
            "address2": null,
            "city": "Brooklyn",
            "state": "NY",
            "zip": "11201",
            "status": "Confirmed",
            "eventDateEnd": null,
            "eventTimeEnd": null,
            "description": null,
            "comments": null,
            "referenceUrl": null,
            "_embeds": null,
            "_links": []
        }, {
            "eventId": 5051185,
            "eventDate": "2018-08-16",
            "location": "ELLIOTT BAY BOOK CO\r\nIRINA RUBINA",
            "eventTime": "7PM",
            "address1": "1521 10TH AVE",
            "address2": null,
            "city": "SEATTLE",
            "state": "WA",
            "zip": "98122-3806",
            "status": "Confirmed",
            "eventDateEnd": null,
            "eventTimeEnd": null,
            "description": null,
            "comments": null,
            "referenceUrl": null,
            "_embeds": null,
            "_links": []
        }, {
            "eventId": 5051187,
            "eventDate": "2018-05-24",
            "location": "POWELL'S BOOKS",
            "eventTime": "7PM",
            "address1": "3415 SW CEDAR HILLS BLVD",
            "address2": null,
            "city": "BEAVERTON",
            "state": "OR",
            "zip": "97005-1337",
            "status": "Canceled",
            "eventDateEnd": null,
            "eventTimeEnd": null,
            "description": "Reading/Signing",
            "comments": null,
            "referenceUrl": null,
            "_embeds": null,
            "_links": []
        }, {
            "eventId": 5294185,
            "eventDate": "2018-05-31",
            "location": "VOLUMES LLC\r\nVOLUMES BOOKCAFE",
            "eventTime": null,
            "address1": "1474 N MILWAUKEE AVE",
            "address2": null,
            "city": "CHICAGO",
            "state": "IL",
            "zip": "60622-9225",
            "status": "Confirmed",
            "eventDateEnd": null,
            "eventTimeEnd": null,
            "description": null,
            "comments": null,
            "referenceUrl": null,
            "_embeds": null,
            "_links": []
        }, {
            "eventId": 32980267,
            "eventDate": "2026-09-22",
            "location": "ELLIOTT BAY BOOK CO\r\nIRINA RUBINA",
            "eventTime": "7pm",
            "address1": "1521 10TH AVE",
            "address2": null,
            "city": "SEATTLE",
            "state": "WA",
            "zip": "98122-3806",
            "status": "Confirmed",
            "eventDateEnd": null,
            "eventTimeEnd": null,
            "description": null,
            "comments": null,
            "referenceUrl": null,
            "_embeds": null,
            "_links": []
        }, {
            "eventId": 33132051,
            "eventDate": "2026-08-03",
            "location": "GREENLIGHT BOOKSTORE",
            "eventTime": null,
            "address1": "686 FULTON ST",
            "address2": null,
            "city": "BROOKLYN",
            "state": "NY",
            "zip": "11217-1609",
            "status": "Confirmed",
            "eventDateEnd": null,
            "eventTimeEnd": null,
            "description": null,
            "comments": null,
            "referenceUrl": null,
            "_embeds": null,
            "_links": []
        }, {
            "eventId": 33132059,
            "eventDate": "2026-08-06",
            "location": "POLITICS AND PROSE BOOKSTORE",
            "eventTime": "7:00 PM",
            "address1": "5015 CONNECTICUT AVE NW",
            "address2": null,
            "city": "WASHINGTON",
            "state": "DC",
            "zip": "20008-2024",
            "status": "Confirmed",
            "eventDateEnd": null,
            "eventTimeEnd": null,
            "description": null,
            "comments": null,
            "referenceUrl": "https://politics-prose.com/david-zirin-080626",
            "_embeds": null,
            "_links": []
        }, {
            "eventId": 33132064,
            "eventDate": "2026-08-10",
            "location": "HARVARD BOOK STORE INC",
            "eventTime": null,
            "address1": "1256 MASSACHUSETTS AVE",
            "address2": null,
            "city": "CAMBRIDGE",
            "state": "MA",
            "zip": "02138-3820",
            "status": "Confirmed",
            "eventDateEnd": null,
            "eventTimeEnd": null,
            "description": null,
            "comments": null,
            "referenceUrl": null,
            "_embeds": null,
            "_links": []
        }, {
            "eventId": 33132070,
            "eventDate": "2026-08-13",
            "location": "BUSBOYS AND POETS 14TH AND V INC\r\nDBA: BUSBOYS AND POETS",
            "eventTime": null,
            "address1": "2021 14TH ST NW",
            "address2": null,
            "city": "WASHINGTON",
            "state": "DC",
            "zip": "20009-4436",
            "status": "Confirmed",
            "eventDateEnd": null,
            "eventTimeEnd": null,
            "description": null,
            "comments": null,
            "referenceUrl": "https://www.busboysandpoets.com/events/th-evt-56903331/",
            "_embeds": null,
            "_links": []
        }],
        "_embeds": null,
        "_links": [{
            "rel": "https://api.penguinrandomhouse.com/title/domains/definition",
            "href": "https://api.penguinrandomhouse.com/title",
            "method": "GET",
            "parameters": null
        }, {
            "rel": "next",
            "href": "https://api.penguinrandomhouse.com/title/domains/PRH.US/authors/2136249/events?api_key=vcmwrmvv24hdkjssnshj4vjp&authorId=2136249&start=10",
            "method": "GET",
            "parameters": null
        }]
    },
    "error": null,
    "params": {
        "suppressLinks": true,
        "authorId": "2136249",
        "clientGroup": "Public",
        "domain": "PRH.US"
    },
    "requestedMethod": "listEvents"
}
```

Get Property by imprintCode
```
https://api.penguinrandomhouse.com/resources/v2/title/domains/PRH.US/properties?suppressLinks=true&imprintCode=317&api_key=<api-key>
```

```
{
  "status": "ok",
  "recordCount": 9,
  "startTimestamp": "2026-06-05T03:45:13Z",
  "endTimestamp": "2026-06-05T03:45:13Z",
  "timeTaken": 12,
  "data": {
    "properties": [
      {
        "propertyName": "Star Wars (R)",
        "_embeds": null,
        "_links": []
      },
      {
        "propertyName": "Star Wars: Acoylte",
        "_embeds": null,
        "_links": []
      },
      {
        "propertyName": "Star Wars: Book of Boba Fett",
        "_embeds": null,
        "_links": []
      },
      {
        "propertyName": "Star Wars: Clone Wars",
        "_embeds": null,
        "_links": []
      },
      {
        "propertyName": "Star Wars: Galaxy's Edge",
        "_embeds": null,
        "_links": []
      },
      {
        "propertyName": "Star Wars: High Republic",
        "_embeds": null,
        "_links": []
      },
      {
        "propertyName": "Star Wars: Mandalorian",
        "_embeds": null,
        "_links": []
      },
      {
        "propertyName": "Star Wars: Rebels",
        "_embeds": null,
        "_links": []
      },
      {
        "propertyName": "Star Wars: Young Jedi Advent",
        "_embeds": null,
        "_links": []
      }
    ],
    "_embeds": null,
    "_links": [
      {
        "rel": "https://api.penguinrandomhouse.com/title/domains/definition",
        "href": "https://api.penguinrandomhouse.com/title",
        "method": "GET",
        "parameters": null
      }
    ]
  },
  "error": null,
  "params": {
    "imprintCode": "317",
    "suppressLinks": true,
    "clientGroup": "Public",
    "domain": "PRH.US"
  },
  "requestedMethod": "listProperties"
}
```
