# Scope Lab — decompose & estimate (Lean Agile Ninja)

An online workshop tool for remote groups: break a big initiative down and estimate it together, live. Groups work in parallel on the same case. Lean Agile Ninja look: black + yellow (#fadd10), Poppins.

**Languages:** Polish and English. Use the PL / EN switch in the header. The app starts in the browser's language and remembers each person's choice. A session created in Polish starts with the Polish case and Polish role names; the facilitator can edit both. Technique names (Impact Mapping, Magic Estimation, Wide-band Delphi) stay in English in both languages.

Three techniques, run in order or as separate modules:

1. **Impact Mapping**: a live board, like a Mural board, where everyone in the group adds and edits notes at the same time. It has four columns: Goal (Why) → Actors (Who) → Impacts / actor goals (How) → Deliverables (What). Links between notes are drawn as arrows. Each note shows its author.
2. **Magic Estimation**: three rounds, led by the group moderator.
   - *Round 1, silent sorting:* deliverables are dealt randomly to the people in the group. Everyone places their cards in size columns (XS, S, L, XXL by default). The moderator hides the estimates, then shows them.
   - *Round 2, challenge:* everyone can leave hidden "I see it as …, because …" opinions on any card. The moderator then shows them.
   - *Round 3, agree:* the group talks through the cards and drags them to their agreed final size. Then the moderator finishes the round.
3. **Wide-band Delphi**: the group goes through the deliverables one by one. Everyone estimates every deliverable: min / most likely / max man-days of work for their competence (Developer, Mobile engineer, QA, Architect, Security, or a role they type in). This is the effort the competence needs, not necessarily that person's own share or future work. Estimates stay hidden until the moderator shows them. A value is highlighted **red** when estimates of the same role differ by more than the threshold (30% by default).

   The forecast has one row per role, with no averaging and no PERT. A role with a single estimate is filled in automatically; where a role has several, the moderator clicks **Use** on the estimate the group agrees on, corrects it by hand if needed and saves the forecast. "Estimate again" starts another Delphi round and keeps the previous numbers for reference.

The **Summary** tab shows the impact map as an outline, plus, for each deliverable, the saved forecast: min / most likely / max man-days per role, with sums per deliverable and in total. You can export it as CSV.

## Files
| File | Purpose |
|---|---|
| `index.html` | the whole app (vanilla HTML/JS, no build step) |
| `firebase-config.js` | your Firebase web config (empty = demo mode) |
| `database.rules.json` | Realtime Database rules for the `scopelab/` path |
| `.nojekyll` | serve files as they are on GitHub Pages |

## Setup: GitHub Pages + Firebase Realtime Database
1. **Firebase:** in the [Firebase console](https://console.firebase.google.com/), create a project, or reuse an existing one: the app only uses the `scopelab/` path, so it does not touch other data. Then:
   - **Build → Realtime Database → Create database** (for example in `europe-west1`).
   - **Realtime Database → Rules:** paste the rules from `database.rules.json`. If the database already has rules for other apps, add the `scopelab` block next to them.
   - **Project settings → Your apps → Web app (</>)**: copy the config into `firebase-config.js`, including `databaseURL`.
2. **GitHub Pages:** push this folder to a GitHub repository, then turn on **Settings → Pages → Deploy from a branch → `main` / root**. The app runs at `https://<user>.github.io/<repo>/`.

Without a config the app runs in **demo mode**: data stays in one browser. To rehearse, open group links in other tabs: each tab is a different participant.

Firebase web API keys are not secrets. Access is controlled by the rules. The rules let anyone who knows a 5-character session code read and write that session, which fits workshops. Don't put confidential data in a case.

## Running a workshop
1. On the home page, pick a format (full flow or one module) and the number of groups, then **Create new session**. You land on the facilitator dashboard. Keep its link: it is your facilitator key.
2. **Case & settings:** edit the case (`**bold**` works), modules, T-shirt sizes, Delphi roles and the highlight threshold.
3. Share the session code or link. Participants type a name, pick a role and pick a group. You can also send each group its own link. The first person to join a group becomes its moderator (★). You or the moderator can hand the role to someone else.
4. Move groups between stages from the dashboard (one group or all), or let each group's moderator do it. **Open** a group to see it as facilitator, with moderator powers and the right to edit the Delphi final table. **Join as participant** in a tab lets you take part yourself.
5. The dashboard shows each group's progress and its total of saved Delphi estimates.
6. **End session** (the Session card at the bottom of the dashboard) closes the workshop: groups see only their read-only summary, which they can still export, and nobody new can join. **Reopen session** undoes it.
7. **Delete session** removes the session and all group work for good. You can do it from the dashboard or with × next to a session under **Your sessions** on the home page. Only a browser that holds the facilitator key can delete a session. Export the CSV summaries first if you need them.

Ending a session is enforced by the app, not by the database rules. The rules still let anyone with the code write to the session.

## Data model (`scopelab/{CODE}`)
```
title, lang, createdAt, caseText, modules[], sizes[], roles[], threshold, facKey
endedAt (set while the session is ended)
groups/{gid}/
  name, stage, moderator
  people/{pid}: name, role, seen, joined
  nodes/{id}: type (goal|actor|impact|deliv), text, parent, x, y, by, at
  magic: round, vis/{round}, locked, owner/{d}, est/{d}: size, by,
         dis/{d}/{pid}: size, note, final/{d}: size
  delphi: current, vis/{d}, round/{d}, est/{d}/{pid}: role, o, m, p,
          hist/{d}/r{n}, final/{d}: rows[role, o, m, p, note], at, by
```
