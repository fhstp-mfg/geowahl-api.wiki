## Data
The following routes return **JSON** data.

### Elections

Returns all available elections for a list view.

`/elections`

**Format:**
```js
[
  {
    "id": 1,
    "slug": "bpw16a"
    "name": "BPW16 1. Wahlgang",
    
    "parties" : [
      {
        "name": "{PARTY_NAME}",
        "rgba": { 
          "r": {RED_VALUE}, 
          "g": {GREEN_VALUE}, 
          "b": {BLUE_VALUE}, 
          "a": {ALPHA_VALUE} 
        },
        "hex": "#{HEX_VALUE}"
      },
      ...
  },
  ...
]
```

### States

`/{electionSlug}/states`
```js
[
  {
    "id": 1,
    "slug": "wien",
    "name": "Wien"
  },
  ...
]
```

### Districts

`/{electionSlug}/{stateSlug}/districts`
```js
[
  {
    "id": "all",
    "slug": "all"
    "name": "Alle Bundesländer"
  },
  {
    "id": 1,
    "slug": "w"
    "name": "Wien"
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