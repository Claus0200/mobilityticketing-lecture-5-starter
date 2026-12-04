# MobilityTicketing: Lecture 5 starter

## Work and evidence

### Lecture 5
Lecture 5 repository [link](https://github.com/Claus0200/mobilityticketing-lecture-5-starter)

Journey-search document model and queries [link](https://github.com/Claus0200/mobilityticketing-lecture-5-starter/tree/main/database/mongodb/lecture05)

Evidence [link](https://github.com/Claus0200/mobilityticketing-lecture-5-starter/tree/main/docs)

### Lecture 6
Lecture 6 repository [link](https://github.com/Claus0200/mobilityticketing-lecture-6-starter)

Evidence [link](https://github.com/Claus0200/mobilityticketing-lecture-6-starter/tree/main/docs)

### Lecture 7
Lecture 7 repository [link](https://github.com/Claus0200/mobilityticketing-lecture-7-starter)

Evidence [link](https://github.com/Claus0200/mobilityticketing-lecture-7-starter/tree/main/docs)

### Lecture 8
Lecture 8 repository [link](https://github.com/Claus0200/mobilityticketing-lecture-8-starter)

Evidence [link](https://github.com/Claus0200/mobilityticketing-lecture-8-starter/tree/main/docs)

### Lecture 9
Lecture 9 repository [link](https://github.com/Claus0200/mobilityticketing-lecture-9-starter)

Evidence [link](https://github.com/Claus0200/mobilityticketing-lecture-9-starter/tree/main/docs)


## Two decisions worth discussing

### Decision 1

### Decision 2

### One limitation or open question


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
