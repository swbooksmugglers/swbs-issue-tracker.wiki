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

docType
* author
* series
* work


PRH Author Mapping

| Name           | Id        |
|----------------|-----------|
| Ashley Poston  | 2142582   |
| Chuck Wendig   | 2019853   |
| Kiersten White | 258110    |


## Getting author id from author name
The best way to turn a name into a key would be to use the /search endpoint like this:

```
https://api.penguinrandomhouse.com/resources/v2/title/domains/PRH.US/search?api_key=<api-key>&q=Roux&docType=author
```

If we know that we only want to get 'author' documents back, we can specify that with docType=author. There are also some alternative representations such as the search display view:

```
https://api.penguinrandomhouse.com/resources/v2/title/domains/PRH.US/search/views/search-display?api_key=<api-key>&q=Roux&docType=author
```

## API Examples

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
            "href": "https://api.penguinrandomhouse.com/title/client/Public/domains/PRH.US/authors/views/featured?api_key=<api-key>&propertyName=Star+Wars+%28R%29&onTour=true",
            "method": "GET",
            "parameters": null
        }, {
            "rel": "https://api.penguinrandomhouse.com/title/views/list-display/definition",
            "href": "https://api.penguinrandomhouse.com/title/client/Public/domains/PRH.US/authors/views/list-display?api_key=<api-key>&propertyName=Star+Wars+%28R%29&onTour=true",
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


Search for Events by author Id (2 different APIs that return same results)
// test authorId = 258110
```
https://api.penguinrandomhouse.com/resources/v2/title/domains/PRH.US/events?suppressLinks=true&authorId=258110&api_key=<api-key>


https://api.penguinrandomhouse.com/resources/v2/title/domains/PRH.US/authors/258110/events?suppressLinks=true&api_key=<api-key>
```

Results - returns all the events for the author
```
{
  "status": "ok",
  "recordCount": 27,
  "startTimestamp": "2026-06-05T03:56:58Z",
  "endTimestamp": "2026-06-05T03:56:58Z",
  "timeTaken": 15,
  "data": {
    "events": [
      {
        "eventId": 1667144,
        "eventDate": "2016-06-28",
        "location": "MYSTERIOUS GALAXY",
        "eventTime": "6:00 PM",
        "address1": "5943 BALBOA AVE STE 100",
        "address2": null,
        "city": "SAN DIEGO",
        "state": "CA",
        "zip": "92111-2711",
        "status": "Confirmed",
        "eventDateEnd": null,
        "eventTimeEnd": null,
        "description": "Launch event for New York Times Bestselling Author Kiersten White's AND I DARKEN with Marie Lu, author of LEGENDS",
        "comments": null,
        "referenceUrl": null,
        "_embeds": null,
        "_links": []
      },
      {
        "eventId": 1668181,
        "eventDate": "2016-07-16",
        "location": "The King's English",
        "eventTime": "7:00 PM",
        "address1": "1511 1500 E",
        "address2": null,
        "city": "Salt Lake City",
        "state": "UT",
        "zip": "84105",
        "status": "Confirmed",
        "eventDateEnd": null,
        "eventTimeEnd": null,
        "description": "In-Store Event with New York Times bestselling author Kiersten White for her new book AND I DARKEN",
        "comments": null,
        "referenceUrl": null,
        "_embeds": null,
        "_links": []
      },
      {
        "eventId": 1724657,
        "eventDate": "2016-07-15",
        "location": "THE KING'S ENGLISH",
        "eventTime": "7:00 PM",
        "address1": "1511 S 1500 E",
        "address2": null,
        "city": "SALT LAKE CITY",
        "state": "UT",
        "zip": "84105-2896",
        "status": "Confirmed",
        "eventDateEnd": null,
        "eventTimeEnd": null,
        "description": "Event with New York Times Bestselling author Kiersten White with books sold through The King's English",
        "comments": null,
        "referenceUrl": null,
        "_embeds": null,
        "_links": []
      },
      {
        "eventId": 1771963,
        "eventDate": "2016-06-11",
        "location": "BARNES AND NOBLE #2153",
        "eventTime": "5:00 PM",
        "address1": "2615 VISTA WAY",
        "address2": null,
        "city": "OCEANSIDE",
        "state": "CA",
        "zip": "92054-6342",
        "status": "Confirmed",
        "eventDateEnd": null,
        "eventTimeEnd": null,
        "description": "Teen Book Festival event featuring Kiersten White",
        "comments": null,
        "referenceUrl": null,
        "_embeds": null,
        "_links": []
      },
      {
        "eventId": 1920736,
        "eventDate": "2016-10-23",
        "location": "Indigo Teen Panel,\r\nChapters,\r\nMarket Mall,\r\n53 Quarry Edge Dr.",
        "eventTime": "2:00 pm",
        "address1": "chapters.indigo.ca",
        "address2": null,
        "city": "Brampton",
        "state": "ON",
        "zip": null,
        "status": "Confirmed",
        "eventDateEnd": null,
        "eventTimeEnd": null,
        "description": null,
        "comments": null,
        "referenceUrl": null,
        "_embeds": null,
        "_links": []
      },
      {
        "eventId": 1952162,
        "eventDate": "2016-11-01",
        "location": "BOOKS OF WONDER",
        "eventTime": "6:00 PM",
        "address1": "18 W 18TH ST",
        "address2": null,
        "city": "NEW YORK",
        "state": "NY",
        "zip": "10011-4607",
        "status": "Confirmed",
        "eventDateEnd": null,
        "eventTimeEnd": null,
        "description": "Panel: Amie Kaufman & Jay Kristoff, Kiersten White, Catherine Egan",
        "comments": null,
        "referenceUrl": null,
        "_embeds": null,
        "_links": []
      },
      {
        "eventId": 1952163,
        "eventDate": "2016-11-03",
        "location": "Bethesda Library",
        "eventTime": "7:00 PM",
        "address1": "7400 Arlington Rd",
        "address2": null,
        "city": "Bethesda",
        "state": "MD",
        "zip": "20814",
        "status": "Confirmed",
        "eventDateEnd": null,
        "eventTimeEnd": null,
        "description": "Panel: Amie Kaufman & Jay Kristoff, Kiersten White, Catherine Egan",
        "comments": null,
        "referenceUrl": null,
        "_embeds": null,
        "_links": []
      },
      {
        "eventId": 1965893,
        "eventDate": "2016-10-24",
        "location": "BARNES AND NOBLE #2072",
        "eventTime": "7:00 PM",
        "address1": "5604 BAY ST",
        "address2": null,
        "city": "EMERYVILLE",
        "state": "CA",
        "zip": "94608-2408",
        "status": "Confirmed",
        "eventDateEnd": null,
        "eventTimeEnd": null,
        "description": "In-Store Panel Event",
        "comments": null,
        "referenceUrl": null,
        "_embeds": null,
        "_links": []
      },
      {
        "eventId": 1965906,
        "eventDate": "2016-11-02",
        "location": "Barnes & Noble #2889",
        "eventTime": "6:30 PM",
        "address1": "2614 CENTRAL AVENUE",
        "address2": null,
        "city": "YONKERS",
        "state": "NY",
        "zip": "10710",
        "status": "Confirmed",
        "eventDateEnd": null,
        "eventTimeEnd": null,
        "description": "In-Store Panel Event",
        "comments": null,
        "referenceUrl": null,
        "_embeds": null,
        "_links": []
      },
      {
        "eventId": 2579822,
        "eventDate": "2017-06-27",
        "location": "MYSTERIOUS GALAXY",
        "eventTime": "7:00 PM",
        "address1": "5943 BALBOA AVE STE 100",
        "address2": null,
        "city": "SAN DIEGO",
        "state": "CA",
        "zip": "92111-2711",
        "status": "Confirmed",
        "eventDateEnd": null,
        "eventTimeEnd": null,
        "description": "Launch Event",
        "comments": null,
        "referenceUrl": "http://www.mystgalaxy.com/event",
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
      },
      {
        "rel": "next",
        "href": "https://api.penguinrandomhouse.com/title/domains/PRH.US/authors/258110/events?api_key=<api-key>&authorId=258110&start=10",
        "method": "GET",
        "parameters": null
      }
    ]
  },
  "error": null,
  "params": {
    "suppressLinks": true,
    "authorId": "258110",
    "clientGroup": "Public",
    "domain": "PRH.US"
  },
  "requestedMethod": "listEvents"
}
```

Search events by propertyName = Star Wars (R)
```
https://api.penguinrandomhouse.com/resources/v2/title/domains/PRH.US/events?suppressLinks=true&propertyName=Star+Wars+%28R%29&api_key=<api-key>
```

Search for "thrawn" by docType = work
```
https://api.penguinrandomhouse.com/resources/v2/title/domains/PRH.US/search?q=thrawn&docType=work&api_key=<api-key>
```

Search for "roux" by docType = author (recommended way to get author Id by author name)
```
https://api.penguinrandomhouse.com/resources/v2/title/domains/PRH.US/search/views/search-display?q=Roux&docType=author&api_key=<api-key>
```

Search for upcoming titles (within 90 days) by seriesCode = NSW
```
https://api.penguinrandomhouse.com/resources/v2/title//domains/PRH.US/titles?showComingSoon=true&seriesCode=NSW&suppressLinks=true&api_key=<api-key>
```


Search for upcoming titles (within 90 days) by propertyName = Star Wars (R)
```
https://api.penguinrandomhouse.com/resources/v2/title//domains/PRH.US/titles?showComingSoon=true&propertyName=Star%20Wars%20(R)&suppressLinks=true&api_key=<api-key>
```