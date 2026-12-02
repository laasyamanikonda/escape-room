# Overtime Workstation

A live escape room set in a fictional office, with a retro Windows 95-style "workstation" that ties the
physical puzzles together. Players are unpaid interns stuck on mandatory overtime. They can't clock out
until they've solved every task on the company computers.

Built with plain HTML, CSS and JavaScript: no frameworks, no build step, and it runs fully offline.

**[▶ Play the live demo](https://laasyamanikonda.github.io/escape-room/)**

## Photos & Video

<!--
  Add files to the media/ folder, then uncomment the lines you need.

  ![The file room wall of posters](media/posters-wall.jpg)
  ![Coffee station](media/coffee-station.jpg)
  ![Stamping ritual](media/stamps.jpg)
  ![The workstation desktop](media/desktop-screenshot.png)

  Video: link to the file, or drag the .mp4 into GitHub's README editor to get an inline player.
  [Watch a full playthrough](media/playthrough.mp4)
-->

## How It Plays

The team splits across two rooms:

- **Computer room:** two interns, each on their own laptop.
- **File room:** everyone else, working the physical puzzles.

Each laptop shows **only half of every clue**. The two computer interns have to piece their halves
together and talk with the file room to get anywhere. Communication is the core mechanic.

1. **Clock in.** Each laptop opens on an overtime notice, picks *Intern 1* or *Intern 2*, and starts a
   short countdown while the rest of the team leaves for the file room.
2. **Solve three tasks, in any order.** Each one unlocks a letter and a timestamped log entry.
3. **Clock out.** Enter the four letters, ordered by their timestamps, into `Clock_Out.exe` to win.

## The Puzzles

| Task | On the computer | In the file room | Unlocks |
| --- | --- | --- | --- |
| **Wall of Inspiration** | A split memo with riddles pointing to four corner posters | Stretch string between the four posters to form an X; read the word where the lines cross | A letter |
| **Break Room Orders** | A split coffee receipt, read aloud | Identify cups by smell and add each order's add-in; the one cup that gets creamer reveals a letter | A letter |
| **Onboarding Ritual** | A split pamphlet about "leaving a mark" | Each player stamps a letter on a finger; linking hands spells a password that opens a locked file | A letter |
| **HR Message** | A cheeky bonus question from HR | — | The final letter |

## Features

- **Two-player split clues:** each piece of content is tagged for Intern 1, Intern 2, or both.
- **Hint system with time penalties:** every hint adds one minute to that laptop's stopwatch. Hints are
  tiered, from gentle nudges to the full answer.
- **Authentic desktop feel:** draggable and maximizable windows, a Start menu, a taskbar clock, a
  notepad for tracking answers, and a few jokes (an empty Recycle Bin, a Shut Down button that refuses).
- **Saved progress:** state is stored in the browser, so an accidental refresh loses nothing.
- **Game-master controls:** keyboard shortcuts to reset between teams or fix a wrong intern pick.
- **Content separated from logic:** all text, answers and hints live in one config file, so the room can
  be re-themed without touching the game code.

## Tech

| File | Purpose |
| --- | --- |
| `index.html` | Page structure |
| `styles.css` | Windows 95 visual style |
| `config.js` | All game content: clues, answers, hints, and which intern sees what |
| `app.js` | Window manager, intro flow, answer checking, hints and stopwatch, saved state |

## Running It

Open `index.html` in a browser on each laptop. No server or internet connection is needed.

**Game-master shortcuts**

| Action | How |
| --- | --- |
| Reset a laptop between teams | Open `index.html?reset`, or press **Ctrl + Alt + R** |
| Switch a laptop between Intern 1 and 2 | **Ctrl + Alt + I** (progress is kept) |

The two laptops run independently, so reset both before each new team.

> **Spoiler note:** the answers are readable in `config.js`. This public version is a demo; change the
> letters and passwords before running a real game.
