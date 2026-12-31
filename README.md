<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="800" alt="Shreyas Balakrishna, Melbourne. I built teams that ship faster. Now I ship faster too. A radio wave turns into a digital signal, from firmware in 2007 to agents now.">
</picture>

# Hi, I'm Shreyas

I built teams that ship faster. Now I ship faster too.

I'm a Senior Engineering Manager at PlayHQ in Melbourne, where we make software for community sport, and I still write code alongside the engineers I manage. I started out in 2007 writing firmware for handheld radios. When we started working with AI, I showed the team my failures first.

### [Visit my website: shreyas-balakrishna.vercel.app](https://shreyas-balakrishna.vercel.app)

You can [ask it anything about my work](https://shreyas-balakrishna.vercel.app/chat), read [my resume](https://shreyas-balakrishna.vercel.app/resume) or see [how it's built](https://shreyas-balakrishna.vercel.app/how-it-works). A chat box on a resume is easy. Making it admit what it doesn't know took more work.

## Seven chapters, firmware to agents

<img src="assets/career.svg" width="640" alt="Seven animated scenes played in order: handheld radios at Tait, a sleep apnoea device at Fisher &amp; Paykel Healthcare, a GPS-tracked truck at EROAD, over-the-air updates at Fisher &amp; Paykel Healthcare, cows in smart collars at Halter, a team rebuilding Perform at Culture Amp, and kids playing community sport at PlayHQ.">

| Years | Where | What I worked on | What it taught me |
| --- | --- | --- | --- |
| 2025&#8288;–&#8288;now | PlayHQ | I lead 15 engineers across 3 squads, and led about 30 through the shift to working with AI. | The hardest part wasn't the technical debt. It was the cultural debt. |
| 2022&#8288;–&#8288;25 | Culture Amp | Engineering Manager of a 12-person squad. We rebuilt the Perform product and had the first phase live in six months. | A mid who is curious and coachable will outperform a senior who stopped learning. |
| 2019&#8288;–&#8288;22 | Halter | Smart collars for cows. I was one of the first 12 or so engineers, and went from lead engineer to engineering manager as we grew from 0 to 100+ farms. | I care as much about systems of people as systems of code. |
| 2017&#8288;–&#8288;19 | Fisher & Paykel Healthcare | Principal Engineer. Safe over-the-air updates and the platform under the medical devices. | Build to make the next engineer's job faster, not only to ship the current feature. |
| 2013&#8288;–&#8288;17 | EROAD | GPS units for commercial fleets: harsh-braking and cornering detection, and an embedded database that survives power loss. Finished as Firmware Architect. | Lab testing got you so far. The edge cases only showed up in the field. |
| 2010&#8288;–&#8288;13 | Fisher & Paykel Healthcare | Firmware for sleep apnoea devices. | I wanted more building and less document writing. |
| 2007&#8288;–&#8288;10 | Tait Communications | Firmware for handheld radios, digital and analogue. | Curiosity about how software meets physical reality shaped everything after. |

Halter was the best job of my career to date. I joined to build smart collars for cows, ended up leading the team, and learnt more in those three years than anywhere else.

## What changed at PlayHQ

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/week-dark.svg">
  <img src="assets/week-light.svg" width="800" alt="One working week at PlayHQ drawn as dots. Deploys went from 1 a week to 10 to 20 a day. Pull requests per engineer went from 1 a day to 4 to 5 a day.">
</picture>

We went from weekly releases to 10–20 deploys a day, and from 1 PR per engineer a day to 4–5. A bug fix that took a full day now takes under an hour. PR volume measures activity, not code quality. Test coverage of our critical journeys went from near zero to about 90%.

## What worked for teams still works

**The 1:1 is theirs.** The report brings the agenda, not me. By the time a problem surfaces in a team meeting, it's usually been live in the 1:1 for a while.

**Rules run as checks.** Every convention I've written and not wired to a check has decayed, so I stopped writing conventions and started shipping checks. One that fires on correct code gets deleted, because the first false positive is when people learn there's a bypass flag.

**Tests have to tell the truth.** You can ignore a flaky test, but one that lies to you is dangerous. I moved 130+ integration tests onto a database each before adding a single new one. Coverage didn't move that month, but a red test meant something again.

**Small batches, a human reviews.** Agents work overnight and engineers come in to review PRs in the morning. Agent output goes through the same review gate my own code does, because the alternative is trusting a diff I didn't read.

## Where I was wrong

I used to make small teams swarm on one or two initiatives at a time. Agents changed my mind, because one engineer working with them can now carry an initiative. I default to one engineer each, two at most, and weekly demos keep everyone in sync.

I also take on too much. Someone on my team at Halter told me so at a live 360 feedback dinner and I'd missed it completely, so now I ask for that feedback early and often.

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

*Working Effectively with Legacy Code* and *Thanks for the Feedback* are two of the books that changed how I work. The full shelf is in [my library](https://shreyas-balakrishna.vercel.app/library), and my [notes on *99 Bottles of OOP*](https://shreyasbharath.github.io/jekyll/99-bottles-of-oop/) are still up from 2019.
