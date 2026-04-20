# OpenClaw Registry

Curated skill registry for [OpenClaw](https://github.com/snoips/openclaw) / [LocalClaw](https://github.com/snoips/localclaw).

`skills.json` lists community skills LocalClaw can install in one click from the Config panel (Phase C.1+).

## Submitting a skill

Open a PR adding an entry to `skills.json`:

```json
{
  "id": "kebab-case-id",
  "name": "Human-readable name",
  "description": "One sentence.",
  "author": "github-handle",
  "version": "0.1.0",
  "repo": "https://github.com/you/your-skill",
  "install_from": "https://github.com/you/your-skill/archive/main.tar.gz",
  "skill_subdir": "your-skill-main",
  "tags": ["relevant", "tags"]
}
```

**`skill_subdir`** is the path inside the extracted tarball that contains `SKILL.md` + `skill.py` (or `skill.sh`). For a single-skill repo with files at the root, it's typically `<repo>-main/`. For a monorepo where the skill lives at `skills/<name>/`, it's `<repo>-main/skills/<name>/`.
