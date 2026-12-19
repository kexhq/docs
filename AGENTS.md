# kex-docs

The source of docs.kex.run: a Marqraft site, with the guide under
`content/guide/<version>/`.

- Never let Python, JavaScript, TypeScript into the repository. Scripts are
  written in Kex, like `scripts/finish.kex` and `scripts/check-guide.kex`.
- Check guide examples with `kex scripts/check-guide.kex -- --kex /path/to/kex`
  before committing a guide change. Run it with the Kex the guide follows
  (0.4.0-rc.6 or newer; build it from kexhq/kex main until rc.6 is
  tagged): an older `kex` on PATH can't compile the script.
- No HTML comments (`<!-- -->`) in pages: Marqraft shows the rest of the page
  as source. Put markers in the frontmatter or the fence's info string.
- No `Co-Authored-By` trailers or "Generated with" lines in commits and pull
  requests.
