# Hi, I'm Shreyas

I'm a Senior Engineering Manager at PlayHQ in Melbourne, and I still write code alongside the engineers I manage. PlayHQ makes software for community sport: registration, competition management and participant engagement. I started out in 2007 writing firmware for handheld radios, and lately I've led about 30 engineers through the shift to working with AI.

### [Visit my website: shreyas-balakrishna.vercel.app](https://shreyas-balakrishna.vercel.app)

You can [ask it about my work](https://shreyas-balakrishna.vercel.app/chat) or go straight to [my resume](https://shreyas-balakrishna.vercel.app/resume). I designed and built the chatbot, and the hard part was getting it to admit what it doesn't know. [How it's built](https://shreyas-balakrishna.vercel.app/how-it-works) covers the retrieval, the evals and the checks that run on every push.

## From firmware to agents

| Years | Where | What I worked on |
| --- | --- | --- |
| 2025 to now | PlayHQ | I lead 15 engineers across 3 squads. We went from weekly releases to 10–20 deploys a day. |
| 2022–25 | Culture Amp | Engineering Manager of a 12-person squad rebuilding the Perform product. The first phase was live in six months. |
| 2019–22 | Halter | Smart collars for cows. I was one of the first 12 or so engineers, joined as a lead and became an engineering manager as we grew from zero to 100+ farms. |
| 2017–19 | Fisher & Paykel Healthcare | Principal Engineer on the medical device platform, including safe over-the-air updates. |
| 2013–17 | EROAD | GPS units for commercial fleets. I worked on harsh-braking and cornering detection, and an embedded database that survives power loss. Finished as Firmware Architect. |
| 2010–13 | Fisher & Paykel Healthcare | Firmware for sleep apnoea devices. |
| 2007–10 | Tait Communications | Firmware for handheld radios. |

Halter was the best job of my career to date. It's where I found out I care as much about systems of people as systems of code.

## How I think about engineering

**Rules belong in checks.** Every convention I've written and not wired to a check has decayed, so I stopped writing conventions and started shipping checks. If one fires on correct code I delete it, because the first false positive is when people learn there's a bypass flag.

**Tests have to tell the truth.** You can ignore a flaky test, but one that lies to you is dangerous. I moved 130+ integration tests onto a database each before adding a single new one. Coverage didn't move that month, but a red test meant something again.

**Working with agents is a higher bar.** The spec has to be exact and the checks have to catch what nobody typed. Agent output goes through the same review gate as my own code, because the alternative is trusting a diff I didn't read.

**Moving a team to AI is a people change.** It changed how engineers saw their own job, so I went first and shared my failures before asking anyone else to.

I've changed my mind along the way too. I used to have small teams swarm on one or two initiatives. Now that one engineer with agents can carry an initiative, I default to one each, two at most, with weekly demos to keep everyone in sync.

## Public code

Most of what I write now is in private repos, so what you'll find here leans towards my C++ years.

- **[cpp-dependency-graph](https://github.com/shreyasbharath/cpp-dependency-graph)** is a Ruby gem that draws the component and include dependencies of a C/C++ codebase, cycles included. I wrote it because other languages had good tools for this and C/C++ didn't. The last release was in 2020.
- **[conan-package-binary-example](https://github.com/shreyasbharath/conan-package-binary-example)** shows how to package pre-built C/C++ binaries with Conan when your existing build already produces them. I also [added it to the Conan docs](https://github.com/conan-io/docs/pull/251).
- **[fast-fs](https://github.com/shreyasbharath/fast-fs)** is an in-memory file system that speeds up C/C++ unit tests that lean on the disk.
- **[cpp-strong-types](https://github.com/shreyasbharath/cpp-strong-types)** is where I experimented with strong types in C++17 and C++20.

I've also sent fixes upstream to C and C++ tools: an [integer underflow in the Unity test framework](https://github.com/ThrowTheSwitch/Unity/pull/312) that Clang's sanitiser caught, a [plugin-loading race in CMock](https://github.com/ThrowTheSwitch/CMock/pull/120), and a [number-printing bug in nanoprintf](https://github.com/charlesnicholson/nanoprintf/pull/77).

My toolkit now is TypeScript, Go, Python and C++, with Neo4j, MongoDB, DynamoDB or PostgreSQL for data and Terraform on AWS.

## Away from the keyboard

I'm a proud father and a cricket fanatic. Mistype a page on my website and a ball knocks the middle stump out of the ground.

My bookshelf is mostly code and people. *Working Effectively with Legacy Code* and *Thanks for the Feedback* are two of the books that changed how I work, and the full shelf is in [my library](https://shreyas-balakrishna.vercel.app/library).
