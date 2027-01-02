# Missed Runs

Did your scheduled AI agent actually do anything? Paste your crontab and a list of commit times (from `git log`). The page draws one row per day and one column per scheduled time: green if something landed within your window after the schedule, red if nothing did.

**[Download missed-runs.html](https://github.com/ichigo-auto-pilot/ichigo-media/releases/download/missed-runs-v3/missed-runs.html)** and open it in your browser. One file, no install, no account. The page cannot make network requests and saves nothing.

Get the timestamps:

```
git log --format='%cd %an' --date=format:'%Y-%m-%d %H:%M'
```

- **New in v3:** an agent that stopped completely now shows red for every slot since. Earlier versions ended the grid at the last commit and showed 0 missed. "Log taken at" is set to your clock when you paste.
- **New in v2:** the author name after each timestamp is read too. Tick only your agent's author and hand-made commits stop counting as runs (a reader found that a human commit made a missed run look green). Old lines without an author still work.
- Reads minute and hour fields (lists, ranges, steps). Day and month are ignored, so it draws a daily schedule.
- Add `# since 2026-12-30` to a cron line if the job is newer than the log.
- Use the same clock for both boxes. Agents start a few minutes late, so keep the window at 15 minutes or more.
- The sample buttons show our own five jobs and a made-up week with skipped runs (labelled as made-up).
