## "Chrome not found"

The program looks for `chrome-headless-shell` in the Playwright and Puppeteer download folders, then for Chrome, Chromium and Edge in their usual places. If yours lives elsewhere, set `CHROME` to its full path:

```sh
CHROME=/opt/chromium/chrome fussybowerbird render cover.html          # Linux and macOS
$env:CHROME = "D:\Apps\chrome.exe"; fussybowerbird render cover.html  # PowerShell
```

## My agent drew the cover but never rendered it

Your agent probably couldn't run `fussybowerbird`. This happened in our own test (see [A real run](A-real-run)). Allow the program in your agent's permissions. For Claude Code, put this in `.claude/settings.json`:

```json
{ "permissions": { "allow": ["Bash(fussybowerbird:*)", "PowerShell(fussybowerbird:*)"] } }
```

Rules like these match the start of the command. A call such as `cd somewhere; fussybowerbird ...` or `./bin/fussybowerbird.exe ...` won't match. Put the program on PATH so the agent can call it by name.

## The first run is slow

The first render downloads the web fonts each cover uses. After that they come from the cache, and a batch takes about half the time (see [Speed and memory](Speed-and-memory)). You need an internet connection the first time.

## `font` fails, but the font name is right

The font request failed: no connection, a typo in the family name in the Google Fonts URL, or a CSS `font-family` spelled differently from the link. Keep `display=block` in the link so the page waits for the font. Also load every weight you use, for example `family=Barlow+Condensed:wght@700;800`. A missing weight doesn't fail the check, but the browser fakes it and the result looks worse.

## The picture is shorter than the size I asked for

Headless Chrome's `--window-size` comes out shorter than requested, so the program sets the size over DevTools instead. If you take screenshots some other way, expect the same problem.

## A fault is there on purpose

Mark it so the check skips it: `data-bleed`, `data-covered`, `data-crosses` or `data-ignore`. See [The check](The-check#when-a-fault-is-on-purpose).

## Something else

Open an [issue](https://github.com/NDcompany/FussyBowerbird/issues) with the cover's HTML and the output of `fussybowerbird check --json`.
