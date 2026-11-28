# The Findings Page (the validate-only deliverable)

When a session ends at the findings summary, on the validate-only on-ramp or on a no-go stop, the person gets two things for two readers:

1. **The findings summary in markdown.** It lives in the session file. It's what a later session reads to pick up where this one stopped.
2. **The findings page.** One self-contained HTML file the *human* opens in a browser. The same findings, as pictures.

The people who use this skill are not going to read a long block of text, and they shouldn't have to. A wall of findings reads like homework. A page they can take in at a glance makes them go "oh... I get what the research said." This is the same reasoning behind the interactive PRD and the checkup report: the picture is what gets read.

There is no sample of this exact page yet. The closest thing in the repo is [examples/audhd-validation-report.html](../examples/audhd-validation-report.html), an older report made by hand. Borrow its feel for four pieces only: the two embedded boards, the quotes as cards with their evidence tags, the differentiator in large type, and the open-question cards. Don't copy the rest. It is split into tabs, its verdict uses a different name, it has no ladder, no Verdict Card, and no ticket with numbers, its quotes have no links, and its footer and banner are the author's own. Where it differs, follow this file.

## Two files, one truth

- Write the markdown summary first, and save the session file. Build the page from that file.
- Nothing goes on the page that isn't in the session file: the summary, plus what discovery saved there (the needs table, the quotes with their links, the competitor matrix, the money check, the graveyard findings, the source-check counts). No new number, no new quote, no new claim. If the page needs something the file doesn't hold, add it to the file first.
- If the two ever disagree, the markdown wins. Say so in the page's last line.
- If the findings change later (a test result comes in, the person corrects something), rebuild the page right then, in whatever session that happens in.

## How to generate it

Save it next to the session file, in the folder the person is working in, as `vibe-check-findings.html`. Not the temp folder: this is a page they keep, share, and come back to. Overwrite the same file each time, never pile up copies. Then open it for them (`start` on Windows, `open` on macOS, `xdg-open` on Linux) and give the full path in chat.

One file, no build step. The page's own styling is plain CSS in a `<style>` block inside the file. Not the Tailwind CDN that [HTML-BLUEPRINT.md](HTML-BLUEPRINT.md) uses for the checkup report: this page is kept and shared, so it has to open with a double click and still work a year from now. The three boards that already exist (Verdict Card, Opportunity Map, Competitor Matrix) are embedded live the same way the PRD embeds them: `bake.js --srcdoc` gives a ready-to-paste embed (see [DIAGRAM-SYSTEM.md](DIAGRAM-SYSTEM.md) and "Boards embedded live and self-contained" in [PRD.md](PRD.md)). Every board keeps its own footer. The boards' web font is the one thing fetched from outside, as in the PRD, and the page must read fine without it.

Before embedding the Verdict Card, redraw it so its next test matches the test card from part 5. The card was first drawn before the test was picked, and the two must not disagree on one page. On a no-go stop the card carries no next test.

The ready-made embed is 1080 pixels wide and does not shrink by itself. On a narrow screen it cuts the board off on the right. So let the board's box scroll sideways on a phone, or rescale it with a few lines of script.

If you can't write files or open a browser here, say so once in plain words and deliver the summary as markdown in chat with the boards alongside, the way it worked before.

## What goes on it

**The top of the page answers before any scrolling:** the idea in one line, the read in one sentence, and up to three numbers that carry it (the rung, how many quotes checked out, the price of the closest tool).

Then one picture for each of these, in this order:

| The summary has | Draw it as |
|---|---|
| The read (worth testing, narrower, or not worth building) | The Verdict Card board, embedded. If the person decided to go ahead against what the evidence says, say so in one plain line under the card |
| The rung on the evidence ladder | Five steps going up, with "you are here" on theirs |
| The top needs | The Opportunity Map board, embedded. Only if the board could not be drawn: sorted bars, showing how much each need hurts plus how badly today's tools handle it. Either way, mark the one they'd lead with |
| The quotes behind the needs | Quote cards, word for word, each with who said it and a link to the page it's on |
| What people use today | The Competitor Matrix board, embedded |
| The money check | Prices as bars on one scale. Free options listed above the chart |
| What the graveyard walk found | A card per dead attempt: its name, the quote about why it died, and the lesson |
| The differentiator the evidence supports | One card, in large type |
| The assumption list | A grid: fatal or painful if wrong, by guess, hunch or seen it. The riskiest one is marked |
| The cheap test and its test card | A ticket: the test, then the pass line, the fail line, and the too-early line. Under it, the ready-to-send script in a box they can copy from, word for word as the summary has it. If they chose not to run it, stamp it "not run" and keep the numbers |
| The open questions | One card each, with the cheapest honest way to answer it |
| How the research was done | Number tiles, only for counts the session wrote down: quotes checked, quotes that passed, quotes dropped. If a count wasn't kept, leave the tile off. Never estimate one |

One number is not a chart. Show it large. Anything with no picture stays in the markdown.

**On a no-go stop** the summary has four parts, not five. There is no cheap test and no assumption list, so leave out the assumption grid and the test ticket. Don't draw an empty ticket or stamp one "not run". In their place goes one card with the three honest moves: narrow to a sharper audience and check again, pivot to the need the evidence does point at, or stop here.

## Rules

- **A picture must not make a guess look proven.** The evidence tags stay on the page: guess, hunch, seen it. The verdict keeps its honest name. The page never says "validated", for the same reason the summary doesn't.
- **A table under every chart,** folded shut, with the same numbers.
- **Headings say the finding or ask the person's question.** "How strong is the proof?" and "What hurts most", not "Evidence analysis".
- **Color carries meaning or is left out.** One accent color for their idea, gray for everything else. Green, amber, and red only for good, careful, and stop, and always with a word or an icon next to them.
- **Plain words.** The same words the session used. No term they haven't met.
- **Works on a phone,** in one column.
- **The tone stays warm.** A "not worth building as-is" page is still a kind page. It says what the evidence found and what the three honest moves are.
- **Footer:** "This report was created by the vibe-check skill, by Amer Arab", linked to `https://github.com/TexasBedouin/vibe-check`.

## Check it before they see it

1. Open it. Look at it wide and at phone width.
2. Compare every number and every quote on the page with the session file.
3. Read only the top of the page. Could a stranger say what the research found?

Then hand over the page first, and keep the chat message short: the read in two or three lines, where the page is, and the two doors (run the test and come back, or come back to plan the build). On a no-go stop the doors are the three honest moves instead. Either way, tell them which file to bring back: `vibe-check-session.md`. The page is for them to read. The session file is what a later chat picks up from.
