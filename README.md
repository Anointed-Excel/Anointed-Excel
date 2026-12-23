# Anointed Olu-Sunmboye

**Backend-heavy Full-Stack Engineer** · Lagos, Nigeria

I build systems where being wrong costs money: payouts, anti-fraud, real-time bidding,
currency exchange. Shipping production software since 2021, including platforms taken over
mid-flight that could not be allowed to go down while I changed them.

Founder and CTO of **Ternary Technologies**, teaching children aged 6 to 18 to build with
technology rather than only consume it.

---

### Decisions I would defend in any room

**The AI reports. The server decides.**
On a rewards platform where real money paid out against proof that a real action happened,
a vision model scored each submission. It never got the final word. The server held the
hard rules and rejected on them regardless of how confidently the model had approved.
That split shipped after watching the model read a value correctly, judge it out of range,
and approve anyway. Everything went in behind feature flags, in phases, because the one
rule on a live platform is that nobody loses access while you are making it harder to
cheat.

**A check-then-insert is not a lock.**
Two concurrent requests both pass the check before either writes, and the merchant gets
paid twice. The lock has to live in the one place that can actually serialise writes,
which is a unique index in the database. I learned this the way most people do, from a
ledger that did not balance, and I have written it down twice since: once as a reusable
package, once as a service that proves it with a twenty-way race.

**A certificate nobody can check is just a nicely designed PDF.**
An LMS issuing credentials got a public verification endpoint that takes no authentication
at all. Anyone holding a credential ID can verify it in a second, without an account.
Built on a 61-model relational schema.

**Route AI spend by what the decision is worth.**
An HR platform runs two models rather than one: the cheap one for high-frequency chat and
job descriptions, the expensive one for resume screening and performance reviews, where a
wrong answer costs a person a job. Every AI route fails open. No key, no crash, the
product keeps working and only the AI stops.

**Assume a provider will have a bad afternoon.**
Fish identification from a photo runs a three-provider fallback chain, because an app that
dies when one vendor goes down is not a product.

**Put the clock on the server.**
In live auction rooms, a bid placed at the final second has to resolve identically for
every person watching, which it cannot do if the countdown lives in ten different
browsers. Kept alive on a free tier by a 22-line cron job, the smallest and most
load-bearing file in the repository.

---

### Selected work

| Project | Stack | What it is |
|---|---|---|
| [nestjs-payouts](https://github.com/Anointed-Excel/nestjs-payouts) | NestJS · Mongoose · MongoDB | Payouts that cannot pay twice. A twenty-way race, run with and without the unique index, shows 14 rows against 1 |
| [idempotency-kit](https://github.com/Anointed-Excel/idempotency-kit) | TypeScript · Redis · Postgres | Idempotency keys for Node HTTP APIs. Stops a retried request charging twice. Zero runtime dependencies |
| [AquaLens](https://github.com/Anointed-Excel/Aqua-Lens) | React Native · Flask · PostgreSQL · Vision AI | Fish identification from a photo. Three-provider fallback, 25 structured fields |
| [Birdhouse HRM](https://github.com/Anointed-Excel/Birdhouse-HRM-SaaS-Case-Study) | Express · TypeScript · PostgreSQL · OpenAI | AI HR platform. Resume screening, ATS, performance reviews |
| Ternary Platform *(private)* | Node · TypeScript · MongoDB · React · Docker | EdTech for children. Student app, parent and school dashboard, staff portal, API |
| Rewards platform *(private, client)* | Express · TypeScript · MongoDB · Redis · Socket.IO · React Native | Payouts against AI-verified proof, with anti-fraud |
| CarHub Auction *(private, client)* | React · Node · MongoDB · Socket.IO · Paystack | Real-time bidding, live WebSocket rooms, server-synced countdowns |

---

### Stack

TypeScript · Node.js · Express · NestJS · React · React Native · PostgreSQL · MongoDB ·
Redis · Socket.IO · Prisma · Docker · Flutter · Python

---

Led a four-engineer team while keeping the IC seat. Delivered a real-time auction frontend
in four weeks against a two-month deadline.

**Open to senior backend and full-stack roles.** Remote, Lagos, or relocation.
[Email](mailto:anointedexcel59@gmail.com) · [LinkedIn](https://linkedin.com/in/anointed-olu-sunmboye)
