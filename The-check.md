The check loads the cover in headless Chrome at its real size, then measures every line of live text: where its ink sits, what is drawn on top of it and what colour lies under it. It reports one line per kind of fault, with how many more of that kind it found. That keeps the report short enough for an agent to read cheaply.

Thresholds below are for the default 1200 × 630. They scale with the width.

## Rules that fail (exit code 1)

| Rule | What it means |
|---|---|
| `cut` | Words run off the picture by more than 1 px |
| `covered` | Something drawn later hides more than 10% of the words |
| `overlap` | Two pieces of text touch by more than 12% of the smaller type size |
| `spill` | Words marked `data-in="label"` spill out of the element with that id |
| `holder` | `data-in` names an id that doesn't exist |
| `font` | A web font didn't load, so the browser drew a fallback face |
| `repeat` | Same main colours **and** the same headline face as a past cover in `covers.json` |

## Rules that warn

| Rule | What it means |
|---|---|
| `edge` | Words sit closer than 18 px (1.5%) to the edge |
| `small` | Type under 20 px (1.67%), unreadable once the cover shrinks to a card |
| `contrast` | Somewhere along the words, contrast with what's behind them drops below 2.5 to 1 |
| `crosses` | One end of the words sits on a different colour from the rest: usually text that outgrew its box |
| `colours` | Main colours close to a past cover's (but a different headline face) |
| `face` | Same headline face as a past cover (but different colours) |
| `words` | More than 45 words. A cover gets about a second of attention |

## When a fault is on purpose

Mark the element, or any element around it:

| Attribute | Skips |
|---|---|
| `data-bleed` | `cut` and `edge`, for type meant to run off the picture |
| `data-covered` | `covered` and `overlap`, for words meant to sit behind something |
| `data-crosses` | `crosses`, for words meant to straddle two colours |
| `data-ignore` | Everything, for that element |
| `data-in="id"` | Not a skip: it adds the `spill` rule, for words that must stay inside a shape |

Example: a tag that must stay inside its label shape.

```html
<rect id="tag" x="80" y="460" width="300" height="70" rx="12"/>
<text data-in="tag" x="100" y="507" font-size="36">Free tool</text>
```

## What it can't see

- **Text that isn't text.** Words turned into outlines, or inside a picture, are invisible to it.
- **Taste.** It finds faults, not ugliness, and it can't tell you a cover is boring. In [A real run](A-real-run), a cover passed clean while its socket holes looked like an angry face. The skill tells the agent to look at the 800 px copy after the check passes, and that's how the face was caught.
- **Facts.** It won't notice a wrong number in the headline.
