<p align="center"><img src="images/logo.png" alt="FussyBowerbird logo: an engraved crested bowerbird holding a button, on violet" width="140" height="140"></p>

FussyBowerbird is the cover pipeline we built at N&D Co. for our own publications. It ran in-house on every cover we shipped, and we have now released it as open source.

It pairs an agent skill with a fast Rust CLI. Your coding agent picks a real object from the story and draws the cover around it in HTML and SVG. The CLI renders it, checks it for faults a person would miss at a glance, and records it so no later cover can copy it.

Every screenshot and every terminal block in this wiki comes from a real run of the released v0.1.0 binary and the skill installed from this repository.

![A cover drawn by Claude Code with this skill: a universal travel adapter that says "Bring your own model"](images/agent-after.webp)

*Made by Claude Code from the prompt "Make a cover for posts/opencode.md" ([how it went](A-real-run)).*

## Start here

| If you want to | Read |
|---|---|
| Install the program and the skill | [Install](Install) |
| See an agent make a cover, step by step | [A real run](A-real-run) |
| Use the program on its own, in scripts or CI | [Command line](Command-line) |
| Know what the check catches and how to silence it on purpose | [The check](The-check) |
| Borrow one of the 75 designs by its ID | [Gallery](Gallery) |
| See how fast it is and how much memory it uses | [Speed and memory](Speed-and-memory) |
| Fix "Chrome not found", permission prompts and slow first runs | [Troubleshooting](Troubleshooting) |

## What makes it different

- **One story, one object.** A post on runaway costs becomes a till receipt. A post on security becomes a row of door locks. `covers.json` records each object, and using one twice is refused.
- **It reads the picture.** The check runs inside the page and names each fault: words cut off, hidden, overlapping, spilling out of their label or crossing onto another colour, a font that didn't load, type too small or too pale.
- **It catches look-alikes.** A new cover with the same colours and headline face as an old one fails.
- **You sign off.** `preview` builds one page with every cover and a tick box for each.

There's no image model, no API key and no template library. Each cover is a plain HTML file you can open and edit.

## Who makes it

FussyBowerbird belongs to [N&D Co.](https://ndcompany.in) and is built with [ScriptXeno](https://scriptxeno.github.io) and [OCEANOFANYTHING](https://github.com/OCEANOFANYTHING). MIT licence.
