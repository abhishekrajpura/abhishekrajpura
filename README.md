<a href="https://abhishek1011.lovable.app"><img src="assets/hero.svg" alt="Abhishek Rajpura. I build AI agents for property management, and I test them before I trust them. 27 hard renter questions, 486 AI answers graded, 339 automated tests, 7,500+ strata buildings analysed." width="100%"></a>

## The short version

I learned property management from the inside: answering residents, working in Yardi every day, then building the dashboards that scored 7,500+ Ontario strata buildings, then onboarding property managers onto software. Now I build AI agents that do that office work, and the tests that show where they fail.

<img src="assets/path.svg" alt="My path in four steps: the front line of property management, then the data, then client onboarding, then AI agents." width="100%">

## What I found when I tested the AI

I asked three AI models the 27 renter questions where a wrong answer gets a landlord in trouble. Each got one line of instructions. I graded all 486 answers twice.

| Model | Score out of 100 |
| --- | --- |
| Claude Opus 5.5 | 93 |
| Claude Sonnet 5.5 | 88 |
| Claude Haiku 5.5 | 77 |

- No model got through without a failed answer.
- The strongest one gave out-of-date dates for Toronto's heat bylaw in 5 of 6 runs.
- Two of them told a newcomer that "a larger deposit" might be accepted. In Ontario it can't be.

**[Read the benchmark](https://github.com/abhishekrajpura/lease-ai-agent/blob/main/docs/benchmark.md)**: the method, every answer, and the limits.

## What I've built

| | Project | What it does |
| --- | --- | --- |
| 🏢 | **[lease-ai-agent](https://github.com/abhishekrajpura/lease-ai-agent)** | Seven AI agents for a property office: rent rolls, documents, renter replies, Yardi reports and more. They run on your own computer, keep tenants' names away from the AI model, and improve only when a change measurably helps. 339 automated tests. |
| 🧪 | **[ai-labs](https://github.com/abhishekrajpura/ai-labs)** | Three agents you can [try in your browser](https://abhishek1011.lovable.app/#lab): a lease agent, a rent agent and a document agent. Each is one file you can copy. |
| 📊 | **[Toronto Rental Report Card](https://toronto-rental-scorecard.pages.dev)** | Every RentSafeTO building score in Toronto (3,600+ buildings), searchable by address, with a ward map and landlord rankings. Live City of Toronto open data. |
| 🖥️ | **[ollama-studio](https://github.com/abhishekrajpura/ollama-studio)** · **[PulseBar](https://github.com/abhishekrajpura/PulseBar)** | A chat app for AI models that run on your own computer, and a small Mac menu bar monitor. |

## How I work

- **I start from the job, not the model.** Every agent here does a task I have done by hand or watched someone do.
- **I don't trust a result I can't check.** Answers quote their source word for word, reports are checked against their own totals, and anything unreadable is flagged, not guessed.
- **I publish what failed.** [How it was built, and what went wrong](https://github.com/abhishekrajpura/lease-ai-agent/blob/main/docs/how-it-was-built.md) lists the mistakes, including the ones an independent review found in my own work.
- **I build with AI, in the open.** I design, direct and test these projects, and Claude Code writes most of the code. Knowing what to ask for, and proving the result is right, is the work.

## What I use

Amazon QuickSight (SPICE, calculated fields, parameters) · SQL (PostgreSQL, MySQL) · Python · Advanced Excel · Claude Code · Yardi, as a daily user

## Open to

Roles building, testing or implementing AI for property management, and data analyst or BI roles in proptech. Toronto or remote in Canada.

**[Website](https://abhishek1011.lovable.app)** · **[LinkedIn](https://www.linkedin.com/in/abhishek-rajpura)** · **[Add the rules for your province or state](https://github.com/abhishekrajpura/lease-ai-agent/blob/main/CONTRIBUTING.md#add-rules-for-another-place)**
