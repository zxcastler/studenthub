# StudentHub

Student portal for Zoople Technologies: Class ID sign-in, dashboard, tasks and submissions, class schedule,
14-stage project workflow, course content, attendance, announcements and events, feedback and evaluation,
portfolio, and a staff console for mentors and administrators.

**Stack:** Next.js 16 (App Router, TypeScript) · Supabase (Postgres, Auth, Storage) · deployable to Vercel.

## How it is put together

| Layer | Where | What it does |
|---|---|---|
| Database | `supabase/migrations/` | Tables, access rules (row level security), and one function per business action |
| Data access | `src/lib/data/` | Read queries, run as the signed-in user |
| Actions | `src/app/actions/` | Server actions; each calls one database function |
| UI | `src/app/`, `src/components/` | Pages, drawers, forms in the Zoople dark design system |

**Security model.** Signed-in users can only *read*, and only rows they are entitled to: a student sees their own
work; a mentor sees their own batch; an admin sees everything. Every change (submit, review, approve, record attendance,
publish…) goes through a database function that checks the caller's role and ownership again, then writes an audit
record. Hiding a button is never the protection. The service-role key is used only on the server to look up the email
for a Class ID at sign-in, and by the scripts.

## Set up (about 15 minutes)

1. **Create a Supabase project** at supabase.com (free plan is fine for testing). Region: *South Asia (Mumbai)*.
2. **Run the migrations.** Dashboard → SQL Editor → run each file in `supabase/migrations/` **in name order**
   (`…0100_schema` → `…0200_security` → `…0300_functions` → `…0400_storage` → `…0500_demo_seed`).
   Or, with the Supabase CLI: `npx supabase link --project-ref <ref>` then `npx supabase db push`.
3. **Auth settings** (Dashboard → Authentication):
   - *Sign In / Providers → Email*: turn **off** "Allow new users to sign up" (accounts are created by the institute).
   - *URL Configuration*: Site URL = your app address (e.g. `http://localhost:3000`); add `http://localhost:3000/auth/confirm` to Redirect URLs.
   - *Rate Limits*: sign-ins go through the app server, so raise "sign-ups and sign-ins" to about 300 per 5 minutes.
4. **Environment.** Copy `.env.example` to `.env.local` and fill in the URL and keys from Project Settings → API.
5. **Install and load demo data:**
   ```bash
   npm install
   npm run seed      # creates the demo accounts below and the demo batch
   npm run dev       # open http://localhost:3000
   ```

## Demo accounts

| Role | Class ID | Password | Good for testing |
|---|---|---|---|
| Student | `ZUX-B24-014` | `Student@123` | Overdue task, revision requested, project stage returned, unread notices |
| Student | `ZUX-B24-022` | `Student@123` | Attendance below 80% warning, failed evaluation |
| Student | `ZUX-B24-031` | `Student@123` | Nearly eligible: finish as mentor to test certification |
| Mentor | `MEN-007` | `Mentor@123` | Review queue, milestones, attendance, schedule changes, batch announcements |
| Admin | `ADM-001` | `Admin@123` | Everything a mentor can do, across all batches, plus institute-wide announcements |

Demo emails are `studenthub.<class id>@example.com`, which can't receive mail. To test one-time codes and password
reset, re-run the seed with your own inbox: `DEMO_EMAIL_TEMPLATE="you+{id}@gmail.com" npm run seed`.
Supabase's built-in mailer sends only a few emails per hour; add your own SMTP (Authentication → SMTP) before launch.

### Suggested test path
1. **Student 014:** open the overdue *Typography* task → submit a Figma link (marked late) → withdraw → resubmit.
   Resubmit *User flow: checkout*. In My Projects, resubmit the *User Flow* stage. Save and submit the portfolio (needs a PDF resume).
2. **Mentor MEN-007:** Submission Review → open the Typography submission (student now sees *Under Review*) → approve with a score.
   Project Milestones → approve User Flow (Wireframing opens for the student). Attendance → record today. Schedule → reschedule a class.
   Announcements → publish an *Events* item marked important.
3. **Rahul (031) to certification:** as mentor, Milestones → approve his *Final Presentation*; Students → Rahul → approve portfolio,
   enter a *Final project review* score ≥ 60, *Mark presented*, then *Verify eligibility*. Sign in as Rahul → Feedback → Final evaluation shows *Verified*.
4. Back as student 014: the bell shows the review, stage approval, schedule change and new event.

## Adding real students (until the admin console is built)

```bash
npm run create-user -- --class-id ZUX-B25-001 --name "Full Name" --email student@mail.com --role student --batch <batch-uuid> --password "Temp@1234"
```
Batch IDs are in the `batches` table. Then assign a project from Mentor → Students → the student → *Assign a new project*.

**Before real students sign in:** set `NEXT_PUBLIC_SHOW_DEMO_ACCOUNTS=false`, and remove demo data
(`delete from batches where name like 'UX Pro · Batch 24%'`, delete the demo users under Authentication → Users,
and `drop function public.seed_demo_data(jsonb);`).

## Tests
`npm run test:db` runs the migrations and ~80 checks (who can see what, every action and its validation) against a
throwaway local Postgres on port 5433 (see `tests/sql/run.sh`). `npm run typecheck` and `npm run build` check the app.

## Deploy
Push to GitHub → import into Vercel → add the four environment variables → set `NEXT_PUBLIC_SITE_URL` to the
production address and add `<that address>/auth/confirm` to Supabase Redirect URLs. Move to Supabase Pro before launch for
daily backups and no project pausing.

## Not built yet
- **Admin console** (create users, batches, courses, Class IDs, reports). Admins currently use the staff console plus the `create-user` script.
- Mentor tools to create evaluations and edit course content (seeded data only).
- SMS one-time codes (email codes work); live push notifications (the bell updates on navigation or refresh).
- **Phase 2:** fee portal and BDE approvals. The `bde` role and `audit_log` table are already in place for it.
