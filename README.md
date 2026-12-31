<a href="https://quest-rotation.pages.dev/"><img align="right" width="82" alt="QuestRotation" src="https://raw.githubusercontent.com/mkito89/quest-rotation/main/docs/assets/questrotation-icon-512.png"></a>

## Hi, I’m mkito89

I wanted to spend more of my game nights playing and less time scrolling through my library. That’s how I ended up building **[QuestRotation](https://github.com/mkito89/quest-rotation)**, a free Windows app that helps you decide what to play.

[Get it on the Microsoft Store](https://apps.microsoft.com/detail/9NTW8QHRF2SW) · [Watch the trailer](https://quest-rotation.pages.dev/#demo) · [Try the portable beta](https://github.com/mkito89/quest-rotation/releases)

### A small design choice I care about

Every challenge has two buttons, **Done** and **Next time**. Both let you finish a session. Only completed challenges earn XP. If your plans change halfway through a game night, you can still wrap up the session and keep the progress you made.

### Inside the app

| What I worked on | Where to look |
| --- | --- |
| Picking games from your library and weighting challenges by difficulty, feedback and recent play | [Rotation logic](https://github.com/mkito89/quest-rotation/blob/develop/v2/V2/web/engine.js) |
| Hosting the web interface in a C# Windows Forms app with WebView2 | [Desktop window](https://github.com/mkito89/quest-rotation/blob/develop/v2/V2/QuestRotationWindow.cs) |
| Calculating per-game progress from local session history | [Game Mastery](https://github.com/mkito89/quest-rotation/blob/develop/v2/V2/web/mastery.js) |
| Checking what happens when you undo a challenge, restart the app or play past midnight | [Tests](https://github.com/mkito89/quest-rotation/tree/develop/v2/V2/tests) |

**What game would you bring back into your rotation?** I’m especially interested in challenges that only make sense to someone who plays that game. [Share an idea on Discord](https://discord.gg/V7kdTdmUNq).
