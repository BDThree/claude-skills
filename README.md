# claude-skills

Will's personal Claude Code plugin marketplace. One `marketplace add` gives you
your own skills plus the third-party plugins listed here.

| Plugin | What it is | Source |
|---|---|---|
| `will-toolkit` | Your own skills (see `plugins/will-toolkit/skills/`) | This repo |
| `ponytail` | Lazy senior dev mode for coding: smallest change that works | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail), pinned to `v5.3.3` |

## Install on your machine (CLI or desktop app)

Send each as its own prompt:

```
/plugin marketplace add BDThree/claude-skills
```
```
/plugin install will-toolkit@will-skills
```
```
/plugin install ponytail@will-skills
```

To pick up changes later: `/plugin marketplace update will-skills`.

## Use in cloud sessions (claude.ai/code)

Cloud containers start fresh each time, so plugins installed with `/plugin`
don't carry over. Instead, add this to `.claude/settings.json` in each repo you
work in. The plugins then load on their own every session:

```json
{
  "extraKnownMarketplaces": {
    "will-skills": {
      "source": { "source": "github", "repo": "BDThree/claude-skills" }
    }
  },
  "enabledPlugins": {
    "will-toolkit@will-skills": true,
    "ponytail@will-skills": true
  }
}
```

Leave out `ponytail` in repos that aren't code.

## Add a skill

1. Create `plugins/will-toolkit/skills/<skill-name>/SKILL.md`.
2. Start it with frontmatter:
   ```markdown
   ---
   name: skill-name
   description: What it does and when Claude should use it. Be specific about triggers.
   ---
   ```
3. Write the instructions below the frontmatter.
4. Bump `version` in `plugins/will-toolkit/.claude-plugin/plugin.json`, then commit and push.

The `description` decides when Claude picks the skill up, so put the trigger
phrases there.

## Add a third-party plugin

Add an entry to `plugins` in `.claude-plugin/marketplace.json`:

```json
{
  "name": "plugin-name",
  "source": { "source": "github", "repo": "owner/repo", "ref": "v1.2.3" }
}
```

Pin `ref` to a release tag you've reviewed. Plugins can run hooks (code that
runs automatically on events), so an unpinned plugin runs whatever its author
pushes next.

## Ponytail notes

- Always on once enabled: it adds its rules to every session. Turn it off for a
  session with `/ponytail off`, or set a level with `/ponytail lite|full|ultra`.
- Needs `node` on your PATH for its hooks.
- Writes per-turn cost and token stats to `~/.config/ponytail/band/<project>.csv`.
  Nothing leaves your machine unless you set its optional webhook.
