## Data
The following routes return **JSON** data.

### Elections
`/elections`

Returns all available elections, plus the associated parties and their corresponding colors, which can also be retrieved by the parties web service call [`/{electionSlug}/parties`](https://github.com/fhstp-mfg/geowahl-web/wiki/API/_edit#parties).

**Results format example:** `/elections`
```js
[
  {
    "id": 1,
    "slug": "bpw16a"
    "name": "BPW16 1. Wahlgang",

    "parties" : [
      {
        "name": "Hofer",
        "rgba": { "r": 14, "g": 66, "b": 142, "a": 1 },
        "hex": "#0E428E"
      }, {
        "name": "VdB",
        "rgba": { "r": 120, "g": 175, "b": 53, "a": 1 },
        "hex": "#78AF35"
      }, 
      ...
    ]
  }, 
  ...
]
```

### Parties
`/{electionSlug}/parties`

Returns all parties for an election; each party contains [their corresponding colors](https://github.com/fhstp-mfg/geowahl-web/wiki/Parties#colors).

**Results format example:** `/bpw16b/parties`
```js
[
  {
    "name": "Hofer",
    "rgba": { "r": 14, "g": 66, "b": 142, "a": 1 },
    "hex": "#0E428E"
  },
  {
    "name": "VdB",
    "rgba": { "r": 120, "g": 175, "b": 53, "a": 1 },
    "hex": "#78AF35"
  }
]
```

### States

`/{electionSlug}/states`

**Results format example:**
```js
[
  {
    "id": "all",
    "slug": "all"
    "name": "Alle Bundesländer"
  },
  {
    "id": 1,
    "slug": "w",
    "name": "Wien"
  },
  ...
]
```

### Districts

`/{electionSlug}/{stateSlug}/districts`

**Results format example:**
```js
[
  {
    "name": "Innere Stadt",
    "results": [
      { "name": "Griss", "votes": 1629 },
      { "name": "Hofer", "votes": 1012 },
      { "name": "Hundstorfer", "votes": 400 },
      { "name": "Khol", "votes": 595 },
      { "name": "Lugner", "votes": 95 },
      { "name": "VdB", "votes": 2065 }
    ]
  },
  ...
]
```

### District

`/{electionSlug}/{stateSlug}/{districtId}`

**NOTE** The districtId parameter may be _an id_ or `all`, which returns data for _all_ districts.
```js
[
  {
    "name": "{DISTRICT_NAME}",
    "results": [
      {
        "name": "{PARTY_NAME}",
        "votes": {VOTE_COUNT}, 
        "percent": "{PERCENTAGE}"
      },
      ...
    ]
  },
  ...
]
```

## Views
The following route(s) return a **HTML** view.

### Donut Chart

`/{electionSlug}/{stateSlug}/{districtId}/donut-chart`

**NOTE** The districtId parameter may be _an id_ or `all`, which returns a visualization for _all_ districts.