## Data
The following routes return **JSON** data.

### Elections

`/getElections`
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

`/:electionId/getStates`
```js
[
  {
    "id": 1,
    "name": "Wien"
  },
  ...
]
```

### Districts

`/:electionId/:stateId/getDistricts`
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

`/:electionId/:stateId/:districtId`

**NOTE** `:districtId` may be `alle` or an id. `alle` returns data for all districts.
```js
[
  {
    "BZ": "{DISTRICT:String}",
    "{PARTY_NAME:String}": {VOTE_COUNT:Integer},
    ...
  },
  ...
]
```

## Views
The following route(s) return a **HTML** view.

### Bar Chart

`/:electionId/:stateId/:districtId/bar-chart`

**NOTE** `:districtId` may be `alle` or an id. `alle` returns a visualization for all districts.