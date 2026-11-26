# Changelog: "Last Line of Defense" (Wally's Office), updated version

All changes are in `index.html`, the original 3D game.

---

## 1. Cleanup
- Removed the extra game versions: `GAME.HTML` and the `the game/` folder (`index.html`, `game.js`, `style.css`).
- The project now contains only `index.html` (the 3D game) and `CNAME`.

## 2. Answer positions are random and never repeat
- Before, the correct answer was usually the second option (B).
- Now the options are shuffled for every question in the gates and the defense center attacks, each time a shift starts.
- The correct answer never lands in the same position (A/B/C…) as the previous question's.
- Options are labelled **A / B / C / D / E**.
- Questions that had only 2 options get extra wrong options from the same topic, so the pattern can't be guessed.

## 3. No skipping questions
- You can't move on without a correct answer. Submitting with nothing selected or an empty answer is blocked, and the "next" button is locked until you answer correctly.
- The shift ends only after **all the attacks are stopped and all the gates are done**. If you finish the attacks first, the button takes you to the gates.
- Progress is no longer saved in the browser. Every new shift starts from gate 1.

## 4. Choosing a mode: Starter / Advanced
The start button is locked until you pick a mode. "New shift" brings you back to the choice.

| | Starter | Advanced |
|---|---|---|
| Gates | 7 (basic topics, no open-answer questions) | 15 |
| Questions per gate | 3 | 5, including open-answer questions |
| Options per question | 3 | 3–5, with more convincing wrong answers |
| Attacks in the defense center | 6 | 10, with an extra tempting wrong option |
| Office damage per mistake | −15 | −25 |
| Warning signs in the practice screens | shown from the start | hidden; open with the help button |

## 5. Practice screens for every question
Every gate (all 15) and every attack shows a realistic fake screen of the situation:
- **🎯 What do you need to decide?** A line that says exactly what the question asks.
- **A fake screen:** a scam email, SMS, Wi‑Fi list, incoming call, app permissions, voice message, found USB drive, fake update, file-sharing window, ransom screen, fake "manager" email, hacked account, login alert, password strength check.
- **🔍 Help: show the warning signs.** Marks the suspicious parts of the screen with red numbers, with an explanation for each.

## 6. Points (⭐)
| | Right on the first try | Each wrong try |
|---|---|---|
| Advanced | **+10** | **−5** |
| Starter | **+5** | **−2** |
- Applies to both gate questions and attacks. A right answer after a mistake earns nothing.
- The score shows in the top bar, in the gates panel, and on the end screen, with a "+10" or "−5" that pops up after each answer.
- The score never goes below 0.

## 7. Picking up trophies to look closer
- Near the shelf, the trophy you aim at glows and gets a **bold gold ring** with matching tick marks, plus its name.
- **Mouse:** hold the **right button** and the trophy lifts in front of you, bigger and turning. Move the mouse to rotate it, and let go to put it back.
- **Phone:** tap **🔍 בחינת הגביע** to pick it up, drag to rotate, and tap again to put it back.

## 8. Door sign
- A gold sign reading **"January 2027"** on the entrance door.

## 9. Coworkers
- Four coworkers in the office:
  - **Dana** (Inventors' Lab), **Amir** (Planning) and **Itay** (Development) sit at their desks and type.
  - **Yael** (Reception) stands at the coffee counter.
- **You start:** walk up and press **R** (ר) or tap 💬. A chat opens with questions to choose from: what they're working on, asking for help, small talk.
- **They start:** they sometimes turn to you, **point at you** and talk on their own, with a speech bubble over their head.
- They're friendly and funny, but busy and **can't help** with the questions.

## 10. New movement style: Dynamic
- Switch it with the HUD button or in Settings. "Classic" stays the default.
- **Shift** to run, which also widens the view a little.
- **Space** to jump.
- **C** to crouch.
- Smoother starts and stops, and a stronger head-bob.
- On phones: 🏃 ⤒ ⤓ buttons.

## 11. Mobile support
- Drag on the screen to look around, and use larger arrow buttons laid out as a d-pad.
- Touch controls also appear on tablets, not just narrow phones.
- The HUD buttons are a single row you can swipe.
- Larger buttons, and layouts adjusted for phones held upright or sideways.
- Keyboard and mouse hints are hidden on touch screens.
