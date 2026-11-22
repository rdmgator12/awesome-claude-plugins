<!--
Thanks for contributing! Please confirm the checklist below before submitting.
Entries that don't follow the format will be closed.
-->

## What you're adding

<!-- One line summary -->

## Entry format

Entries live in `data/plugins.json`. `README.md` and `INSTALL.md` are generated from it (see CONTRIBUTING.md), so a hand-edited README fails CI. Add an object like:

```json
{
  "name": "Plugin Name",
  "url": "https://link",
  "category": "Existing Category",
  "surfaces": ["Claude Code"],
  "anthropic": false,
  "slug": null,
  "description": "One-sentence description ending with a period.",
  "use_case": "Concrete usage scenario, second scenario."
}
```

- `surfaces` is `["Claude Code"]`, `["Cowork"]`, or `["Claude Code", "Cowork"]`
- `slug` is the plugin's name in the `claude-plugins-official` manifest, or `null` if it is not in that manifest
- `anthropic` is `true` only for plugins built by Anthropic

Then run `python3 scripts/generate_readme.py` and commit `data/plugins.json`, `README.md` and `INSTALL.md` together. Sorting is automatic.

## Checklist

- [ ] Plugin is publicly listed at [claude.com/plugins](https://claude.com/plugins)
- [ ] Entry added to `data/plugins.json` with an existing category
- [ ] Description is one sentence, no marketing language, ends with a period
- [ ] `use_case` gives concrete scenarios
- [ ] `surfaces` and `slug` are set as described above
- [ ] Link uses HTTPS and points to the canonical product page
- [ ] No duplicate entry exists in another category
- [ ] `python3 scripts/generate_readme.py` run, generated files committed with the data
- [ ] `awesome-lint` passes locally (`npx awesome-lint@2.3.0`)

## Notes

<!-- Anything reviewers should know -->
