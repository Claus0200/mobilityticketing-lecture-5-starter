# MobilityTicketing: Lecture 5 starter

## Work and evidence

### Lecture 5
Lecture 5 repository [link](https://github.com/Claus0200/mobilityticketing-lecture-5-starter)

Journey-search document model and queries [link](https://github.com/Claus0200/mobilityticketing-lecture-5-starter/tree/main/database/mongodb/lecture05)

Evidence [link](https://github.com/Claus0200/mobilityticketing-lecture-5-starter/tree/main/docs)

### Lecture 6 - link(https://github.com/Claus0200/mobilityticketing-lecture-6-starter)
Lecture 6 repository [link](https://github.com/Claus0200/mobilityticketing-lecture-6-starter)

Redis cache implementation [link](https://github.com/Claus0200/mobilityticketing-lecture-6-starter/tree/main/database/redis/lecture06/CacheLab)

Evidence [link](https://github.com/Claus0200/mobilityticketing-lecture-6-starter/tree/main/docs/lecture6)

### Lecture 7
Lecture 7 repository [link](https://github.com/Claus0200/mobilityticketing-lecture-7-starter)

Implementation [link](https://github.com/Claus0200/mobilityticketing-lecture-7-starter/tree/main/src/MobilityTicketing.Lecture07)

Design [link](https://github.com/Claus0200/mobilityticketing-lecture-7-starter/blob/main/docs/design.md)

Evidence [link](https://github.com/Claus0200/mobilityticketing-lecture-7-starter/tree/main/docs)

### Lecture 8
Lecture 8 repository [link](https://github.com/Claus0200/mobilityticketing-lecture-8-starter)

Candidate.sql [link](https://github.com/Claus0200/mobilityticketing-lecture-8-starter/blob/main/queries/candidate.sql)
Indexes.sql [link](https://github.com/Claus0200/mobilityticketing-lecture-8-starter/blob/main/queries/indexes.sql)

Evidence [link](https://github.com/Claus0200/mobilityticketing-lecture-8-starter/blob/main/docs/evidence.md)

### Lecture 9
Lecture 9 repository [link](https://github.com/Claus0200/mobilityticketing-lecture-9-starter)

Different variants [link](https://github.com/Claus0200/mobilityticketing-lecture-9-starter/tree/main/sql/variants)
Book.sql [link](https://github.com/Claus0200/mobilityticketing-lecture-9-starter/blob/main/sql/book.sql)

Evidence [link](https://github.com/Claus0200/mobilityticketing-lecture-9-starter/tree/main/docs)


## Two decisions worth discussing

### Decision 1 Indexing and query performance - Lecture 8

I chose to use indexes to improve query performance for frequently executed queries, such as searching for departures and retrieving ticket validation history. However, indexes also introduce additional storage requirements and make INSERT, UPDATE and DELETE operations more expensive. Therefore, indexes should be selected based on actual query patterns and execution plans rather than added everywhere. Evidence(https://github.com/Claus0200/mobilityticketing-lecture-8-starter/blob/main/docs/evidence.md)

### Decision 2 Cache invalidation and data consistency - Lecture 6

I chose to invalidate the cached departure search results when a trip is cancelled in MongoDB. This ensures that users do not continue seeing cancelled departures from outdated cached data. I tested this by cancelling the LAB05-T-OK departure and comparing the cached and uncached search results. I found that deleting the relevant cache key forced the next search to retrieve the updated data from MongoDB.

The trade-off is that cache invalidation introduces additional complexity. If the cache is not invalidated correctly, users may receive stale information. Evidence (https://github.com/Claus0200/mobilityticketing-lecture-6-starter/blob/main/database/redis/lecture06/CacheLab/CachedJourneySearch.cs)

### One limitation or open question - Lecture 6

One limitation of using Redis caching is that cached data can become outdated when the underlying MongoDB data changes. Although cache invalidation and TTL reduce this problem, there can still be a short period where users receive stale information. An open question is how to guarantee that important changes, such as trip cancellations, are reflected immediately across all cached results without significantly reducing the performance benefits of caching.

# Setup for lecture 5

Add MongoDB support for journey search. You need Docker Desktop with Compose. Start both databases from this directory:

```bash
docker compose up -d
docker compose ps
```

PostgreSQL is available at `localhost:5432` (database, user, and password: `mobility`). MongoDB is available at `localhost:27017`. MongoDB setup and query templates are in `database/mongodb/lecture05/`.

Stop the databases:

```bash
docker compose down
```
