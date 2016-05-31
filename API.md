## Data
The following routes return **JSON** data.

### Elections

**NOTE** Returns all available elections for a list view.

`/elections`
```js
[
  {
    "id": 1,
    "slug": "gemeinderatswahlen"
    "name": "Gemeinderatswahlen"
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
    "id": 1,
    "name": "1. Bezirk"
  },
  ...
]
```

### District

`/{electionSlug}/{stateSlug}/{districtId}`

**NOTE** The districtId parameter may be _an id_ or `all`, which returns a visualization for _all_ districts.
```js
[
  {
    "name": "{DISTRICT_NAME}",
    "results": [
      {
        "name": "{PARTY_NAME}",
        "votes": {VOTE_COUNT}, 
        "percent": "{PERCENTAGE}", 
        "rgba": {
          "r": {RED},
          "g": {GREEN},
          "b": {BLUE},
          "a": {ALPHA}
        },
        "hex": "{HEX_CODE}"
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