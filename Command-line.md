The program works without any agent: in a script, a Makefile or CI. Every block on this page is real output from v0.1.0, run in a folder holding the five example covers from [`skills/fussy-bowerbird/examples`](https://github.com/NDcompany/FussyBowerbird/tree/main/skills/fussy-bowerbird/examples).

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Clean, or the command did what you asked |
| 1 | At least one `FAIL` to fix, or `used` found the object (since 0.1.1) |
| 2 | An error: bad input, a missing file, an object already used |

`WARN` lines are worth reading, but they never change the exit code.

## render

Draws each cover to WebP at full size and at 800 px wide, then runs [the check](The-check).

```
$ fussybowerbird render billboard.html copybook.html energylabel.html locks.html safetycard.html
billboard: clean
copybook: clean
energylabel: clean
locks: clean
safetycard: clean
```

That took 3.2 seconds for all five, fonts already cached. The images go to `covers/`: `locks.webp` and `locks-800w.webp`, and so on.

| Option | Default | |
|---|---|---|
| `--out <dir>` | `covers` | Where the images go |
| `--size <WxH>` | `1200x630` | Picture size, for example `1080x1080` for a square |
| `--png` | off | Also save a PNG at twice the size |
| `--log <file>` | `covers.json` | The record of past covers, used for the repeat check |

## check

Only the check, with no images saved. Here it's run on a copy of the locks cover with the headline enlarged and one line shrunk to 13 px:

```
$ fussybowerbird check broken.html
broken: 1 to fix, 3 to look at
  FAIL covered: "Vibe-coding" something drawn later hides about 12% of it
  WARN crosses: "Vibe-coding" the end of it runs onto another colour; did it outgrow its box?
  WARN contrast: "Vibe-coding" contrast falls to 1.1 to 1
  WARN small: "launch" 13px type will be unreadable on a card
```

| The broken copy | The original |
|---|---|
| ![Broken: the headline runs under the locks and onto the pale panel; "launch" is tiny](images/check-broken.webp) | ![Original: clean](images/check-clean.webp) |

`--json` prints one object per cover, for scripts:

```json
{"colours":[["#4b4fa8",0.468],["#f2d9e0",0.341],["#fefefe",0.055],["#1b1a32",0.029],["#8b959d",0.013]],"cover":"broken","findings":[{"level":"FAIL","rule":"covered","text":"Vibe-coding","why":"something drawn later hides about 12% of it"},{"level":"WARN","rule":"crosses","text":"Vibe-coding","why":"the end of it runs onto another colour; did it outgrow its box?"},{"level":"WARN","rule":"contrast","text":"Vibe-coding","why":"contrast falls to 1.1 to 1"},{"level":"WARN","rule":"small","text":"launch","why":"13px type will be unreadable on a card"}],"fonts":["Gabarito"],"words":15}
```

## log

Adds a finished cover to `covers.json`, with its object, fonts and main colours.

```
$ fussybowerbird log locks.html --object "row of door locks" --reference none
locks logged, 1 covers in covers.json
```

`--reference` is what you looked at for direction (a photo, a poster, a product page), or `none`. Logging the same cover again updates its entry.

A different cover can't take an object that's already used:

```
$ fussybowerbird log locks2.html --object "row of door locks" --reference none
error: "row of door locks" was already used for locks; one story, one object, so pick another
```

The exit code is 2.

## used

Lists the objects used so far, or asks about one. It matches words, so `lock` finds "row of door locks".

```
$ fussybowerbird used receipt
free
$ fussybowerbird used lock
locks: row of door locks | Gabarito | #4b4fa8 #f2d9e0 #1b1a32
```

Asked about a word, it exits 0 when the object is free and 1 when it is taken (since 0.1.1), so a script can branch on it. `--all` adds the faces and colours to the full list.

## preview

Builds one page showing every cover in a folder, with a tick box for each cover that needs a change. The images are embedded, so you can send the file to someone on its own.

```
$ fussybowerbird preview covers --title "Five example covers"
covers\preview.html: 5 covers
```

![The preview page: five covers in a grid, a "Change this one" box under each, and a "Copy my answer" button](images/preview-page.webp)

"Copy my answer" copies a line such as `Change: billboard, locks. The rest are approved.` (or `All approved.`), ready to paste into the chat. `--old <dir>` shows the current covers with the same names beside the new ones, for redesigns.

## In CI

```yaml
- run: fussybowerbird check covers-src/*.html
```

The step fails when any cover has a `FAIL`. The runner needs Chrome or Chromium installed; GitHub's Ubuntu and Windows runners come with it.
