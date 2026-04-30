<div align="center">

# `munesoft`

### *I ship npm packages the way other people ship tweets.*

```ts
while (coffee.length > 0) {
  await ship(new Package({ deps: 0, vibes: Infinity }));
}
```

[![npm](https://img.shields.io/badge/npm-%40munesoft-CB3837?style=for-the-badge&logo=npm&logoColor=white)](https://www.npmjs.com/~erickjongo)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)

</div>

---

## 🦴 The Manifesto

I write tiny, mean, dependency-free TypeScript libraries. The kind that do one thing, do it fast, and then get out of your `package.json` without setting it on fire.

**The rules:**

- 🚫 **Zero dependencies.** If I can't write it myself, you probably don't need it.
- ⚡ **Fast by default.** Pooled buffers, precomputed lookup tables, no apologies.
- 🧪 **Tests or it didn't happen.** A million-ID collision test is just a Tuesday.
- 📦 **Tree-shakeable, browser-friendly, type-safe.** Pick all three. They're free.
- 💅 **READMEs that don't read like furniture instructions.**

---

## 📦 The Arsenal — `@munesoft/*`

A growing collection of small, sharp tools. Each one replaces a bloated dependency you're embarrassed to be using.

### 🪪 Identity & Data
| Package | What it does | Replaces |
|---|---|---|
| [`idx`](https://www.npmjs.com/package/@munesoft/idx) | Random, sortable, and human-readable IDs | `nanoid`, `uuid`, `ulid` |
| [`isx`](https://www.npmjs.com/package/@munesoft/isx) | Unified type-checking & validation | a hundred `is-*` packages |
| [`validatex`](https://www.npmjs.com/package/@munesoft/validatex) | Schema validation that doesn't hate you | half of `zod`'s feature set |
| [`objx`](https://www.npmjs.com/package/@munesoft/objx) | Safe `get` / `set` / deep merge | `lodash.get`, `lodash.set` |

### 🖥️ CLI Toolkit
| Package | What it does | Replaces |
|---|---|---|
| [`argx`](https://www.npmjs.com/package/@munesoft/argx) | Turn any function into a CLI | `yargs`, `commander` |
| [`clix`](https://www.npmjs.com/package/@munesoft/clix) | Turn any script into a CLI | the part of your brain that writes argv parsers |
| [`flagx`](https://www.npmjs.com/package/@munesoft/flagx) | Tiny flag parser with superpowers | `has-flag`, `minimist` |
| [`cli-ui`](https://www.npmjs.com/package/@munesoft/cli-ui) | Spinners, progress bars, task displays | `ora`, `listr` |
| [`ansix`](https://www.npmjs.com/package/@munesoft/ansix) | Modern ANSI & terminal toolkit | `chalk`, `kleur`, `picocolors` |

### 🛠️ Runtime & Infra
| Package | What it does | Replaces |
|---|---|---|
| [`envx`](https://www.npmjs.com/package/@munesoft/envx) | One-line `.env` loader & validator | `dotenv` + your custom wrapper |
| [`logx`](https://www.npmjs.com/package/@munesoft/logx) | Tiny zero-config structured logger | `winston`, `pino`, `console.log` |
| [`securex`](https://www.npmjs.com/package/@munesoft/securex) | Self-configuring security middleware | `helmet` + 4 other packages |
| [`asyncx`](https://www.npmjs.com/package/@munesoft/asyncx) | Retries, timeouts, caching, circuit breakers | `p-retry`, `p-timeout`, `p-queue`, etc. |
| [`agent`](https://www.npmjs.com/package/@munesoft/agent) | Build reliable AI agents in minutes | rolling your own at 3am |

> *More on the way. The `x` is for "extreme." Or "ex-dependency." Or "Xerxes." Pick whichever helps you sleep.*

---

## 🧠 What I Believe

> **Small libraries are a feature, not a limitation.**

Every megabyte of `node_modules` is a megabyte someone has to download, audit, and trust. I'd rather write 200 lines of clean code than pull in 14 transitive dependencies that someone abandoned in 2019.

> **TypeScript is the floor, not the ceiling.**

Types aren't documentation — they're a contract. Every package ships with hand-written `.d.ts` files. No `any` smuggled in. No `@ts-ignore` hiding bodies.

> **Performance is a UX feature.**

Pooled crypto buffers. Precomputed lookup tables. Lazy initialization. The fast path is the only path.

---

## 📈 Stats That Aren't a Joke

```
                    ╭─────────────────────────────────╮
                    │  Packages published:    16+      │
                    │  Total dependencies:    0        │
                    │  Tests written:         lots     │
                    │  TypeScript ratio:      100%     │
                    │  Vibes:                 immaculate│
                    ╰─────────────────────────────────╯
```

---

## 🤝 Found a bug?

Open an issue. Send a PR. Yell into the void. I read all of them.

If a package made your day a little better, ⭐ it. If it didn't, tell me why so I can fix it.

---

<div align="center">

**Built in TypeScript. Published with caffeine. Maintained out of spite for `node_modules` bloat.**

`npm i @munesoft/<your-curiosity>`

</div>
