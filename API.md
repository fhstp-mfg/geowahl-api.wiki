## Data
The following routes return **JSON** data.

### Elections

`/elections`
```js
[
  {
    "id": 1,
    "name": "Gemeinderatswahlen"
  },
  ...
]
```

### States

`/:electionId/states`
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

`/:electionId/:stateSlug/districts`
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

`/:electionId/:stateSlug/:districtId`

**NOTE** `:districtId` may be `alle` or an id. `alle` returns data for all districts.
```js
[
  {
    "BZ": "{DISTRICT_NAME}",
    "{PARTY_NAME}": {VOTE_COUNT},
    ...
  },
  ...
]
```

## Views
The following route(s) return a **HTML** view.

### Bar Chart

`/:electionId/:stateId/:districtId/bar-chart`

**NOTE** `:districtId` may be `alle` or an id. `alle` returns visualization for all districts.