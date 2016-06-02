## Data
The following routes return **JSON** data.

### Elections (all)
`/elections`

Returns all available elections, plus the associated data from the [states](https://github.com/fhstp-mfg/geowahl-web/wiki/API/#states), [parties](https://github.com/fhstp-mfg/geowahl-web/wiki/API/#parties) and [results](https://github.com/fhstp-mfg/geowahl-web/wiki/API/#results) web services.

**Results format example:** `/elections`
```js
[
  {
    "id": 1,
    "slug": "bpw16a"
    "name": "BPW16 1. Wahlgang",

    "states": [ ... ], // can also be retrieved by the states web service: /{electionSlug}/states
    "parties": [ ... ], // can also be retrieved by the parties web service: /{electionSlug}/parties
    "results": [ ... ] // can also be retrieved by the total results web service: /{electionSlug}/results
  }, 
  ...
]
```

### Election (single)
`/{electionSlug}`

Returns an available election for the corresponding `electionSlug`, plus the associated data from the [states](https://github.com/fhstp-mfg/geowahl-web/wiki/API/#states), [parties](https://github.com/fhstp-mfg/geowahl-web/wiki/API/#parties) and [results](https://github.com/fhstp-mfg/geowahl-web/wiki/API/#results) web services.

**Results format example:**
```js
{
  "id": 1,
  "slug": "bpw16a"
  "name": "BPW16 1. Wahlgang",

  "states": [ ... ], // can also be retrieved by the states web service: /{electionSlug}/states
  "parties": [ ... ], // can also be retrieved by the parties web service: /{electionSlug}/parties
  "results": [ ... ] // can also be retrieved by the total results web service: /{electionSlug}/results
}
```

### States
`/{electionSlug}/states`

Returns all states for an election.

**Results format example:**
```js
[
  {
    "id": "all",
    "slug": "results"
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

### Parties
`/{electionSlug}/parties`

Returns all parties for an election. Each party contains [their corresponding colors](https://github.com/fhstp-mfg/geowahl-web/wiki/Parties#colors).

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

### Results
`/{electionSlug}/{stateSlug}`

Returns all results for the provided `stateSlug`. 

**NOTE** If `stateSlug` is set to `results`, then the results for **all states** are returned.

**Results format example:** `/bpw16b/results`
```js
[
  {
    "name": "Hofer",
    "votes": {PARTY_RESULTS}
  },
  {
    "name": "VdB",
    "votes": {PARTY_RESULTS}
  }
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