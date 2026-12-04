## search.js test results

[
  {
    cityId: 'CPH',
    routeId: 'LINE-M2',
    fromStopId: 'STOP-NORREPORT',
    toStopId: 'STOP-AIRPORT',
    price: Decimal128('36.00'),
    currency: 'DKK',
    tripId: 'LAB05-T-OK',
    departureUtc: ISODate('2026-10-02T06:20:00.000Z'),
    arrivalUtc: ISODate('2026-10-02T06:40:00.000Z'),
    availableSeats: 10
  }
]
PASS: Nørreport to Airport, 06:00-07:00 | Actual: ["LAB05-T-OK"]
PASS: End at 06:20 (exclusive) | Actual: []
PASS: Start at 06:20 (inclusive) | Actual: ["LAB05-T-OK"]
PASS: Airport to Nørreport | Actual: ["LAB05-T-E"]
PASS: Same search on 3 October | Actual: ["LAB05-T-F"]
PASS: Destination does not exist | Actual: []


## search_alternative.js test results

[
  {
    cityId: 'CPH',
    routeId: 'LINE-M2',
    fromStopId: 'STOP-NORREPORT',
    toStopId: 'STOP-AIRPORT',
    tripId: 'LAB05-T-OK',
    departureUtc: ISODate('2026-10-02T06:20:00.000Z'),
    arrivalUtc: ISODate('2026-10-02T06:40:00.000Z'),
    availableSeats: 10,
    price: Decimal128('36.00'),
    currency: 'DKK'
  }
]
PASS: Nørreport to Airport, 06:00-07:00 | Actual: ["LAB05-T-OK"]
PASS: End at 06:20 (exclusive) | Actual: []
PASS: Start at 06:20 (inclusive) | Actual: ["LAB05-T-OK"]
PASS: Airport to Nørreport | Actual: ["LAB05-T-E"]
PASS: Same search on 3 October | Actual: ["LAB05-T-F"]
PASS: Destination does not exist | Actual: []


# Comparison between the two models

For this comparison i would probably go with the alternative 'journer_search_by_trip' as the model makes searching and updating individual departures simpler.

Instead of multiple departures are stored inside each document, i would have one departure per document.
There is no need for $unwind, since each document represent one departure.

The disadvantage is that journey information, such as route, stops and price, is duplicated across more documents. When a trip changes, every relevant copy still needs to be updated.