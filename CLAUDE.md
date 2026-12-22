# إنجاز (Enjaz) — project notes for Claude

Arabic (RTL) school-management web app for a Saudi school principal. The owner is
non-technical and talks to Claude in Arabic; answer in Arabic, start every line with
an Arabic word (the Claude app aligns paragraphs by their first strong character),
avoid tables/code blocks in replies to him.

## Where things live
- `claude-version/` — the app as it runs today as a Claude artifact
  (https://claude.ai/artifact/Gfi6fnDmvi2W4jx42m9ehV). Single `index.html` (vanilla JS,
  no build step) + vendored pdf.js (`pdfjs.min.js`, `pdfjs.worker.min.js`, legacy build,
  served as ES modules). Keep this folder as the reference implementation.
- `web/` — standalone version (GENERATED, do not edit by hand): built by
  `python3 tools/build_web.py` from `claude-version/index.html` + `web-src/`
  (`firebase-shim.js` emulates `claude.use(...)` on Firebase v10.14.1 from gstatic CDN,
  shows the email/password login gate, sets `window.ENJAZ_AUTH`; `config.js` holds the
  Firebase config + `STORAGE_ENABLED` flag). Hosted on Cloudflare Workers static assets (`wrangler.jsonc` → `./web`), URL https://enjaz.enjazt.workers.dev (add any new domain to Firebase Auth authorized domains).
  Firebase project: enjaz-d0d3b (Spark for now: Storage disabled → evidence inline ≤650KB
  or links). Security rules in `firebase/` (owner pastes them in the console).
  Setup steps for the owner: `docs/firebase-setup.md`.
- Workflow: edit `claude-version/index.html` → run build → test both (Claude version
  directly; web version via a local server + mocked Firebase modules routed in
  Playwright) → commit both → push main. Optionally republish the Claude artifact
  (slug 7ee0aba8-6da6-4334-b19c-1a3a10380d40) from claude-version/.
- Shared code hooks for web (inert inside Claude): `window.ENJAZ_WEB`, `ENJAZ_READY`,
  `ENJAZ_AUTH` (roles from `users/{uid}`; prefs shows `usersCard()`), `ENJAZ_BLOB_URL`,
  `ENJAZ_INLINE_MAX`.

## Architecture of index.html (both versions)
- Global `D[collection][docId]` in-memory store. All writes go through `put(c,id,obj)`,
  `putQuiet` (debounced, discipline grid), `del(c,id)`, `mutate(c,id,fn)`.
  `writeDoc` is the only place that talks to the backend → swap it (and the
  `onSnapshot` subscriptions in `boot()`) to change backend.
- Collections (`COLLS`): settings, staff, op_meta, op_domains, pip_domains,
  sup_supervisors, sup_visits, sup_lessons, sup_plc, sup_work, sup_meet, sup_exams, dis_classes, dis_days,
  dis_calls, circulars, awareness, safety, safety_team, sf_checks, sf_drills, sf_maint,
  clubs, club_progs, club_tprogs, tachieve, hl_progs, hl_visits, hl_canteen, hl_cases, hl_noor (الموجه
  الصحي, route `health`, mod `health`; hl_cases confidential: rules + boot skip for roles other than
  principal/health/counselor), inquiries (المساءلة: principal issues; teacher reads own via
  `where(tuid==uid)` and writes only reply/replyAt — see rules). Plus `files` (small inline uploads, read on
  demand) and `oplog` (audit log, one doc per operation, loaded on demand).
- Plans are trees stored as ONE doc per domain: `TREES.op` (domain → goals → ops →
  programs) and `TREES.pip` (domain → standards → indicators → suggestions → actions →
  programs; legacy programs may sit on suggestions). Helpers: `getNode`, `walkProgs`,
  `addNode`, `addProg`, `moveNode`, `moveProg`.
- Moving in plans: ⇄ on nodes (`moveNode`, carries children) and programs (`moveProg`, any domain); «⇄ نقل المجال» (`domMove`): reorder (`dmOrder` rewrites `order`) or move all top-level children into another domain (`dmMerge`, optional delete). Undo: `undoRec` hooked in put/putQuiet/del groups writes of one action (250ms window) into `UNDO` (max 30, skips oplog/pmsgs/meta/users/logins and seeds via `UNDOING`); floating «↶ تراجع» (`undoUI`/`undoLast`) restores previous docs (deletes created ones; principal only except day docs).
- Plan drag & drop (pointer events, works on touch): handles `.dragh` (data-drag dom|node|prog; dom = reorder by dropping on another domain header, upper/lower half = before/after → `domReorder`) on node headers and program rows; drop targets `[data-drop]` = node headers (data-l depth) and domain headers (data-l -1); node of depth l drops on depth l-1 (other parent, any domain), program on last-level nodes; calls `mvNodeTo`/`mvProgTo` (shared with the ⇄ modals); auto-scroll near edges; open both domains to drop deep across domains.
- Plan search: `planSearch(T)` card above domains (input #pq-op|pip updates `#pqRes-*` live without re-render; matches program name or owner via `planHits`), result «عرضه في الخطة» (`pqGo`) opens the domain, scrolls to `#pr-<id>` and flashes it (`UI.hl`, `.hl-flash`).
- Plan import/export of programs+evidence: `pxSources(kind)` (ach = tachieve items, circ = circulars, prog = allItems minus plans/circulars/sup) → normalized {key,name,owner,from,to,status,level,evidence,sub}; plan node «📥 استيراد» (`pxImport`, multi-select, tabs, search, marks already-imported) and source-side «📤» (`pxBtn` on achievement items, circulars, and `PX_COLLS` tables via tableView) → `pxExport` cascading selects (domain → levels to the last) → `pxAdd` pushes `pxProg` {…, evidence copied, src:{key,kind,label}} (circ also sets `circ`); `pxWhere(key)` lists where it was exported. Needs can('op')/can('pip').
- Generic tables: `TABLES[key]` {coll, mod, schema, cols, sort, defaults, beforeSave}
  rendered by `tableView`; forms by `editForm(schema)`; field types in `fld()`
  (date fields accept typed Hijri/Gregorian via `parseTyped` + `h2g`).
- Items/tasks: `allItems()` flattens every dated program (with `ref` to its source) →
  daily tasks, upcoming, ended (green/red via `endedState`), by-owner, dashboard.
  `getItemObj/updateItem/execForm` let a program's owner set status/level/evidence.
- Evidence: arrays of {name, kind:'asset'|'inline'|'link', ref, type}; viewer
  `openEvidence` renders PDFs with pdf.js and images inline; download via `saveFile`.
- Roles: in-app PIN login (`settings.main.pins`): principal (all), counselor, activity,
  admin (perms per module in `settings.main.perms`), plus `staff` login (staff.pin) that
  may only update programs whose owner name equals theirs. Not real security in the
  artifact version — Firebase version must enforce with Auth + security rules.
- Web accounts (2026-11-25): staff accounts log in by mobile number → synthetic email
  `p05xxxxxxxx[.k]@<authDomain>`; `logins/{phone}` = {email} (public get, principal write);
  «حسابات المنسوبين» bulk-creates accounts (8-digit passwords, sent via WhatsApp, never stored);
  «كلمة مرور جديدة» = `AUTH.reissue` (new auth account, users doc moved). Extra roles: health,
  safety, volunteer (`ROLE_X`, perms in `settings.main.perms`). Lock: `settings.main.lockAll`
  or `users/{uid}.canAdd=false` → `addLocked()` in the UI and `mayWrite()` in the rules.
  Role `supervisor` (مشرف مقيم): `OWN_MODS`/`ownsRow`/`canAddRow` — adds rows in sup module,
  rows stamped `by`=name; edits only own rows (sup_visits by `supervisor`, own sup_supervisors row).
  Club supervisor (name match, `isClubSup`) adds/edits his club's `club_progs`.
  `ROLE_ROUTES` limits visible sections: staff (home, mine, tasks, upcoming, circ, achieve, ended,
  byowner); supervisor (home, mine, tasks, sup, clubs, upcoming, circ, ended, byowner).
  Multiple roles: `users/{uid}.roles` (extra roles, «🎭 الأدوار»); `myRoles()` unions perms (`can`), OWN_MODS
  (`ownRole`) and ROLE_ROUTES (`roleAllows(array)`). Seed mali-roles: محمد علي إسماعيل = staff+supervisor; mali-stem adds him
  (كيمياء) to the STEM roster and to current/upcoming STEM `club_tprogs`.
  Per-user module perms: `users/{uid}.mods` (same modal) via `permHas`; a granted module also shows
  its route (`ROUTE_MOD`); `PERM_ONLY` routes (dis) show only to holders of the perm. Seed dis-access:
  dis = principal + counselor role + أحمد عبد العاطي + وكيل شؤون الطلاب (by staff title).
  Seeds afouad-circ / afouad-close: عبد الرحمن فؤاد gets mods circ (+canAdd) and close.
  Seed alaa-aw: عبد الله علاء (منسق وحدة الوعي الفكري) gets mods aw.
  Per-user sections: `users/{uid}.hide` / `.show` (extra beyond role) via «👁 الأقسام» (`SECTIONS`);
  clubs auto-visible to club supervisors/roster teachers (`inAnyClub`). Seed
  mahmoud-hide hid clubs+circ for supervisor(s) named محمود.
- Name unification: `unifyName(target,phone)` (prefs card «توحيد اسم شخص»): names sharing the
  person's phone are variants; every matching string in all docs + users is replaced, duplicate
  tachieve cards and staff records merged; short/long forms (`isShortOf`, ≥2 leading words) count as
  variants unless another person shares them. Seeds: unify-abdullah-alaa, unify-zarif (ظريف أحمد 0557405184). Names compare via `nameKey`/`sameName` (spaces, hamza, titles ignored).
- WhatsApp number: `users/{uid}.wa` (edit user) — `replacePhone` swaps old numbers in all phone
  fields (not club students) and `AUTH.addLogin` adds `logins/{intl digits}` so the person can
  log in with it; `contactOf(u)` (wa || login) is used in credential messages. Bulk accepts intl
  numbers (synthetic email `p<intl digits>@…`). `normPhone` handles Egyptian 01… → 20…; `phoneKey` = intl digits.
- One-time data seeds: `SEEDS` run by `runSeeds()` when the principal loads; ids kept in
  `settings.main.seeds` (e.g. gifted-club = نادي الموهوبين / محمد علي إسماعيل).
- Discipline lateness categories: `dis_days.classes[cid]` l1 (1–15 د) l2 (16–30) l3 (31–45) l4 (>45);
  `late` = their sum (old days keep plain `late` = «غير مصنّف»). `lateCats`/`lateCatsCard` (analysis tab)
  compare per-day averages with the previous week/month. Auto categorisation: late names modal rows
  {name, arrival time} → `lateNames` + `lateT`; minutes vs `lateStartOf(dt)` (day.lateStart, inherited
  from the latest earlier day, default 07:00) → `lateCatOf` fills l1..l4 (inputs then disabled).
- Discipline roster: `dis_students` {name,cid,phone} imported per class from xlsx (`stuImportModal` maps
  file groups → classes) or edited per class; `rosterModal` = tap absent/late + minutes chips → day
  `lateM` (minutes; `lateMinsOf` prefers lateM over lateT). Tab «سجل الطلاب» (`disStudents`/`stuStats`):
  per-student absence days, late count, minutes, categories (stats keyed by `nameKey`, class = current
  roster `curCid`). Re-import moves existing students (by nameKey) to the new class; «تحديث كامل» deletes
  students of the chosen classes missing from the file; manual «نقل طالب» in the class list modal.
- Uniform/phone violations (in the morning roster, no separate tab): `dis_days.classes[cid]` `uniNames`/`uni` (مخالفة الزي السعودي) and `mobNames`/`mob` (مخالفة الجوال); roster toggles `rsV` (data-u/data-m), day-table columns + KPIs, `stuStats` uv/mv arrays (student record columns/sorts, stuOne lists + 👔/📱 parent messages), call reasons + `parentMsg` wording.
- Parent WhatsApp messages (route `msgs`, perm `msgs` per-user only, PERM_ONLY): `parents` {name,phone,
  grp,list} imported from xlsx in-browser (`readXlsx`, DecompressionStream) or csv; `pmsgs` log; send one
  or «إرسال للجميع» queue (wa.me can't auto-send). Rules: parents = principal + mods msgs; `pmsgs` = one doc per recipient {at,name,phone,grp,list,tpl,text,by} written in `pmOpen`, read by principal only (others create-only; web boot skips it for non-principals); «📋 سجل الإرسال» → `pmLogModal` groups by day+template+list with search.
- Class leaders «رائد الفصل»: `dis_classes.leader` (staff name; phone via `personPhone` = staff/supervisor phone, else user wa/login). «📤 رواد الفصول» (`lmModal`, classes tab + today card 4): mode res = `classResultMsg(c,from,to)` (day/week/30 days/custom: base, absence, late, attendance %, rank, names) or msg = template with {الرائد} {الفصل} {النتيجة} (per-class result inputs) for competitions; sequential «التالي» sender (UI.lmSent), ⚖ مساءلة الرائد → inqNew. Supervision teacher messages: `SUP_T` (visits/lessons/plc/exams/work; notes field added to visits/lessons/plc) → row button 📨 (`tMsgBtn`, principal or sup perm) → `tMsgModal` شكر / ملاحظة (editable WhatsApp text) / مساءلة (principal → inqNew prefilled); logged on the row as `acts[{k,to,at,by}]`.
- Day closing (route `close`, coll `day_close` doc per date {items:{key:{done,by,at,note}}}): 8 fixed
  `CLOSE_ITEMS`, Sun–Thu only (`isSchoolDay`). Groups st = وكيل شؤون الطلاب + الموجه الطلابي (title or counselor role), sf = منسق الأمن والسلامة
  (matched by staff title / safety role, `amInGrp`); principal or per-user mod `close` can close all.
- Daily supervision «الإشراف اليومي» (route `duty`, perm `duty` per-user; teachers see «مهامي»): `duty_plan/main`
  {recess|morn|endday:{name:[weekday 0-4]} (`DUTY_GRID`), wudu2:{weekday:{classId:{name,period 5-7,time}}}
  (legacy wudu:{weekday:{names,time}}; `wuduEntries`/`dutyItems`, marks keyed by classId, labels نفذ/لم ينفذ,
  «🚿 جدول الوضوء» = `wuduPlanModal`)}; `duty_days/{date}`
  {morn,asm,rec,pray,wudu,end:
  {name:"p"|"a"}}. Wudu reminders: .ics with weekly RRULE + VALARM (`wuduIcs`), in-app Notification timer
  while open (`scheduleWuduNotif`), WhatsApp button for the principal. Marks go to a draft (`UI.dDraft`) and
  «💾 حفظ» writes the section + `saved[sec]={by,at}` (then read-only except for the principal). Per-user
  mod `duty_asm` = assembly only (seed duty-asm: أحمد عبد العاطي + وكيل شؤون الطلاب). Principal gets
  «⚖ مساءلة» next to absentees (`dutyInq` → `inqNew({prog,src,date})`). `duty_plan.main.members` = teachers
  in asm/pray (empty = all staff); saving asm/pray with unmarked names removes them (principal/duty perm);
  seed duty-members built it from existing marks; `dutyAddMember(name)` appends to members (called when a teacher is added to staff, and by seed shahrani-duty which adds محمد الشهراني to staff if missing + members). Seed ahmed-duty: أحمد عبد العاطي gets mods duty+duty_asm+dis. «🖨 طباعة» (`dutyPrintModal`): weekly grid (`dpWeekly`), wudu table (`dpWudu`, landscape), day record (`dpDay`), weekly asm/pray attendance (`dpWeekAtt`); printed via hidden iframe (`framePrint`) or saved as .html (`dpDl`).
- Supervision cycles «الدورات» (coll `sup_cycles` {prog:visits|lessons|plc|exams|meet|work, name, from, to, due?, need:'teachers'|'one', inqs:{'d|s:'+nameKey:inqId}}): `CYC_P`, `cycCard(p)` at top of each sup tab (principal adds/edits, 🔎 filters the table), `cycStat(c,sup)` (rows by date in range or row.cycle; teachers need = all `sup_supervisors.teachers` covered via `tk`), states wait/warn (3 days before due)/late (due = from−3 passed, cycle started, or ended incomplete)/ok. Supervisor sees `cycAlertsCard` (sup + mine) and a badge; principal gets 💬 reminder + ⚖ مساءلة / bulk via `cycInqMake` → `inqCreate` (shared with inqSave). Per-cycle exclusion: `c.off={nameKey:1}` («🚫 لا تعنيه» / «↩ إرجاع», `cycOff`) removes a supervisor from that cycle (no status, alerts, badge or inquiries; cycle hidden from him). Full sup view = `supViewAll()` (principal, admin role, sup perm, per-user mod `sup_view`, staff title وكيل via `isWakeel` — seed wakeel-supview gives وكيل users mod sup_view; وكيل also gets the sup route); everyone else sees only own sup rows. Classroom visits privacy: `visitsOK()` (supViewAll or supervisor role) — `allItems()` drops sup_visits for everyone else; web boot skips the collection unless `visitsBoot()`; rules `supAccess()` on sup_visits. Supervisor-only users (`supOnlyMine()`) see only their own sup rows (vSup `cf` filter, own sup_supervisors row) and `allItems()` drops other supervisors' sup items. Discipline parent WhatsApp text = `parentMsg(o)` (call log + student record «💬 رسالة لولي الأمر»): student, class, topic, day+Hijri+Gregorian date, that day's late minutes, yearly absence/late totals. sup_visits: all fields required except status/evidence; `TABLES.validate(o)` (rAdd/rEdit) → `cycDateErr` refuses dates outside announced visit cycles (inline `alertBox` in the form; editForm keeps the modal open when onSave returns false). Sup tables sort ascending by date then period. sup_plc has `count` (الحاضرون); supervisors have plcDay/plcPeriod.
- Home: tiles grouped by `HOME_GROUPS` with a colour per tile (`TILE_C` → `.tile.c-{teal,green,amber,coral,red,
  blue,purple,pink,gray}`) and a one-line subtitle (`TILE_SUB`).
- Levels everywhere: التهيئة 25 / الانطلاق 50 / التقدم 75 / التميز 100 (`LEVELS`).
- Teacher achievements scopes: المدرسة، إدارة التعليم، الوزارة، إقليمي، دولي.

- Deleting is principal-only: `DEL_ACTS` (click dispatcher refuses + `body.np` CSS hides those buttons), editForm `onDel` button only for principal; rules: generic delete = principal() (except dis_students full sync). Parents delete action is `parDel` (was clashing with plan `pDel`).

## Working agreements
- Test changes headless with Playwright (Chrome at /usr/bin/google-chrome), mobile
  viewport 400×860; check for page errors.
- Never break existing stored data shapes; migrate in code when renaming.
- The owner has allowed direct pushes to `main` (2026-11-25): commit and push changes
  straight to main; no PR needed.
