# Result from search_bug.js
Document B
departures: [
    {
        tripId: 'LAB05-T-B1',
        departureUtc: ISODate('2026-10-02T05:55:00.000Z'),
        arrivalUtc: ISODate('2026-10-02T06:15:00.000Z'),
        availableSeats: 10,
        status: 'Scheduled'
    },
    {
        tripId: 'LAB05-T-B2',
        departureUtc: ISODate('2026-10-02T06:15:00.000Z'),
        arrivalUtc: ISODate('2026-10-02T06:35:00.000Z'),
        availableSeats: 10,
        status: 'Cancelled'
    }
]

# Explaniation
The important observation is that MongoDB evaluated the two conditions independently. The first condition matched departure B1, while the second matched departure B2.
Using $elemMatch ensures that both conditions must be satisfied by the same departure object. This prevents Document B from incorrectly matching the search.
