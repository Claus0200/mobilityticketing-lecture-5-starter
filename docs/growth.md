## 100

{
  acknowledged: true,
  insertedId: 'LAB05:GROWTH'
}
[
  {
    bytes: 12307,
    departures: 100
  }
]

## 1000

{
  acknowledged: true,
  insertedId: 'LAB05:GROWTH'
}
[
  {
    bytes: 123007,
    departures: 1000
  }
]


## Decide how you would limit the growth
To prevent documents from growing indefinitely, I would split journey documents by service date or use a limited time window of departures.

Another idea could be that older departures could be archived or stored separately.