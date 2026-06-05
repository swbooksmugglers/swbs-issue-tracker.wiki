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

