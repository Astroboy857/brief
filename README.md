# Brief: the news in ten minutes

An iPhone news app built for people who've stopped reading the news because it wears them out. Each morning, Brief gives you a short **daily dose**: five stories, each summarized neutrally from several outlets, then **one small action** you can take about something near you. Then it tells you you're caught up, and stops.

**Status:** in development, preparing for App Store release. The source code is private for now; this page covers what the app does and how it works.

<table>
<tr><td><img src="screenshots/today.png" width="250" alt="Today's dose"></td><td><img src="screenshots/story.png" width="250" alt="A story in three sentences"></td><td><img src="screenshots/action.png" width="250" alt="Today's action"></td></tr>
<tr><td align="center"><sub>Today's dose</sub></td><td align="center"><sub>A story in three sentences</sub></td><td align="center"><sub>Today's action</sub></td></tr>
</table>

<sub>Captured in the iOS Simulator using the app's built-in sample stories. The events shown are not real.</sub>

## The problem

News apps are built to keep you scrolling. Many people respond by avoiding the news altogether, then feel uninformed and powerless. Brief is the opposite of an endless feed: a fixed amount of news, a clear finish line, and a way to do something about it.

## What it does

- **A daily dose of five stories**, picked from stories covered by several outlets
- **Neutral three-sentence summaries**, with every source linked so you can read the originals
- **A source mix** that always keeps outlets from the left, center and right
- **Content notes** before difficult stories
- **One Action:** a small, local thing to do (with a call script when that helps). You can mark it done, skip it or save it
- **An energy check-in:** on rough days, choose "only my one thing" and get a lighter dose
- **No streaks and no guilt:** coming back after a few days off gets a welcome back, not a count of missed days
- **Brief Plus** (optional subscription): stories read aloud, short background on each story, and control over which outlets you see. Everyone gets the same five stories; Plus adds depth, not more news.

## How it works

**The app.** The logic that assembles each dose (choosing stories, balancing sources, matching an action to your city) lives in a separate Swift package with 77 unit tests, kept apart from the SwiftUI interface.

**The summary server.** A small TypeScript service on Vercel sends each story's articles to Claude and gets back three neutral sentences. The AI key stays on the server and is never shipped in the app. The server:
- caches each summary, so every reader of a story shares one summary and one AI call
- rate-limits requests and caps daily AI spending
- rejects any summary that takes a side ("residents should oppose…") and falls back to the next story
- is covered by 13 tests

## Built with

Swift · SwiftUI · Swift Package Manager · AVSpeechSynthesizer · StoreKit 2 · TypeScript · Node.js · Vercel · Claude API

## Design choices

- It looks like a newspaper front page, not a social feed: a serif masthead, serif headlines and a dateline.
- Five stories is the cap for everyone. The paywall sells depth, never volume.
- Upgrade prompts are rare and respectful: never during a dose, at most weekly, and they stop after two "Not now"s.
- AI-written summaries carry a note that they can contain mistakes, with the original articles one tap away.
