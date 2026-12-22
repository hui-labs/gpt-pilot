<h1 align="center">Gpt Pilot - Browser Automation App on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0a65c2?style=flat" alt="Release 2026"></p>

<p align="center"><i>Gpt Pilot - browser automation, task runner, Windows app, web scraping</i></p>

<p align="center"><img src="./assets/cover.png" alt="Gpt Pilot on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://hui-labs.github.io/gpt-pilot/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A QA lead at a mid-sized e-commerce company, using Gpt Pilot for about eight months to run repeatable browser checks and pull competitor pricing data without writing scripts from scratch.

## Opening question

> Q: What does a normal day with Gpt Pilot actually look like for you?

Most mornings start with a task file I wrote the week before, run against the live site. Gpt Pilot opens a real browser session, follows my written steps, and dumps the results into the output pane. I skim the log, fix one or two selectors, and move on. It is closer to proofreading than programming.

## On the workflow

> Q: How do you start a new task in Gpt Pilot?

I open the Task Editor and write the steps in plain language first, then tighten them into concrete actions. The step preview panel is where I catch nonsense before running anything. I keep each task under fifteen steps. Longer than that and a failure halfway through is annoying to diagnose.
​
> Q: What happens in the middle of a session when something breaks?
​
The live browser view is the whole point. When a step stalls, I pause the run, look at the actual page in the session window, and patch the selector in the Task Editor. The run history keeps the failed attempt, so I can compare what changed. No restarting from the top.
​
> Q: How do you finish and hand results to someone else?

I export the run log and the captured data from the Results panel, usually as CSV plus a short text summary. The schedule tab lets me attach the task to a recurring run so the report shows up without me. That export is what my manager actually reads.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Step granularity | smaller is better, always |
| Selectors | worth learning early |
| Wait timers | best kept at defaults |
| Long tasks | overrated, split them |
| Run logs | read them, not just the output |

## Closing question
​
> Q: What would you tell someone starting with Gpt Pilot today?

Write your first task with the pause-on-error toggle on, and leave it on for the first month. Watching exactly where a run stops teaches you more about how the browser session behaves than any documentation. I turned it off too early and spent a week guessing.

## Notes

Gpt Pilot is a product name used here for identification. Browser automation interacts with third-party sites, so check their terms of use. Features and behavior may change between versions.

<!-- m:fe30cf34e6 -->
