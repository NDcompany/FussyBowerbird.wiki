You need two things: the program (`fussybowerbird`) and the skill, which tells your agent how to draw covers. You also need Chrome, Chromium or Edge, because the program drives a headless browser.

We tested every route below from this public repository on 18 December 2026, on Windows 10.

## 1. The program

### Download a release

[Releases](https://github.com/NDcompany/FussyBowerbird/releases) has builds for five platforms:

| File | For |
|---|---|
| `fussybowerbird-x86_64-pc-windows-msvc.zip` | Windows, Intel or AMD |
| `fussybowerbird-x86_64-unknown-linux-gnu.tar.gz` | Linux, Intel or AMD |
| `fussybowerbird-aarch64-unknown-linux-gnu.tar.gz` | Linux on ARM (Raspberry Pi 4/5, Graviton) |
| `fussybowerbird-aarch64-apple-darwin.tar.gz` | Mac with Apple silicon |
| `fussybowerbird-x86_64-apple-darwin.tar.gz` | Intel Mac |

Each archive holds one file, under 1 MB packed and 2 MB unpacked. Put it on your PATH and check it:

```
$ fussybowerbird --version
fussybowerbird 0.1.0
```

### Or build it with Cargo

```sh
cargo install --git https://github.com/NDcompany/FussyBowerbird --locked
```

This needs a Rust toolchain. It installs `fussybowerbird` into `~/.cargo/bin`.

## 2. The skill

### Most agents (Claude Code, Cursor, Codex, OpenCode and others)

```sh
npx skills add NDcompany/FussyBowerbird
```

Real output, trimmed:

```
◇  Installed 1 skill
│  ✓ fussy-bowerbird (copied)
│    → .claude\skills\fussy-bowerbird
└  Done!  Review skills before use; they run with full agent permissions.
```

Add `--agent claude-code` (or `cursor`, `codex` and so on) to choose the agent, `-g` to install for your user instead of one project, and `-y` to skip the questions.

### Claude Code as a plugin

Inside Claude Code:

```
/plugin marketplace add NDcompany/FussyBowerbird
/plugin install fussy-bowerbird@fussy-bowerbird
```

The same from a terminal:

```
$ claude plugin marketplace add NDcompany/FussyBowerbird
✔ Successfully added marketplace: fussy-bowerbird
$ claude plugin install fussy-bowerbird@fussy-bowerbird
✔ Successfully installed plugin: fussy-bowerbird@fussy-bowerbird (scope: user)
```

## 3. Let your agent run the program

The agent has to run `fussybowerbird` itself to render and check its work. If your agent asks before every command, allow this one. In Claude Code, add it to `.claude/settings.json`:

```json
{ "permissions": { "allow": ["Bash(fussybowerbird:*)", "PowerShell(fussybowerbird:*)"] } }
```

Without that rule, our first test run could draw the cover but couldn't render it, and the agent said so instead of pretending it had finished. See [A real run](A-real-run).

## 4. Try it

Ask your agent: *"Make a cover for posts/my-post.md."*
