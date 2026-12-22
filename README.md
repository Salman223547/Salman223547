# Salman Houssein

I’m a University of Ottawa student looking for a **backend or full-stack co-op from May to August 2027**. I speak English and French. [Let’s connect on LinkedIn](https://www.linkedin.com/in/salman-houssein-89ab7344b/).

## Two projects, one school

[**Guichet**](https://github.com/Salman223547/guichet) handles appointment bookings for a fictional school. [**Vigie**](https://github.com/Salman223547/vigie) watches Guichet and shows when the service needs attention. Both run locally with Node.js 24 and embedded PostgreSQL.

| Question | What the local tests showed |
| --- | --- |
| What if two families book the same time? | Of 32 simultaneous requests for one slot, one succeeded and 31 returned HTTP 409. |
| What happens when Ottawa changes clocks? | Guichet checked the UTC conversions across both 2027 transitions. |
| Does a brief outage trigger an alert? | Vigie waits for three consecutive failures. Five simulated outages produced five incidents and five recoveries, without duplicate alerts. |

Start with the [booking tests](https://github.com/Salman223547/guichet/blob/main/test.ts) or the [outage drills](https://github.com/Salman223547/vigie/blob/main/test.ts). The repositories include local setup instructions and eight tests each.

## What I’m learning

My coursework includes Python, discrete structures and digital systems. My web projects use TypeScript, React, Next.js, Fastify and SQL. I’m especially interested in the connections between database rules, API behaviour and the experience of the person using an app.

## Beyond the code

I captained my high school basketball team at De La Salle and helped organize community events in Ottawa. I also love soccer. One sports software problem I’d like to explore is how to correct a live score when a goal is overturned or a three-pointer becomes a two.
