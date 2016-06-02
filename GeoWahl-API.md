# JSON Data
The following routes return **JSON** data.

### All Elections
`/elections`

Returns all available elections, plus the associated data from the [states](https://github.com/fhstp-mfg/geowahl-web/wiki/GeoWahl-API/#states), [parties](https://github.com/fhstp-mfg/geowahl-web/wiki/GeoWahl-API/#parties) and [results](https://github.com/fhstp-mfg/geowahl-web/wiki/GeoWahl-API/#results) web services.

**JSON format example:** `/elections`
```js
{
  "elections": [
    {
      "id": 1,
      "slug": "bpw16a"
      "name": "BPW16 1. Wahlgang",

      "states": [ ... ], // also retrieved by: /{electionSlug}/states
      "parties": [ ... ], // also retrieved by: /{electionSlug}/parties
      "results": [ ... ] // also retrieved by: /{electionSlug}/results
    }, 
    ...
  ]
}
```

### Election (single)
`/{electionSlug}`

Returns an available election for the provided `electionSlug`, plus the associated data from the [states](https://github.com/fhstp-mfg/geowahl-web/wiki/GeoWahl-API/#states), [parties](https://github.com/fhstp-mfg/geowahl-web/wiki/GeoWahl-API/#parties) and [results](https://github.com/fhstp-mfg/geowahl-web/wiki/GeoWahl-API/#results) web services.

**JSON format example:**
```js
{
  "id": 1,
  "slug": "bpw16a"
  "name": "BPW16 1. Wahlgang",

  "states": [ ... ], // also retrieved by: /{electionSlug}/states
  "parties": [ ... ], // also retrieved by: /{electionSlug}/parties
  "results": [ ... ] // also retrieved by: /{electionSlug}/results
}
```

### States
`/{electionSlug}/states`

Returns all available states for an election.

**JSON format example:** `/bpw16b/states`
```js
{
  "states": [
    {
      "id": 0,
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
}
```

### Parties
`/{electionSlug}/parties`

Returns all parties for an election. Each party contains corresponding colors, which you can look up under the [Parties Color Definition](https://github.com/fhstp-mfg/geowahl-web/wiki/Parties-Color-Definition) page.

**JSON format example:** `/bpw16b/parties`
```js
{
  "parties": [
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
}
```

### Results
`/{electionSlug}/{stateSlug}`

Returns the total results for the provided `stateSlug`. 

**NOTE** If `stateSlug` is set to `results`, then the **total results** of **all available states** are returned.

**NOTE** Results arrays always contain:
- PARTY_NAME (String)
- PARTY_VOTES (Integer)
- PARTY_PERCENT_ROUNDED (Float w/ 2 decimals)
- PARTY_PERCENT_EXACT (Float w/ all decimals)

**JSON format example:** `/bpw16b/results` or `/bpw16b/w`
```js
{
  "results": [
    {
      "name": "Hofer",
      "votes": {PARTY_VOTES},
      "percent": {PARTY_PERCENT_ROUNDED},
      "exact": {PARTY_PERCENT_EXACT}
    },
    {
      "name": "VdB",
      "votes": {PARTY_VOTES},
      "percent": {PARTY_PERCENT_ROUNDED},
      "exact": {PARTY_PERCENT_EXACT}
    }
  ]
}
```

### Districts
`/{electionSlug}/{stateSlug}/districts`

Returns all districts and the corresponding results for the provided `stateSlug`. (The results array format stays the same.)

**JSON format example:** `/bpw16a/w`
```js
{
  "districts": [
    {
      "name": "Innere Stadt",
      "results": [ ... ]
    },
    ...
  ]
}
```

**NOTE** If `stateSlug` is set to `results` (see example below), then the **total results** of **each available state** are returned. In this case the property `districts` actually contains an array of `states` and the total results for each corresponding state.

**JSON format example:** `/bpw16b/results`
```js
{
  "districts": [
    {
      "name": "Wien",
      "results": [
        {
          "name": "Hofer",
          "votes": {PARTY_TOTAL_VOTES},
          "percent": {PARTY_TOTAL_PERCENT_ROUNDED},
          "exact": {PARTY_TOTAL_PERCENT_EXACT}
        },
        {
          "name": "VdB",
          "votes": {PARTY_TOTAL_VOTES},
          "percent": {PARTY_TOTAL_PERCENT_ROUNDED},
          "exact": {PARTY_TOTAL_PERCENT_EXACT}
        }
      ]
    },
    ...
  ]
}
```

### District by Geolocation for Election (single)
`/{electionSlug}/{latitude},{longitude}`

Searches for a district by `latitude` and `longitude` for an election, defined by `electionSlug` and returns the corresponding district results, the district's parent state results and the state's parent election results – **All-In-One**. (The results arrays format stays the same.)

**JSON format example:** `/bpw16b/48.014223,16.5558545`
```js
{
  "district": {
    "name": "Götzendorf an der Leitha",    
    "results": [ ... ]
  },
  "state": {
    "name": "Niederösterreich",
    "results": [ ... ]
  },
  "election": {
    "name": "BPW16 2. Wahlgang",
    "results": [ ... ]
  }
}
```

### District by Geolocation within State (single) 
`/{electionSlug}/{stateSlug}/{latitude},{longitude}`

Searches for a district by `latitude` and `longitude` within a state, defined by `stateSlug` and returns the corresponding results. (The results array format stays the same.)

**NOTE** If `stateSlug` is set to `results`, then the district is searched for in **all available states**.

**!!! WARNING** If `stateSlug` is set to `results` **RETURNS EMPTY ARRAY !!!**

**JSON format example:** `/bpw16b/noe/48.014223,16.5558545`
```js
{
  "name": "Götzendorf an der Leitha",
  "results": [ ... ]
}
```

# Visualizations
The following routes return **HTML** views using [D3](https://github.com/d3/d3) for visualization.

### Donut Chart
`/{electionSlug}/donut-chart`
![Donut Chart Visualization Example](https://github.com/fhstp-mfg/geowahl/blob/design/GitHub%20Wiki/donut-chart-example-01.png)

_that's all folks_