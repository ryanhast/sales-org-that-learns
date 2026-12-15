# Building a sales organization that learns

**Changelog Check** — a concept prototype for one small thing a sales enablement system could do if it knew what sellers had already told their customers.

**[Try the live prototype →](https://claude.ai/artifact/WEhZc7DTsKBUHFdB4gZGS4)**

![The opening view: "You told Calder Ridge Health, Nov 18 — Claude has no organization setting to block just the mobile apps."](docs/screenshots/01-told.png)

## The scenario

An account exec told a customer two weeks ago that *"Claude has no organization setting to block just the mobile apps."* It was true when she said it.

Then the product shipped exactly that setting. She has a call with the same customer tomorrow morning at 10.

Changelog Check catches the mismatch, shows her the new official line from the changelog, and helps her say it her own way without overpromising — all in one screen, under a minute.

![After the change is found: "This answer has changed" above her old line (with "no organization setting" underlined), the new changelog answer below with "can now" tinted in accent color, source link, and a Customer context button.](docs/screenshots/02-changed.png)

## What it does, in order

1. **Opens on her old line.** Her exact words to that customer on Nov 18, pulled from a call note. No framing, no dashboard.
2. **Finds the change.** A notice drops in — *This answer has changed* — the part that no longer holds gets an underline, and the new official line from today's changelog types itself out, with *can now* tinted in the accent colour.
3. **Offers customer context.** One tap and the card grows in place to hold the two-sentence note for this specific account: what was open with them, and what they can do now.
4. **Lets her say it her way.** She types her own version into the message box. It rises out of the box as her answer, at the same proportions it had below.
5. **Reads her sentence against the entry.** If any run of her words promises more than the changelog supports — *on phones*, *on every device*, *blocked by default* — it gets underlined, with a reply below explaining what it covers instead. The underlined words open a list of three other ways to say it, each already checked against the entry; any of them drops back into the message box for her to edit.
6. **Saves a safe version.** When the sentence passes the read, one button adds it to her call prep notes — and the sentence itself takes a card that flies up to live under the customer name.
7. **The next morning,** the page clears, the day rolls from *tomorrow* to *today*, and if she asks *"what do we say about phones again"* her saved sentence comes back where she left it.

Everything above runs in one HTML file. The reading step is the only part that talks to Claude: it hands Claude the one sentence and the one changelog entry, and asks for spans and rewrites back as JSON.

## How it's built

- **One file, no build.** `index.html` is 180 KB and self-contained. The typeface (Inter) is embedded as three woff2 blobs so every reader sees the same line breaks. No fetches on open. No framework.
- **Hand-written motion engine.** Web Animations API only, transforms and opacity only, on a clock measured in milliseconds per step. Every action can be cut short by another tap. A critically-damped linear() easing drives any travel — things arrive without overshoot.
- **Six-piece surfaces.** Each card is a container of four corner quarter-circles and two bars, so it can grow and shrink without its corners bending. A shape change is six transforms, nothing re-rendered.
- **Reads via `window.claude.use("sample")`.** When the page runs as a claude.ai artifact, her sentence and the changelog entry go to Claude as a single prompt, and the reply (spans + rewrites) is validated and placed back onto her own words. Outside the artifact runtime the page falls back to a local heuristic so the demo still works.
- **Honest about what it supports.** The prompt tells Claude to list only runs that a customer would hear as more than the entry says, to use the writer's own words in the rewrites, and to reply `{"goes_further": [], "rewrites": []}` when the sentence is fine.
- **Keyboard-complete and reduced-motion-aware.** Every underlined run is a button, every list opens with the keyboard, and `prefers-reduced-motion` swaps every travel for a cross-fade.

## The thesis

Most of what seller enablement produces is content: decks, one-pagers, battlecards, portals. Content ages the moment the product ships, and nobody updates what a seller said on a call two weeks ago.

If the enablement system knew what sellers had told customers — and watched the product change — it could catch the one sentence that no longer holds, offer the new one, and keep the seller sounding like the seller. That is a very small thing. But it is the kind of small thing that only a sales org paying attention to both sides could ever ship.

## Running it

Either open the live artifact linked above, or serve the file locally:

```bash
python3 -m http.server 4572
# then open http://localhost:4572/
# add #hold to the URL to freeze the opening view
```

Served locally the reading step uses a built-in heuristic (no AI call); the UI, the motion, the save and the next-morning flow all work.

## Disclaimers

Concept prototype. Not an Anthropic product. Calder Ridge Health, Priya Raman, Marcus Bell, Jordan Park, Sam Okafor, Alex Rivera and Tom are fictional. The changelog entry in the demo is a worked example, not a real Anthropic release.

Built with Claude Code.

## License

MIT. See [LICENSE](LICENSE).
