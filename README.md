# Hey, I'm Kodel.

**Software developer · Roblox scripter · [Core Dev Group](https://core-dev-group.my.id/)**

I build web applications, APIs, and game systems. I'm particularly interested in how software behaves after it ships: server-side validation, game economy balance, and tools that make development easier to test.

[Studio](https://core-dev-group.my.id/) · [Portfolio](https://kodelz.vercel.app/) · [Balans](https://balans.my.id/)

## Featured open-source project

### [Balans](https://github.com/kodel-dev/balans)

A TypeScript DSL for modeling and stress-testing game economies before they reach players. Define resources, income, expenses, and constraints in `.econ` files, then run repeatable simulations with a fixed seed.

```econ
resource gold = 100 min 0
faucet daily_sales: +30 gold every 1 day
sink daily_rent: -20 gold every 1 day

simulate 30 days runs 100 seed 42
assert gold.bankrupt_rate <= 0.05
```

[Try the playground](https://balans.my.id/) · [Source and examples](https://github.com/kodel-dev/balans) · [Language specification](https://github.com/kodel-dev/balans/blob/main/SPEC.md)

## Projects from Core Dev Group

| Project | What it does |
| :--- | :--- |
| [LogiKode](https://logi-kode.vercel.app/) | Interactive coding and IT fundamentals for Indonesian learners. |
| [Global EV Specs API](https://ev-specs.vercel.app/) | REST API for electric vehicle specifications and comparisons. |
| [CoreLab](https://core-dev-lab.vercel.app/) | Browser-based practice for Linux, SQL, DevOps, and security. |
| [CorePOS](https://core-dev-pos.vercel.app/) | Point-of-sale application for food and beverage businesses. |

## What I work with

- **Web:** TypeScript, React, Next.js, Node.js, FastAPI
- **Data:** PostgreSQL, Prisma, Redis
- **Games:** Roblox Studio, Luau, Rojo; gameplay scripting, UI logic, and client/server architecture
- **Workflow:** Git, GitHub, Linux, automated tests

Currently building game systems and working on Balans alongside web and API development.

---

Interested in collaborating? [Core Dev Group](https://core-dev-group.my.id/) · [Personal portfolio](https://kodelz.vercel.app/)
