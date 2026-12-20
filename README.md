# Salman Houssein

I study software engineering at the University of Ottawa. I’m looking for a **backend or full-stack co-op from May to August 2027**.

[Connect with me on LinkedIn](https://www.linkedin.com/in/salman-houssein-89ab7344b/)

## Projects I’m planning

I’m interested in two ways a web app can fail. It can accept two incompatible requests, or it can stop answering altogether. I plan to explore both with TypeScript, Node.js and PostgreSQL.

### Guichet · School appointment booking

Two parents open the same calendar and choose the same appointment. Even if both see an available slot, only one should receive a confirmation.

For this bilingual school booking site, I plan to enforce that rule in PostgreSQL. The key is to prevent overlapping appointments **for the same staff member** while allowing different staff members to meet families at the same time.

### Vigie · Uptime monitoring

A single timeout doesn’t always mean a site is down. I plan to monitor Guichet once a minute and test a rule that opens an incident after three consecutive failures.

| Check sequence | Expected result |
| --- | --- |
| Two failures, then a success | No alert |
| Three failures | Open one incident |
| Another failure during the same incident | No duplicate alert |
| First success after the incident | Send one recovery notice |
