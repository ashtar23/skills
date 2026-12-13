# My notes on this fork

My fork of [benjitaylor/skills](https://github.com/benjitaylor/skills). I only use `stageshow/`.
My dotfiles (claude role) clone it to `~/Developer/skills` and symlink
`stageshow/` to `~/.claude/skills/stageshow`. That clone is the only copy, so don't
also run `npx skills add` for this skill.

## Sync upstream

```sh
cd ~/Developer/skills
git fetch upstream
git switch main
git merge upstream/main     # fix any conflicts in my references/ notes
git push origin main
```

Then `npm install` in `stageshow/` if `package.json` changed.

## My corrections

When I correct a Stageshow demo and want it kept, the rule goes into
`stageshow/references/`, in the file it belongs to (or a new one), with a short
reason. The author's advice: "Once a note is in the skill, every demo after it gets
it for free." Each rule in `references/` gives its reason, so mine should too. Commit
it here on `main`. Never push or open PRs against benjitaylor/skills.

## Setup

- Playground: `cd stageshow && npm install && npm run dev`, then open
  http://stageshow.localhost:1355
- Filming (`scripts/film.mjs`, `jumps.mjs`, `layout.mjs`) needs `playwright-core`
  (a devDependency) and Google Chrome (in my Brewfile), or `CHROME_PATH`. No ffmpeg.
