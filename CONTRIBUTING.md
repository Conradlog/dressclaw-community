# Contributing a DressClaw Outfit

Thanks for wanting to share your outfit with the community 🦞👔

## Before you submit

1. **Validate locally** with the DressClaw linter:
   ```bash
   dressclaw lint path/to/your-outfit
   ```
   The PR will be auto-checked with the same linter. If `lint` fails, the PR won't merge.

2. **Test it** on your own OpenClaw:
   ```bash
   dressclaw wear your-outfit --env <required env>
   dressclaw status
   dressclaw strip
   ```

3. **Check memory boundaries.** Your `SOUL.md` MUST include a Memory Boundaries section that namespaces workspace writes under `<outfit-name>/`. Never write to workspace-level files (`USER.md`, `memory/`). See [DressClaw README → Memory Boundaries](https://github.com/Conradlog/dressclaw#memory-boundaries).

4. **No secrets in files.** API keys, tokens, chat IDs → always through `env` variables in `outfit.yaml`, never hardcoded.

---

## How to submit

1. Fork this repo.
2. Create `outfits/<your-github-handle>/<outfit-name>/`.
3. Add your files:
   ```
   outfits/<handle>/<outfit-name>/
   ├── outfit.yaml       # required
   ├── SOUL.md           # required
   ├── README.md         # required — what it does, env vars, screenshots
   └── flows/            # optional
       └── *.lobster
   ```
4. Add one line to [`INDEX.md`](./INDEX.md) under the right category.
5. Open a PR using the submission template.

---

## Quality checklist

Your outfit must meet all of these to be merged:

- [ ] `dressclaw lint` passes with no errors
- [ ] `SOUL.md` declares Memory Boundaries scoped to the outfit name
- [ ] No secrets, API keys, or personal chat IDs hardcoded anywhere
- [ ] All env vars used are documented in `outfit.yaml` → `env` and in the outfit's `README.md`
- [ ] All cron expressions are valid and won't spam (minimum interval 1 minute for alerts, 15 min for polling)
- [ ] Referenced flow files exist in `flows/` and parse as valid Lobster
- [ ] Outfit `README.md` includes: purpose, channels used, required env vars, example output, screenshots (optional but encouraged)
- [ ] License declared (defaults to MIT if omitted)
- [ ] Author handle in folder path matches GitHub username

---

## Review process

1. **Automated lint** runs on every PR (GitHub Actions calls `dressclaw lint` on the changed outfit).
2. **Manual review** by maintainers — we check for spammy behavior, dark patterns, scope creep, and general usefulness.
3. **Merge** — the outfit becomes available in the registry and appears in [INDEX.md](./INDEX.md).

---

## Updating your outfit

Submit a new PR that edits your outfit folder. Bump the `version:` field in `outfit.yaml` (we follow semver). Add a short changelog entry in the outfit's `README.md`.

---

## Removing an outfit

Open an issue titled `[remove] <outfit-name>`. Outfits may also be removed by maintainers if they:
- break with newer DressClaw versions and aren't updated for 6+ months
- violate the Code of Conduct
- contain security issues or leaked secrets

---

## Questions?

Open a discussion in the main [DressClaw repo](https://github.com/Conradlog/dressclaw/discussions) or tag `@Conradlog` in an issue here.
