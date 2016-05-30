## Data
The following routes return **JSON** data.

**Elections**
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

**States**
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

**Districts**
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

**District**
`/:electionId/:stateId/:districtId`
```js
[
  {
    "BZ": "{DISTRICT}",
    "{PARTY_NAME}": {VOTE_COUNT},
    ...
  },
  ...
]
```

## Views
The following route(s) return a **HTML** view.

**Bar Chart**
`/:electionId/:stateId/:districtId/bar-chart`