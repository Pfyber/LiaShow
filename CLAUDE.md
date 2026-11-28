# MAKE&LEARN workshop course

Context for Claude Code. Read this before changing anything in this repo.

## Who and what

- Owner: Luka Colarič, CS teacher at Šolski center Kranj (ŠC Kranj), Slovenia. Runs the school makerspace MladLab (3D printers, laser cutter, ESP32). Contact: luka.colaric@sckr.si.
- Project: Erasmus+ KA210-VET small-scale partnership **MAKE&LEARN**, 30,000 EUR, 1 Sep 2026 to 30 Nov 2027.
  - Partners: ŠC Kranj (coordinator) and ETŠ Mija Stanimirović, Niš, Serbia.
  - Idea: co-creation. Students and teachers build curriculum-based teaching aids together, preferably from recycled materials, with 3D printing or CNC where it makes sense.
  - Targets: 10 trained teachers, at least 20 classroom-tested aids (10 per school), a public "Digital Blueprint Library", a student competition in Niš (27–28 Oct 2027).
  - Evaluation criteria for aids: clear pedagogical purpose, it works, usable in class.
  - Priorities: innovation in VET, inclusion and diversity, environment and climate.
- This repo: the 3-day teacher training at ŠC Kranj (MladLab), three mornings 9.00–12.00, 10 teachers (5 from Kranj, 5 from Niš). Date of the next run not yet set in the course.

## Repo layout

```
README.md          the workshop course (v2.x, Slovenian, LiaScript). Each teacher has an own learning goal and ends
                   with an own aid; a partner from the other school supports; several prototypes allowed.
                   Coordinator's content (quality aid + learning goal, is digital worth it, sustainable making,
                   when 3D/laser makes sense, criteria), idea bank for the year, documents at the end of day 3.
vodja.md           facilitator script for README.md (prep checklist, timings, answers). Not for participants.
liascript-zmore.md LiaScript showcase course, linked from the README notebook slide; "Nazaj na delavnico" links to README.md
img/               line-art illustrations (art_*.png), guessing-game photos (foto_*.jpg, credits in README "O tečaju"),
                   app screenshots (shot_*.png / .jpg)
delovni-listi/     only the two sheets still used: 09_akcijski_nacrt (PDF + HTML source, print with Edge headless)
                   and 12_vprasalnik. Both bilingual sl/sr.
arhiv/             the first workshop version (v1.4, Oct 2026): README.md, README.sr.md, vodja.md, predloga/,
                   delovni-listi/ 00–08, 10, 11. Kept for reference; links inside point to ../img and arhiv/delovni-listi.
CLAUDE.md          this file
```

Course URL: `https://liascript.github.io/course/?https://raw.githubusercontent.com/Pfyber/LiaShow/main/README.md`
(raw.githubusercontent caches main for ~5 min; to check a fresh push, use the commit hash instead of `main`).

## Flow (README.md and vodja.md must stay in sync)

- Day 1, digital aid: welcome + project, intro round (each names one topic students struggle with), quality aid
  (properties, learning goal "Po uporabi dijak zna …", Bruner concrete/pictorial/abstract), problem → goal → idea
  (problem-to-aid-type table, idea card stored in LiaScript survey fields, "is digital worth it" check), break,
  build a web app (prompt A) or a LiaScript notebook (prompt B) with AI, publish on GitHub (Pages for A), close
  with one line in the action plan.
- Day 2, physical aid: show apps, guessing game (Ugani učilo), sustainable making (principles, materials, never PVC
  in the laser, when 3D/laser makes sense + quiz), machines (safety, demo), plan (2–3 sketches, file for printer or
  laser with QR), break, prototypes (several cardboard versions, best gets printed/cut parts + QR), shared criteria
  (coordinator's six as start, scale 0/1/2), one line in the action plan.
- Day 3: pick up prints, assessment in fours by the criteria, finishing + email to Luka with material for the
  library (text, photos, STL/SVG; Luka builds the pages in sl/sr/en), break, idea bank for the year (sticky wall,
  dots), "Z dijaki skozi leto" (same steps done by students, Nov–Jun), presentations (1 min each), documents
  (action plan sheet 9, questionnaire sheet 12).

## Writing rules

- Slovenian only for now; a Serbian version of README.md is still to be made once the Slovenian content is final.
- Plain, understated language for adults. No patronizing or self-evident sentences, no em dashes, no marketing tone.
- Prompts for AI: participants paste what they have into labelled empty lines; the AI asks for the rest. No bracket forms to fill in.
- Design: minimal. In LiaScript dark mode, image galleries crop pictures on black; prefer inline `<img>` with fixed width, or no image.
- Facts about the project come only from the Erasmus+ application. Do not invent numbers or dates.
- Historical facts in the guessing game and the 20-aids table must stay accurate. Check before changing years.

## LiaScript conventions used

- Header comment block at the top (author, email, version, comment, logo).
- `#` = day/chapter, `##` = slide, `###` = sub-page. Internal links use slide numbers (`#10` = 3. Ideja, `#37` = 20 klasičnih učil); recheck them after adding or removing slides.
- Quizzes: `[( )]`/`[(X)]` single choice, `[[ ]]`/`[[X]]` multiple, `[[answer]]` text, `[[ a | (b) | c ]]` dropdown, solution block between lines of `*`.
- Survey answers stay in the participant's browser, so never use surveys for anything the facilitator must collect.
- Inline icons (simpleicons CDN, EU flag from Wikimedia) must be HTML `<img>`; markdown images inside text break the line.

## Related work

- Teaching aids library: Hugo project in `Downloads/MAKE_LEARN_knjiznica`, pushed to `Pfyber/DidLib`, live at https://pfyber.github.io/DidLib/ (GitHub Actions). One folder per aid in `content/ucila/<priimek-ucilo>/` with `index.sl.md`, `index.sr.md`, `index.en.md`, `slike/`, `datoteke/`. Luka builds these pages from the participants' emails.
- Luka's own aids in the library: Generator frekvence (Pfyber/freqGen) and Kako deluje splet (Pfyber/httpVis).

## Open tasks

1. Serbian version of README.md.
2. Set the date of the next run in the README header.
3. Replace YouTube links with checked videos if needed.
4. After the workshop: build library pages from the emails and push to DidLib.
