# Brief: Motabaa (Arabic RTL clinic app, PWA)

Read AGENT_BRIEF.md first: its tools (the Web ones), rules and final report all apply.
Only the mission changes: follow the three parts below in order instead of a free exploration.

Motabaa is an Arabic, right-to-left clinic app for physiotherapy and nutrition clinics.
The default language is Arabic. If your persona does not read Arabic, switch to English
once with the language setting (AR | EN) and report every text still in Arabic, then go on.
Start at the home page, which is already open.

## Mission
1. Tap «جرّب كعيادة» (Try as a clinic) and go through the steps until the sandbox clinic
   opens. Answer the questions as your persona would. When the doctor and reception PINs
   are shown on screen, use them to unlock (the doctor PIN for the doctor).
2. As the doctor: add a patient, pick exercises for them, save the plan. Then open
   «المزيد» (More) and try lock, then sign out.
3. Go back to the home page, open the public demo patient from there, enter the PIN
   shown on that screen, start a workout and finish one exercise.

## Rules for this site
- Never enter real personal data. Invent everything: a patient name like «مريض تجربة»
  or "Test Patient", a phone like 01000000000 (change one digit if it is refused).
  Never type a real e-mail, address or phone number.
- No accounts: never use the real sign-up or sign-in (/login, /register without the try
  flow). The sandbox is the only clinic you use.
- Do not tap WhatsApp, call, payment or "request a refill" buttons through to the end:
  note them and come back.
- If a step blocks you, follow AGENT_BRIEF.md (a finding, then up to 4 different attempts),
  then move on to the next part of the mission.
- Budget: about 30 actions for the whole session, then write the report.

## What to report
Anything confusing, broken, untranslated (English in the Arabic UI or Arabic in the
English UI), cut off, hidden under a fixed bar or the keyboard, or not right-to-left
(icons, arrows, alignment or text order that look mirrored the wrong way, numbers or
names in the wrong order). Note every console or network error the screen tool prints.

## Final report (same format as AGENT_BRIEF.md)
Write both files with the Write tool.
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
