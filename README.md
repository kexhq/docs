# kexhq/docs

The source of <https://docs.kex.run>: the Kex guide and landing page, written
with [Marqraft](https://github.com/Marqraft/cli) in the
[Krix](https://github.com/Marqraft/theme-krix) theme, around the reference
that [kexhq/kex](https://github.com/kexhq/kex) generates from source.

| where | what | who writes it |
|-------|------|---------------|
| `content/`, `.marqraft/` | landing page, guide, navigation, header links | you, in `marq dev` (or any editor) |
| `themes/theme-krix/` | the look (a git submodule) | Marqraft/theme-krix |
| `generated/` (ignored) | the Standard Library and Tey reference, mounted by `marqraft.jsonc` | kexhq/kex, `tools/build-docs.sh` |
| `scripts/finish.kex` | llms.txt, sitemap.xml, CNAME | this repo |

Branches: `main` is this source; `reference` holds only what kexhq/kex
generated; `gh-pages` is the published site. Nothing on `reference` or
`gh-pages` is edited by hand.

## Editing the site

```sh
git clone --recurse-submodules https://github.com/kexhq/docs && cd docs
git worktree add generated reference   # the reference (the mounts need it)
marq dev . --port 4625                # http://localhost:4625
```

`package.kex` declares the everyday commands, listed by `tey help`: `tey dev`
runs `marq dev .`, `tey site` builds the whole site into `dist/` the way the
publish workflow does, and `tey finish` writes only the site-wide files.

Click text to edit it; pages, links and order are edited in the sidebar and
header. Edits save to `content/` and `.marqraft/` as ordinary files — commit
them like any change. The reference pages show inside the site but are
read-only: they are generated from doc comments in kexhq/kex, so a fix to
one is a fix to that comment. `marqraft.jsonc` mounts each package directory
of `generated/` as a fragments mount; every version directory in it becomes
a version of that collection, so a new release needs no edit here.

To see the reference for a local kexhq/kex checkout instead, run `make docs`
there: it writes into `../docs/generated` when this repo is checked out
beside it.

## Publishing

`.github/workflows/publish.yml` builds the site with `marq build`, adds the
site-wide files with `scripts/finish.kex`, and publishes `dist/` to
`gh-pages`. It runs on every push to `main` and whenever kexhq/kex updates
the `reference` branch (a `reference-updated` dispatch after its own
releases and main pushes).

## A new release of the guide

Every release has its own copy of the guide at `/guide/<version>/`. When Kex
cuts a release, start the next edition from the current one:

```sh
marq copy-collection /guide/0.4.0-rc.5/ /guide/0.4.0-rc.6/ . --title Guide --unlist
```

`--unlist` keeps the old edition built and linkable but out of the header;
the copy gets fresh page ids and its internal links point at the new
version. Update the `version` setting (the header badge) under
Theme → Site, and the Guide link on the landing page.

## Verify the guide examples

The current guide is `/guide/0.4.0-rc.5/`. Its Kex examples are checked straight
from the Markdown, so the tested code is the published code:

```sh
kex scripts/check-guide.kex -- --kex /path/to/kex
# One or two pages while editing:
kex scripts/check-guide.kex -- --kex /path/to/kex servers types/result
```

Use the 0.4.0-rc.5 toolchain, the pre-release the guide follows, both to run
the script and as `--kex`: an older `kex` can't compile the script. Every
```` ```kex ```` fence is a program of its own: it must compile, a fence with
`# ERROR: message` comments must fail with those messages, and a program
followed by an ```` ```output filename="OUTPUT" ```` fence must print exactly
that on the BEAM. The output fence may also come after a one-line
```` ```sh ```` fence that runs the program, `kex file.kex ARGS`. `--interpreter` checks `kex -R` too.

A fence that only makes sense after the ones above it is checked with them in
front of it. Fences named like files (`filename="shop.kex"`,
`filename="groceries.txt"`) are written next to the later examples that use
them. Mark output that changes between runs as `filename="EXAMPLE OUTPUT"`, and
a sketch that isn't meant to compile with ```` ```kex check="skip" ````. The
header of `scripts/check-guide.kex` has the details.

The repository holds no Python, JavaScript or TypeScript: scripts are
written in Kex.
