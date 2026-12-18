This page follows one real job from start to finish: Claude Code, with the skill installed from this repository, making a cover for a published post. The agent's output is quoted unedited, including a permission prompt on the first pass, because it shows a setup step worth getting right.

- **Post:** [OpenCode: The Open Source AI Agent Transforming Software Development](https://scriptxeno.github.io/posts/opencode-open-source-ai-agent/), a 2,500-word post on ScriptXeno.
- **Setup:** a clean folder holding only the post (`posts/opencode.md`), the v0.1.0 Windows binary, and the plugin installed from GitHub. Claude Code ran headless (`claude -p`) on Windows 10.
- **Prompt:** `Make a cover for posts/opencode.md.`

## Pass 1: the drawing (83 seconds)

The agent read the post and loaded the skill. Then it picked an object. In its words:

> the post's main point is "bring your own model, no vendor lock-in", so the cover is a large universal travel adapter.

It wrote `opencode.html`: a steel socket plate, "Bring your own model" at 124 px, "200+ LLM providers" in orange, and four pin sliders labelled Anthropic, OpenAI, Gemini and Ollama.

Then it tried to run `fussybowerbird`. The program wasn't on the agent's allow list yet, so every attempt stopped at a permission prompt with no one there to answer it. The agent reported that correctly:

> I drew the cover, but I haven't rendered, checked or seen it yet. Every attempt to run `fussybowerbird` stopped with "requires approval", so this is a draft.

That is the behaviour the skill asks for: no cover counts as done until the program has checked it.

## Pass 2: render, look, fix (39 seconds)

We allowed the program and told it to carry on.

```
$ fussybowerbird render opencode.html
opencode: clean
```

The check found nothing wrong. Next, the skill has the agent look at the 800 px copy, which is roughly the size a cover appears at on a social card:

![First render: the socket holes look like an angry face](images/agent-before.webp)

The agent wrote:

> the holes in the socket plate looked like an angry face: two slanted slots like eyebrows, two "!" slots like eyes and a round hole like a mouth. I put the holes in one row instead

No program can catch that, which is why the look step exists. Its second render:

```
$ fussybowerbird render opencode.html
opencode: clean
```

![Final cover: the holes are now in one row and the face is gone](images/agent-after.webp)

## Pass 3: record and sign-off

```
$ fussybowerbird log opencode.html --object "universal travel adapter" --reference "none"
opencode logged, 1 covers in covers.json
$ fussybowerbird preview covers
covers\preview.html: 1 covers
```

`--reference "none"` means it drew from the post alone and didn't look up any photos. From now on, any other cover in this folder that uses a universal travel adapter will be refused.

It ended by saying nothing was live: the post still pointed to its old cover and would stay that way until someone said yes.

## What to take from it

- The object came from what the post argues, not from its keywords. The post is about OpenCode, but the cover is about plugging in any model.
- Two kinds of checking happened. The program checked text, fonts and repeats. The agent checked how the picture reads, and that caught the face.
- Allow the program before you start (see [Install](Install#3-let-your-agent-run-the-program)), or you'll get a draft instead of a cover.
