# Clearhead — thinking skills for Claude

A small library of Claude skills for quieter thinking.

- **stop-overthinking** — for when your mind is replaying the same scene for the fifth time.
- **think-through-a-decision** — for when you're stuck between two paths and the pros/cons list isn't helping.
- **think-through-an-idea** — for when you have a thought worth keeping but it's still fuzzy.

## Install (Claude Code)

This repo is a [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces). Inside Claude Code:

```
/plugin marketplace add Shoshin23/thinking-skills
/plugin install clearhead@thinking-skills
```

That installs all three skills. Claude will pick the right one based on what you bring to it.

## Install (manual)

If you'd rather drop the skills in by hand, grab the `.skill` bundles in [`dist/`](./dist) and unzip them into your skills folder:

```bash
unzip -o stop-overthinking.skill        -d ~/.claude/skills/
unzip -o think-through-a-decision.skill -d ~/.claude/skills/
unzip -o think-through-an-idea.skill    -d ~/.claude/skills/
```

Or paste the contents of any [`SKILL.md`](./clearhead/skills) into a project's system prompt.

## Repo layout

```
.claude-plugin/marketplace.json   marketplace manifest
clearhead/                        the plugin
  .claude-plugin/plugin.json
  skills/
    stop-overthinking/SKILL.md
    think-through-a-decision/SKILL.md
    think-through-an-idea/SKILL.md
dist/                             pre-built .skill zip bundles
index.html, assets/               the landing page (clearhead.* domain)
```

## Landing page

`index.html` is a static landing page (`http://localhost:8731/` if you're serving locally with `python3 -m http.server`).
