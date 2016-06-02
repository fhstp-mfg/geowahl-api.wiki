# JSON Data
The following routes return **JSON** data.

### All Elections
`/elections`

Returns all available elections, plus the associated data from the [states](https://github.com/fhstp-mfg/geowahl-web/wiki/GeoWahl-API/#states), [parties](https://github.com/fhstp-mfg/geowahl-web/wiki/GeoWahl-API/#parties) and [results](https://github.com/fhstp-mfg/geowahl-web/wiki/GeoWahl-API/#results) web services.

**Results format example:** `/elections`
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

Returns an available election for the corresponding `electionSlug`, plus the associated data from the [states](https://github.com/fhstp-mfg/geowahl-web/wiki/GeoWahl-API/#states), [parties](https://github.com/fhstp-mfg/geowahl-web/wiki/GeoWahl-API/#parties) and [results](https://github.com/fhstp-mfg/geowahl-web/wiki/GeoWahl-API/#results) web services.

**Results format example:**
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

**Results format example:** `/bpw16b/states`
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

Returns all parties for an election. Each party contains [their corresponding colors](https://github.com/fhstp-mfg/geowahl-web/wiki/Parties-Color).

**Results format example:** `/bpw16b/parties`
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

## Results
`/{electionSlug}/{stateSlug}`

Returns the total results for the provided `stateSlug`. 

**NOTE** If `stateSlug` is set to `results`, then the **total results** of **all available states** are returned.

**Results format example:** `/bpw16b/results` or `/bpw16b/w`
```js
{
  "results": [
    {
      "name": "Hofer",
      "votes": {PARTY_VOTES_INT},
      "percent": {PARTY_PERCENT_FLOAT_2_DECIMALS},
      "exact": {PARTY_PERCENT_FLOAT_ALL_DECIMALS}
    },
    {
      "name": "VdB",
      "votes": {PARTY_RESULTS},
      "percent": {PARTY_PERCENT_FLOAT_2_DECIMALS},
      "exact": {PARTY_PERCENT_FLOAT_ALL_DECIMALS}
    }
  ]
}
```

### Districts
`/{electionSlug}/{stateSlug}/districts`

Returns all districts and the corresponding results for the provided `stateSlug`.

**Results format example:** `/bpw16a/w`
```js
{
  "districts": [
    {
      "name": "Innere Stadt",
      "results": [
        { 
          "name": "Hofer", 
          "votes": {PARTY_VOTES},
          "percent": {PARTY_PERCENT_FLOAT_2_DECIMALS},
          "exact": {PARTY_PERCENT_FLOAT_ALL_DECIMALS}
        },
        { 
          "name": "VdB", 
          "votes": {PARTY_VOTES},
          "percent": {PARTY_PERCENT_FLOAT_2_DECIMALS},
          "exact": {PARTY_PERCENT_FLOAT_ALL_DECIMALS}
        }
      ]
    },
    ...
  ]
}
```

**NOTE** If `stateSlug` is set to `results`, then the **total results** of **all available states** are returned.

**Results format example:** `/bpw16b/results`
```js
{
  "districts": [
    {
      "name": "Wien",
      "results": [
        {
          "name": "Hofer",
          "votes": {PARTY_TOTAL_VOTES},
          "percent": {PARTY_TOTAL_PERCENT_FLOAT_2_DECIMALS},
          "exact": {PARTY_TOTAL_PERCENT_FLOAT_ALL_DECIMALS}
        },
        {
          "name": "VdB",
          "votes": {PARTY_TOTAL_VOTES},
          "percent": {PARTY_TOTAL_PERCENT_FLOAT_2_DECIMALS},
          "exact": {PARTY_TOTAL_PERCENT_FLOAT_ALL_DECIMALS}
        }
      ]
    },
    ...
  ]
}
```

### District (single) by State and Geolocation
`/{electionSlug}/{stateSlug}/{latitude},{longitude}`

Searches for a district by `latitude` and `longitude` within a state, defined by `stateSlug` and returns the corresponding results.

**NOTE** If `stateSlug` is set to `results`, then the district is searched for in **all available states**.

**!!! WARNING** `stateSlug` as `results` **RETURNING EMPTY ARRAY !!!**

**Results format example:** `/bpw16b/noe/48.014223,16.555854`
```js
{
  "name": "Götzendorf an der Leitha",
  "results": [
    { 
      "name": "Hofer", 
      "votes": {PARTY_VOTES},
      "percent": {PARTY_PERCENT_FLOAT_2_DECIMALS},
      "exact": {PARTY_PERCENT_FLOAT_ALL_DECIMALS}
    },
    { 
      "name": "VdB", 
      "votes": {PARTY_VOTES} ,
      "percent": {PARTY_PERCENT_FLOAT_2_DECIMALS},
      "exact": {PARTY_PERCENT_FLOAT_ALL_DECIMALS}
    }
  ]
}
```

(TODO: bpw16b/48.014223,16.5558545)

## Views
The following route(s) return a **HTML** view.

### Donut Chart

`/{electionSlug}/{stateSlug}/{districtId}/donut-chart`

**NOTE** The districtId parameter may be **an id** or `all`, which returns a visualization for **all districts**.