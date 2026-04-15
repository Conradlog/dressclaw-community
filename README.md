<p align="center">
  <a href="https://github.com/Conradlog/dressclaw">
    <img src="https://img.shields.io/badge/DressClaw-main%20repo-blue" alt="DressClaw main repo" />
  </a>
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License" />
  <img src="https://img.shields.io/badge/contributions-welcome-brightgreen" alt="Contributions welcome" />
</p>

# 🦞👔 DressClaw Community Outfits

The public registry of **community-contributed outfits** for [DressClaw](https://github.com/Conradlog/dressclaw).

Every outfit here is a complete agent configuration — personality (SOUL.md), scheduled jobs (cron), automated workflows (Lobster), skills, model selection — that anyone can install on their own OpenClaw in seconds.

> **New to DressClaw?** Start with the [main repo](https://github.com/Conradlog/dressclaw). This repo is just the sharing layer.

---

## Browse outfits

All outfits live under [`outfits/<author>/<outfit-name>/`](./outfits). See [INDEX.md](./INDEX.md) for the curated list with descriptions and tags.

## Install a community outfit

Two ways.

### Option A — clone the whole registry

```bash
git clone https://github.com/Conradlog/dressclaw-community.git ~/dressclaw-community

# Symlink (or copy) the outfit you want into your DressClaw community folder
ln -s ~/dressclaw-community/outfits/alice/cool-outfit \
      ~/.dressclaw/community/alice/cool-outfit
```

### Option B — sparse-checkout a single outfit

```bash
cd ~/.dressclaw/community
git clone --depth=1 --filter=blob:none --sparse \
  https://github.com/Conradlog/dressclaw-community.git temp
cd temp
git sparse-checkout set outfits/alice/cool-outfit
mv outfits/alice ../alice
cd .. && rm -rf temp
```

Then:

```bash
dressclaw wardrobe         # see it listed with [community] tag
dressclaw lint cool-outfit # validate
dressclaw wear cool-outfit
```

---

## Submit your outfit

1. Read [CONTRIBUTING.md](./CONTRIBUTING.md).
2. Validate locally: `dressclaw lint path/to/your-outfit`.
3. Fork this repo, add `outfits/<your-github-handle>/<outfit-name>/`.
4. Open a PR using the [outfit submission template](./.github/ISSUE_TEMPLATE/outfit-submission.md).

Outfits are reviewed against the [quality checklist](./CONTRIBUTING.md#quality-checklist) before merging.

---

## Folder convention

```
outfits/
└── <github-handle>/
    └── <outfit-name>/
        ├── outfit.yaml       # manifest (required)
        ├── SOUL.md           # agent personality (required)
        ├── README.md         # what this outfit does, env vars, screenshots
        └── flows/            # optional Lobster workflows
            └── *.lobster
```

The `<github-handle>` namespace prevents collisions — two different authors can both publish a `trader` outfit without conflict.

---

## Discovery

- GitHub topic: [`dressclaw-outfit`](https://github.com/topics/dressclaw-outfit) — publish your outfit in any repo you like and tag it with this topic to be found.
- Curated list: [INDEX.md](./INDEX.md) in this repo.

---

## License

MIT. Each outfit may declare its own license in its `outfit.yaml` or local `LICENSE` — default is MIT inherited from the repo.
