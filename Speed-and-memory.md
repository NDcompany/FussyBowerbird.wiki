We measured on 17 December 2026 on Windows 10, against a short [Playwright](https://playwright.dev) script that opens the same files in one browser and saves a PNG of each. Four of the six public cover skills we read take their screenshots with Playwright. Both used the same headless Chromium build.

Our times include the checks and two WebP files per cover; the Playwright script only saves screenshots. Each figure is the median of five runs. Memory is the peak of the whole process tree, browser included.

| Covers | FussyBowerbird, first run | FussyBowerbird, fonts cached | Playwright script |
|---|---|---|---|
| 1 | 1.5 s, 114 MB | 1.2 s, 119 MB | 1.3 s, 271 MB |
| 10 | 4.7 s, 159 MB | 2.7 s, 172 MB | 5.0 s, 325 MB |
| 68 | 23.2 s, 287 MB | 12.4 s, 301 MB | 23.7 s, 505 MB |

For one cover it takes about the same time. For a batch it takes about half the time once the fonts are on disk, and it uses 40 to 58% less memory throughout.

A spot check while writing this wiki (18 December, five example covers, fonts cached) took 3.2 s.

## Why

- It drives Chrome directly over the DevTools protocol, with no Node and no Playwright.
- It looks for `chrome-headless-shell` first, which needs about half the memory of full Chrome. `npx @puppeteer/browsers install chrome-headless-shell` gets it, and `CHROME` can point to it.
- It caches web fonts in the temp folder. Fetching fonts was most of the time per cover.
- It encodes each WebP on another thread while the next cover loads.

## Tokens

For an agent, the cost that matters is tokens.

- `SKILL.md` is 3.7 KB. The main instruction files of six other cover skills we read run from 5.5 to 26 KB.
- The check prints one line per kind of fault. The report on all 68 covers was 5 KB.
- The agent looks at the picture only after the check is clean, and at the 800 px copy, so it spends image tokens on taste, not on faults a program can find.

## Measure it yourself

```sh
cargo run --release --example peak -- fussybowerbird render covers-src/*.html
```

`peak` runs any command and prints its wall time and the peak memory of its whole process tree (Windows only).
