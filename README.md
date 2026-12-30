# FocusFlow

[Open FocusFlow](https://joshua12312617.github.io/focusflow/) to run a Pomodoro timer alongside a task list. The app runs in a browser with plain HTML, CSS and JavaScript.

[![A paused focus session with 18 minutes and 7 seconds remaining, alongside the task list and daily progress](docs/focus-session.png)](https://joshua12312617.github.io/focusflow/)

## Try a one-minute session

1. Add a task and press **Enter**.
2. Open **Settings**, set **Focus session** to 1 minute and save.
3. Choose **Start focus**. The browser tab shows the countdown while you work.
4. When the timer reaches zero, **focus sessions today** increases by one. In **Focus** mode, double-click an unfinished task's title to credit a session to that task.
5. Choose **Short break** or **Long break** and press **Start break**. Breaks start manually. Set the focus duration back to 25 minutes in **Settings** when you finish the trial.

The daily counter updates automatically when a focus timer finishes. Task counts are manual, so you can decide which task to credit. Mark a task complete using the circle beside it.

## Timer controls

| Control | Effect |
| --- | --- |
| Start / Pause or `Space` | Toggle the timer when focus is outside inputs, buttons and the settings dialog |
| Reset | Restore the full duration for the current mode |
| Skip | Move from focus to a short break, or from either break back to focus, without logging a session |
| Settings | Change focus (1–90 min), short break (1–30 min) and long break (1–60 min). Defaults are 25, 5 and 15 minutes. |

## Run locally

Open [index.html](index.html) in a modern browser or serve the repository root with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Visit <http://127.0.0.1:8000/>. No build or package installation is required.

## What survives a reload?

Tasks, settings and the daily count are stored in `localStorage`. A running countdown ends when you reload or close the page. Use the same browser profile and address to return to your data. The live demo and a local copy have separate storage, and clearing site data removes the saved entries.
