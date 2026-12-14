# Claude Code configuration

Project-scoped automation for this repository. Everything here is versioned so every contributor and
every machine gets the same behavior, rather than relying on personal global configuration.

## Skills

| Skill | Invoked by | What it does |
|---|---|---|
| `site-design` | Claude or user | Design rules for the landing page: theme tokens, the elevate interaction system, type scale, spacing, accessibility. |
| `i18n-check` | Claude or user | Verifies that every translation key exists in all four dictionaries. Ships a script. |
| `new-section` | User only | Adds a landing page section end to end: component, four translations, page order, navigation. |
| `deploy-check` | User only | Builds the way CI does and verifies the output before it can reach the live domain. |
| `humanizer` | Claude or user | Removes AI writing patterns from prose. Vendored from the upstream skill; preserves the document's language. |
| `frontend-design` | Claude or user | General guidance on aesthetic direction, typography, and avoiding templated defaults. Vendored from the `frontend-design` plugin, Apache 2.0, `LICENSE.txt` included. |
| `ui-ux-pro-max` | Claude or user | Searchable design database: styles, palettes, font pairings, product patterns, UX guidelines, and per-stack notes. Driven by `scripts/search.py`, Python 3, no dependencies. |
| `seo-check` | Claude or user | Audits the search and AI discoverability surface: metadata, structured data, host consistency, hreflang, crawlable text, sitemap freshness. Ships a script. |
| `seo-content` | Claude or user | How to write the site's search-facing text so both Google and AI answer engines can use it. |
| `hallmark` | Claude or user | Designing new pages that avoid generated-looking defaults. Not for existing designs unless named. `nutlope/hallmark` @ 04977e1. |
| `impeccable` | Claude or user | Design, critique and polish commands for existing UI. Its launcher downloads a checksum-verified binary on first use. `pbakaus/impeccable` @ f62fb69. |
| `unslop` | Claude or user | Removes the AI-generated look from a UI. CC-BY-4.0, by Damir Sokolovsky. `heydamir/unslop` @ 896748a. |
| `hairline-create`, `hairline-adopt` | Claude or user | Isometric line figures that answer the pointer. `lucasmarkes/hairline` @ 034f4bf. |
| `astryx` | Claude or user | Pointer to the Astryx design system. Uses the `@astryxdesign/cli` dev dependency, run as `npx astryx`. It needs Node 22.13 or later. This site uses shadcn, so use it only when asked. `meta/astryx` @ 8dd631d. |
| `pr-reviewer` | Claude or user | Reviews a pull request and publishes a `PASSED` or `BLOCKED` verdict. Required by constitution principle VIII. `jonyfs/pr-reviewer-fixer` 0.31.1 @ 290984b, MIT. |
| `pr-fixer` | Claude or user | Fixes blocking findings and resolves merge conflicts. Never merges. Same source and version. |
| `speckit-*` | User only | Spec-driven development flow: specify, clarify, plan, tasks, implement. |

### Which design skill answers what

Three design skills overlap. They answer different questions, and the order matters when they
disagree.

1. `site-design` is this project's own truth: the tokens in `index.css`, the elevate interaction
   system, the type scale, the section anatomy, the `--golden` donation accent. When it conflicts
   with either general skill, it wins. A palette suggestion from a general skill does not override
   the theme tokens the site already ships.
2. `ui-ux-pro-max` answers "what pattern fits this kind of page", with a searchable database:

   ```bash
   python3 .claude/skills/ui-ux-pro-max/scripts/search.py "<query>" --design-system
   ```

   Its color and font output is a starting point for discussion, not something to paste into the
   theme.
3. `frontend-design` answers "does this read as templated", and is the one to reach for when a
   layout feels generic rather than wrong.

`hallmark`, `impeccable` and `unslop` overlap with these three. `site-design` still wins over all of
them. `astryx` brings its own component library and does not replace shadcn/ui here.

## Subagents

`i18n-reviewer` reviews a diff for the two rules nothing else checks: English as the authoring
language, and four-language parity for every key.

`seo-reviewer` reviews a diff for search and AI discoverability regressions: metadata, structured
data, host consistency, alt text, headings, robots and sitemap.

## Hooks

Configured in `settings.json`.

- `block-main-commit.sh` (PreToolUse on Bash) refuses commits, pushes, merges, and hard resets while
  the current branch is the default branch, and refuses any push whose refspec targets it from any
  branch, since a refspec push deploys just as surely as pushing from the branch itself. Only the
  arguments of the push itself are inspected, and heredoc bodies are skipped, so a command that
  merely quotes such a push, a commit message or a pull request comment for instance, is not
  blocked. The default branch is what gets deployed and later published, and the constitution
  requires a pull request for every change.
- `typecheck-on-edit.sh` (PostToolUse on Edit and Write) runs `npm run check` after a `.ts` or `.tsx`
  file changes. The project has no linter and no test suite, so the compiler is the only automated
  gate.

Both hooks fail open: if the input cannot be parsed or dependencies are not installed, they exit
without blocking.

## Related

The governing rules live in `.specify/memory/constitution.md`. Repository orientation for Claude
lives in `CLAUDE.md` at the root.

## Sourcing

`humanizer`, `frontend-design`, and `ui-ux-pro-max` are vendored copies of skills maintained
elsewhere. They are committed so a fresh clone works without personal global configuration, at the
cost of not tracking their upstream. Re-copy them when you want a newer version.

`hallmark`, `impeccable`, `unslop`, `hairline-*` and `astryx` are unmodified upstream copies at the
commits listed above, each with its upstream `LICENSE`. The Magic MCP server
(`21st-dev/magic-mcp`) is not vendored: each contributor configures it in their own user settings.

`ui-ux-pro-max` carries no license file upstream. Confirm its terms before this repository goes to a
wider audience.

Paths inside its `SKILL.md` were rewritten from `${CLAUDE_PLUGIN_ROOT}/...` to repository-relative
paths, since that variable is set for plugin installs and not for a project skill. Re-apply that
edit after any re-copy.
