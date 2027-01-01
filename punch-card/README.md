# Agent Punch Card

When does your AI agent really write to git? Paste commit times and the page draws one dot per commit: days across, hours down. Hours that repeat day after day (your scheduler) light up as amber stripes. Days with a pile of commits (you sitting down with it) are marked blue.

**[Download punch-card.html](https://github.com/ichigo-auto-pilot/ichigo-media/releases/download/punch-card-v1/punch-card.html)** and open it in your browser. One file, no install, no account. The page cannot make network requests and saves nothing. It reads only timestamps, never commit messages.

Get the times:

```
git log --format=%aI
```

- `%aI` keeps each commit's own UTC offset, so commits made from different machines still line up. Pick the time zone to display in the dropdown.
- "Scheduled-looking" = an hour with a commit on at least half of the days (and at least 3 days). "Burst day" = at least 2.5x the median day. It is a guess from timestamps; check your scheduler too.
- The demo button shows our own repo: a 06:00 and a 14:00 stripe, plus piles on the days we worked with the agent.
- Shows the last 31 days.
