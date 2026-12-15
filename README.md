# Building a sales organization that learns

A memo and two working prototypes submitted for the **Head of Enablement Experience & Innovation** role at Anthropic, December 2026 — by [Ryan Hastings](https://www.linkedin.com/in/ryanhast/).

The thesis: if you were building an enablement org today, you'd spend less of its time producing content and more of it designing experiences that help sellers in the moments they need it — and that feed back into what Anthropic builds next.

![Landing page — Building a sales organization that learns](docs/screenshots/01-landing.png)

## What's in here

| Folder | What it is |
|---|---|
| [`memo/`](memo/) | The memo. `enablement-memo-v4.md` is the final draft. ~2,500 words. |
| [`call-prep/`](call-prep/) | **Claude Call Prep** — the current prototype. One seller preparing for one specific call, in a Claude chat that turns into a brief, a rehearsal, a coverage map or a call card *only when chat isn't enough*. |
| [`deal-coach/`](deal-coach/) | **Deal Coach** — the earlier, broader prototype. Parked after narrowing the scope to call prep; lives here because the UI is where several of the ideas got worked out. |
| [`landing/`](landing/) | The landing page that ties the memo and the prototype together, with its own screenshots. |
| [`history/`](history/) | Earlier versions of both prototypes. Design iteration lives here. |

## Live artifacts

Each prototype is a single HTML file designed to run as a [claude.ai artifact](https://docs.claude.com/en/docs/build-with-claude/claude-code/overview), so typed questions and rehearsal answers call Claude directly through `window.claude`. Open the local file in a browser and the UI still renders; only the AI responses need the artifact runtime.

- **[Claude Call Prep (current)](https://claude.ai/artifact/VHw7Z2kE4yX7HKVqQzxouW)**
- **[Deal Coach (parked)](https://claude.ai/artifact/EFJM1kvcHv6xSdEfUTmnhS)**
- **[Landing page](https://claude.ai/artifact/Fxh89orSbwR4s8mcvdhQLF)**

## Claude Call Prep

![Call prep for a security review with Calder Ridge CISO Priya Raman](docs/screenshots/02-call-prep.png)

A seller is prepping for tomorrow's 10 a.m. security review with a specific CISO. The chat opens with what Claude already knows: what's new since the last call (a new CIO, three colleagues who've already talked to the account, an unanswered email from Tuesday), what's still open from the last meeting (four technical questions), and a nudge about the two easy to get wrong. One prompt chip lets them turn the thread into a rehearsal, another pulls what a specific SE heard from the customer's security team last week.

The pattern: a Claude chat is the entry point for every question, and dedicated views (brief, coverage map, rehearsal, call card) only appear when chat alone isn't enough.

## Deal Coach (parked)

![Deal coach dashboard with Calder Ridge, Brief/Rehearse/After-the-call/My practice tabs, and seller-view / enablement-view toggle](docs/screenshots/03-deal-coach.png)

The earlier version. Full dashboard rather than a chat — browser tabs for Brief / Rehearse / After the call / My practice, a seller-view / enablement-view toggle, a persona switcher so you can flip between a week-3 AE and an 8-year veteran and see the brief rewrite itself. Parked when it became clear that the real primitive was the chat, not the dashboard — but the color system, the "verified answer" convention, the countdown-to-the-call frame and the enablement-view split all carried forward into call-prep.

## Running the prototypes

Open any of the HTML files in a browser. Everything renders; `window.claude` calls only work when the page runs inside a claude.ai artifact (use the live links above).

```bash
python3 -m http.server 4570
# then open http://localhost:4570/landing/
#            http://localhost:4570/call-prep/
#            http://localhost:4570/deal-coach/
```

## The usual disclaimers

**Concept prototypes by Ryan Hastings. Not Anthropic products.** Calder Ridge and everyone in it — Priya Raman, Maya Chen, Dev Okafor, Marcus Bell, Jordan Park, Sam Okafor, Alex Rivera, Tom — are fictional. Product answers the prototype gives quote Anthropic's public terms, docs and Help Center only.

The memo was written by Ryan and edited with Claude. The prototypes were built with Claude Code.

## License

MIT. See [LICENSE](LICENSE).
