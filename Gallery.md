The repository holds 75 covers made in-house with FussyBowerbird for our publication [ScriptXeno](https://scriptxeno.github.io). Each has an ID from `FB-001` to `FB-075`.

- **[gallery/GALLERY.md](https://github.com/NDcompany/FussyBowerbird/blob/main/gallery/GALLERY.md)** shows all of them, with their names, fonts and links.
- **[gallery/catalog.json](https://github.com/NDcompany/FussyBowerbird/blob/main/gallery/catalog.json)** has the same data for scripts.

## What each design records

| Field | Example (FB-012) |
|---|---|
| `id` | `FB-012` |
| `name` | Salon-hang gallery wall with museum label, teal |
| `fonts` | the faces it loads |
| `colours` | main colours as written in the source (hex or oklch) |
| `size` | `1200x630` |
| `sample` | a 640 px WebP in `gallery/samples/` |
| `source` | the full HTML in `gallery/source/`, images inlined so it opens offline |
| `used_on` | the post it was made for, with its title and URL |

## Borrow a design

Ask your agent:

> Make a cover for posts/my-post.md in the style of FB-012.

The skill fetches the catalogue, opens that design's source and borrows its layout and type pairing. The object, words and colours stay new, so the result isn't a copy, and the [repeat check](The-check) would flag one if it were.

## Use the source directly

Every file in `gallery/source/` is a working cover. Copy one, change the words, then run:

```sh
fussybowerbird render my-cover.html
```

The designs are MIT-licensed with the rest of the repository. Product names and logos that appear on some covers belong to their owners.
