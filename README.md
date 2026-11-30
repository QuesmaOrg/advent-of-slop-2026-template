# My Advent of AI Slop 2026

A template for [Advent of AI Slop](https://advent-of-slop.quesma.com): one small web app a day, 1 to 24 December
2026, built with any AI tool and published on your own GitHub Pages. One repository for all days, a folder per day.

## Once

1. **Use this template** (the green button above). Owner: you. Name: `advent-of-slop-2026`. Visibility: public.
   Or, with the GitHub CLI:
   `gh repo create advent-of-slop-2026 --template QuesmaOrg/advent-of-slop-2026-template --public --clone`
2. Switch on publishing: **Settings > Pages > Source: GitHub Actions**, or, inside the clone,
   `gh api -X POST "repos/{owner}/{repo}/pages" -f build_type=workflow`.

## Each day

1. Open the day's door on the [calendar](https://advent-of-slop.quesma.com) and read the idea.
2. Paste the line shown behind the door into a terminal, where you keep your projects. For day 3:
   `git clone https://github.com/<you>/advent-of-slop-2026.git ; cd advent-of-slop-2026 && { cd day_03 || { cp -r vite_starter_pack day_03 && cd day_03 ; } ; } && claude`
   It starts `day_03` from the starter, unless it exists, and opens Claude Code in it. Use your own agent in place
   of `claude`. Once you have the repository, git says it already exists; on a new day, `cd` says `day_03` is
   missing before it is made. Both are expected.
3. Tell your agent what you want to build. Details for it are in [AGENTS.md](AGENTS.md).
4. Push to `main`. A minute later the page is at `https://<you>.github.io/advent-of-slop-2026/day_03/`, and
   `https://<you>.github.io/advent-of-slop-2026/` lists all your days.
5. On the day's page of the calendar, press **Submit**.

If a "Publish" run failed, the **Actions** tab says which day and why. After fixing it, push again, or press
**Re-run all jobs**.
