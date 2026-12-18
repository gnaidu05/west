# west

West Zone campus engine — the West-zone edition of the college priority
dashboard (see the `engine` repo for the all-India original).

## West Zone College Priority Dashboard

`index.html` is a self-contained dashboard for the early-careers hiring team,
scoped to West-zone campuses (Maharashtra, Gujarat, Goa). It uses the same
scoring framework as the all-India engine minus the CG priority tag —
salary (28.6%), NIRF (19%), NAAC (19%), NBA (19%) and brand perception
(14.3%) indices with optional engagement/diversity bonuses — with all data
and logic embedded in the file: no backend or external calls. Brand
perception uses **NIRF's official Perception (PR) survey score** (employer
+ academic peers; published for ranks 1–100, captured by the directory
workflow and rescaled onto the dashboard's 0–100 scale) where available —
currently COEP, PDEU, DIAT and Symbiosis — and an indicative model
estimate (NIRF standing + salary + vintage) for everyone else; each
college's breakdown states which one it is.

### Baseline data (163 colleges)

- **17 fully-scored colleges** carried over from the all-India engine's
  baseline (every West-zone college it had), with salaries, NAAC, NBA and
  engagement intact.
- **146 further West-zone colleges** from the team's worksheets, each
  with its **TPO name, email and contact number**. NIRF 2023–25 ranks
  were matched from the embedded official nirfindia.org directory (fuzzy
  name+city match, hand-reviewed — near-miss namesakes like VIIT-vs-VIT
  Pune, the two Cummins campuses, the DY Patil / Raisoni / Parul /
  Walchand entities and PCCOE&R vs PCCOE were kept separate). Salary,
  NAAC, NBA and engagement fields are blank until the team fills them in
  via Edit — those colleges score on NIRF and brand perception alone in
  the meantime.
- **84 colleges reconciled from the West Zone SPOC workbook**: each
  carries its team **SPOC** (Arthi / Nishil / Asmita / Ritika, from the
  "Updated NEW SPOC" column), refreshed TPO contacts, a diversity flag for
  Diversity / Div-Only types, and the reference-only programme fields —
  college group, HML, MOU status & type, WZ priority (Priority-1..4),
  phase and mode — shown in the row breakdown and as catalogue tags.

### What's different from the all-India engine

- **Compare tab** — a fourth workflow tab (**4 · Compare**) lets you pick up to
  **four colleges** from a searchable box and see them **side by side**. Each
  college gets a header card (overall-rank pill, big total score, location, and a
  "Top pick" badge on the highest-scoring one), then the metrics stack up in rows:
  overall rank and scores, the five score components (Salary / NIRF / NAAC / NBA /
  Brand Perception) shown as mini 0–100 bars, the raw inputs behind them (median
  salary, NIRF ranks, NAAC grade, NBA value), location, and the reference
  programme fields. The best value in each numeric row is highlighted green so the
  trade-offs are obvious at a glance. SPOC and TPO contact details are left out of
  the comparison to keep it focused, and the tab is hidden for TPO accounts (they
  only see their own college).
- **Batch Hiring tracker** — a fifth tab (**5 · Batch Hiring**) tracks the
  **end-to-end on-campus hiring funnel for a graduating batch** (e.g. 2027),
  recorded **per college**. The application → L1 shortlisted → L2 shortlisted
  funnel is the **same for the whole college** (one campus assessment); only
  **after interviews** do the numbers split by **Business Unit** — each BU's
  post-interview stages, grouped as **Interview** (selects, rejects, no-shows),
  **Verification** (verified, verification reject) and **LOI** (LOIs released,
  accepted, not accepted), with role and offered CTC, sit under the college. The
  tab shows KPI tiles, a conversion funnel (apps → L1 → L2 → selects → verified →
  LOIs released → LOIs accepted), a BU roll-up (post-interview outcomes across
  colleges, with each BU's share of selects) and a drives table with one row per
  college and its BU splits below. Only colleges that have data entered are shown,
  so a seeded-but-empty batch stays blank until someone fills a college in.
  Job-opened / deadline dates drive an auto Open / Closing-soon / Closed status.
  **Admin and SPOC** can add/edit/delete drives (a SPOC only for colleges they
  own); the tab is **hidden for TPO** accounts (it is internal hiring analytics).
  Drives sync team-wide via Supabase (`supabase/hiring_drives.sql`), with a
  per-browser localStorage mirror so it also works UI-only. See *Batch hiring
  tracker* below for setup.
- **State chips instead of zone chips** — every college here is West zone,
  so the slicer, the "Avg score by state" chart and the catalogue grouping
  work on Maharashtra / Gujarat / Goa instead.
- **Programme filter** — a searchable multi-select in the slicer bar lets you
  pick one or more programmes (from the seeded Programmes data); the dashboard,
  catalogue and charts then show every college offering **any** of the chosen
  programmes. Names are canonicalised so spelling variants collapse to one
  option (e.g. Electronics & Tele-communication singular/plural, `&` vs "and",
  MCA vs "Masters in Computer Applications"), each shown with its college count.
- **NAAC accreditation directory** — a searchable **"NAAC directory"** button
  (dashboard slicer bar) opens a lookup of West-zone institutions with their
  **latest NAAC grade**, validity and declaration date, sourced from the
  official **AISHE** dataset (`scripts/build_aishe_dir.py`). Filter by state,
  by grade, or "accredited only", or search by name/district. The same AISHE
  latest-grades were reconciled into the scored per-college NAAC field, so the
  rankings and the directory agree.
- **SPOC-driven, state-driven pages** — instead of the all-India engine's
  priority tiers, the dashboard carries a clickable **SPOC portfolios band**
  (count, avg score, Priority-1s per owner — click to focus the page) and a
  **Colleges by SPOC** donut, and the catalogue groups colleges **by SPOC,
  then by state**, with per-SPOC and per-state summary tiles. Colleges
  without an owner sit in an "Unassigned — needs a SPOC" section (also a
  filter option). The tier cutoffs, opportunity/value matrices and the CG
  priority tag (filter, column, scoring component) from the all-India
  engine were removed — the worksheet's Priority-1..4 remains as a
  reference field.
- **TPO & SPOC fields** on every college: TPO (name, email, phone) for
  the college side and the SPOC name for our team's owner of the
  relationship. They appear as table columns, in the row breakdown's
  Contacts card, on catalogue cards, in the Add/Edit form, and are
  searchable — plus the SPOC slicer on the dashboard. Contacts never
  affect the score.
- **Institution profile** (reference only, never scored) — an optional,
  collapsible section on the Add/Edit form captures each college's
  School/Department, Programmes (with level), Batch size/intake, MoUs,
  Campuses, Hot skills, Super-specializations, Top recruiters and Media
  links. Free-text inputs parse into structured data and render as a
  full-width panel of titled mini-tables + chips below the score cards;
  it persists per-browser and syncs via Supabase. Populate any college
  through the UI (see Rashtriya Raksha University for a worked example).
- **NIRF 2025 institute data** — for the NIRF-ranked West colleges (COEP,
  PDEU, DIAT, Symbiosis) the `scripts/probe_nirf_detail.py` workflow pulls
  each institute's official self-declared NIRF data PDF and fills a
  sanctioned-intake table and a "Placement (NIRF 2025)" block (UG/PG
  median salary + placed/graduating counts) into its Institution profile;
  where a college's median salary was blank it's filled from the official
  NIRF figure (DIAT, Symbiosis), which does feed the score. Only ranked
  institutes publish this data — unranked colleges have none.
- **AICTE approved-intake seed** — for 102 of the AICTE-approved colleges the
  `scripts/build_aicte_profiles.py` job fills the **Programmes** (course +
  level) and **Batch Size / Intake** (course + sanctioned seats) profile
  tables straight from AICTE's official 2025-26 approved-course data
  (`facilities.aicte-india.org` approved-course endpoint, via the open
  per-state mirror). Each seeded table is captioned *"AICTE approved intake
  2025-26"*. Because the dashboard drives real hiring decisions, matches are
  hand-reviewed: a BLOCK list drops high-scoring but wrong namesakes / wrong
  sub-entities (a Polytechnic wing, an Institute of Management, a different
  campus), an ALLOW list restores correct matches diluted by a long trust
  prefix, split/duplicate AICTE listings are excluded, and a college is never
  overwritten if it already has a profile (the NIRF-ranked colleges and the
  hand-built Rashtriya Raksha University profile are left intact). The other
  profile fields (Overview, Campuses, Hot skills, Top recruiters) still come
  from the form or a team import — AICTE only publishes programmes and intake.
- **NIRF/AICTE verified-intake refresh** — the `scripts/build_nirf_intake_profiles.py`
  job refreshes the **Programmes** and **Batch Size / Intake** tables for the
  West-zone colleges that appear in the curated *All-India NIRF Engineering
  Intake (2025-26)* workbook (frozen under `probe/nirf_intake/`). Its `College
  Program Master` gives each UG branch's official **Approved / Sanctioned
  Intake** (AICTE 2025-26 public approvals, or JoSAA-verified for NIRF
  institutes) with normalised branch names, so 17 listed colleges (COEP, PDEU,
  Symbiosis, VJTI, Marwadi, Walchand, YCCE, MSU Baroda, Dharmsinh Desai, … )
  get a clean per-branch breakdown captioned *"NIRF/AICTE verified intake
  2025-26"*. Unlike the AICTE seed this **overwrites** an existing programmes/
  batch table (the newer, verified source wins) while leaving every other
  profile field intact. Matches are hand-reviewed the same way (BLOCK a wrong
  campus — e.g. NMIMS Mumbai vs its Dhule campus — ALLOW a correct match the
  score just missed, and a collision guard). Institutions the workbook reports
  only as a single lumped total (no per-branch split) are handled by an explicit
  allow-list: six named colleges with no existing profile (Nirma, MIT-WPU,
  DAIICT, Army Institute of Technology, MIT-ADT, Padmashree Dr. D. Y. Patil
  Vidyapeeth) get that official total written as one clearly-labelled *"All UG
  Engineering (institution total)"* intake row, while any others are left
  untouched so a real per-branch breakdown is never flattened.
- **Programme fields** (group, HML, MOU status & type, WZ priority, phase,
  mode) imported from the SPOC workbook are reference-only: shown in the
  breakdown's Profile card and as catalogue tags, preserved across form
  edits and synced through Supabase, never scored.
- **West-zone guard** — the Add College form's live location preview flags
  a location that resolves outside the West zone.
- Separate localStorage keys and a separate Supabase table
  (`shared_colleges_west`), so this dashboard never collides with the
  all-India one in the same browser or Supabase project.

Everything else — the workflow tabs (Add College → Dashboard → Catalogue →
Compare), cross-filtering visuals, NIRF directory auto-fill and the
print layout — matches the all-India engine; see that repo's README for
the full feature guide.

## Team-shared additions (Supabase)

Out of the box, changes made through the UI stay in each person's browser.
To share them live across the team:

1. Create (or reuse) a [Supabase](https://supabase.com) project.
2. In the SQL editor, run `supabase/shared_colleges.sql` from this repo —
   it creates the `shared_colleges_west` table (including the TPO/SPOC
   contact columns) with row-level security.
3. In `index.html`, fill in the `SHARED` config near the top of the last
   script block with your project URL and public anon key.
4. Commit and push to `main` — the site republishes automatically.

## Batch hiring tracker

The **5 · Batch Hiring** tab records the on-campus hiring funnel **per college**
for a graduating batch, with the post-interview outcomes split by Business Unit.
Out of the box it stores drives in each person's browser. To share them live and
enforce who can edit:

1. Run `supabase/auth_and_approvals.sql` first (it creates `profiles` and the
   `is_admin()` helper this depends on), then `supabase/hiring_drives.sql` —
   which creates the `hiring_drives_west` table with row-level security:
   **admin + SPOC read**, **admin writes anything**, **a SPOC writes only drives
   for colleges they own** (the row's `spoc` must match their `profiles.scope`),
   and **TPOs have no access**.
2. With `SHARED` filled in and `AUTH.mode = "supabase"`, the tab loads and saves
   drives through that table using each signed-in user's token, so RLS enforces
   the rules. Without Supabase it runs UI-only from localStorage.
3. *(Optional)* Run the per-batch seed files `supabase/hiring_seed_2027.sql` and
   `supabase/hiring_seed_2026.sql` to pre-create an **empty drive for every West
   college** in that batch (apps/L1/L2 = 0, no BU data yet), each tagged with its
   owning SPOC so the right people can edit it. In the portal, pick the batch, open
   a college's row and fill it in — don't use "+ Add" to re-create a seeded college,
   or you'll get a duplicate row. The seeds are idempotent (stable per-batch ids +
   `ON CONFLICT DO NOTHING`).

Each row is **one college drive**: batch year, college, job-opened / deadline
dates, and the shared college funnel (applications, L1 shortlisted, L2
shortlisted). The per-BU outcomes live in a `bus` JSON array — one entry per
Business Unit with its role, CTC and the post-interview stages, grouped as
**Interview** (selects, rejects, no-shows), **Verification** (verified,
verification reject) and **LOI** (LOIs released, accepted, not accepted):
`[{ bu, role, ctc, sel, rej, noshow, verified, vrej, loiRel, loiAcc, loiNot }, …]`.
So the application → L1 → L2 funnel is counted once per college and only the
post-interview stages split by BU. The tab derives status, conversion rates, BU
roll-ups and the progression funnel (apps → L1 → L2 → selects → verified → LOIs
released → LOIs accepted) automatically. Only colleges with data entered appear,
so the seed files below create placeholders that stay hidden until filled. (This
replaces an earlier schema that had one row per college × BU; `hiring_drives.sql`
drops and recreates the table, so re-run it and re-enter any rows if you used the
first version.)

## Sign-in, roles & change approval

The portal opens behind a **login gate** with three roles:

- **Admin** — full rights; edits apply immediately, and the admin sees an
  **Approvals** queue (with a field-level diff of every requested change) to
  approve or reject, plus a **Users** panel to add/remove accounts.
- **SPOC** — can view everything but only *edit the colleges they own*
  (`spoc` = their name). Edits are submitted as **change requests**, not
  applied directly.
- **TPO** — can view everything but only *edit their own college*. Edits are
  also submitted as change requests.

SPOC/TPO edits land in a queue and only reflect on the portal once an admin
approves them; submitters track status under **My requests**.

**Security model.** Out of the box this runs **client-side** (accounts,
sessions and the request queue live in `localStorage`) — a convenient UI gate,
but *not* real security: anyone can read the page source, and approvals stay
per-browser. Seeded demo sign-ins are shown on the login screen
(`admin / admin`, each SPOC as `<firstname> / west`, `tpo / west`).

For real, team-wide enforcement: create a Supabase project, run
`supabase/shared_colleges.sql` then `supabase/auth_and_approvals.sql`
(Supabase Auth + Row-Level Security + the shared `shared_pending_west` queue),
create your users in Supabase Auth and give each a row in `profiles`
(`role` = admin/spoc/tpo, `scope` = the SPOC name or the college name), fill in
the `SHARED` config, and set `AUTH.mode = "supabase"` near the `AUTH` config.
Users then sign in with their **email + password**, roles come from `profiles`,
the request queue syncs across the team, and only admins can write applied
changes. The client already carries each signed-in user's token on its calls,
so RLS is what actually enforces the rules. Signed-in users can rotate their
own password from the **Password** button in the top bar.

### Inviting users (auto-create + emailed temp password)

Instead of creating each user by hand, an admin can use the **Invite user**
button (top bar) to create an account and email a temporary password. Because
creating a login-ready user needs the Supabase **service_role** key — which
must never sit in the static page — this runs through an Edge Function:

1. Deploy `supabase/functions/invite-user`:
   `supabase functions deploy invite-user` (or paste it in the dashboard).
2. Set the function secrets (Project Settings → Edge Functions → Secrets, or
   `supabase secrets set`). Always set `PORTAL_URL`, then pick **one** email
   sender:
   - **No domain — Gmail** (send from a Gmail account, any recipient):
     `GMAIL_USER` = your Gmail address, `GMAIL_APP_PASSWORD` = a 16-char Google
     [App Password](https://myaccount.google.com/apppasswords) (requires
     2-Step Verification on the account).
   - **Resend** (needs a verified domain to email external recipients):
     `RESEND_API_KEY` and `INVITE_FROM` (e.g. `West Zone Portal <invites@yourdomain>`).
   - **Neither** — the function returns the temp password to the admin in the
     Invite panel to share manually.

   (`SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` are injected automatically.)

The function verifies the caller is an admin, generates a temp password,
creates the **confirmed** user, upserts their `profiles` row (role + scope),
and emails the password. If email isn't configured it returns the temp
password to the admin instead so it can be shared manually. Invited users sign
in and immediately change their password via the **Password** button.

### Password reset

The login screen has a **Forgot password?** link. By default it calls
Supabase's built-in `/auth/v1/recover` (rate-limited email). For reliable,
Gmail-branded reset mail, deploy `supabase/functions/reset-password` — it
generates a recovery link with the admin API and sends it via Gmail SMTP
(reusing the same `GMAIL_USER` / `GMAIL_APP_PASSWORD` / `PORTAL_URL` secrets):

1. Deploy it **with JWT verification off** (it must be callable without a
   login): `supabase functions deploy reset-password --no-verify-jwt` (or in
   the dashboard, create it then turn off **Verify JWT** in its settings).
2. Set `AUTH.resetFn` in `index.html` to the function's slug.
3. Add the portal URL under **Authentication → URL Configuration → Redirect
   URLs** (and as the **Site URL**) so the emailed link returns to the portal.

The function always returns a generic success (it never reveals whether an
account exists). The returned link opens the portal's "Set a new password"
screen.

## Updating the NIRF directory

The "Update NIRF directory" workflow (Actions tab) runs
`scripts/build_nirf_directory.py` against nirfindia.org and commits the
refreshed embedded directory — run it whenever NIRF publishes a new year.

Deploy by serving `index.html` anywhere (e.g. GitHub Pages — pushes to
`main` publish via the Pages workflow) or opening it directly in a browser.
