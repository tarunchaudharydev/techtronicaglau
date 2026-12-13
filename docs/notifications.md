# Society notifications and activity

## Who receives notifications

The in-app feed is available to signed-in users with an active society membership and Society Admins. Database row-level security enforces this audience for reads and read receipts; other manager permissions alone do not grant feed access. Public events can still be viewed on the public Events page; event notifications remain limited to society members and Society Admins.

## Activity included

The database creates feed entries for published events, role and permission changes, role assignments, club and position changes, membership activity, website directory/content updates, attendance session creation and attendance marking, contact enquiries, and event registrations. Activity messages avoid applicant, attendee, registrant, and contact-form private details. Attendance activity is grouped by session and the manager who recorded it to avoid one alert per member in the roster.

## Mobile and desktop behavior

The bell panel is a bounded, independently scrollable feed. It loads the first 30 entries and fetches older entries as the reader reaches the end or presses **Load older notifications**. On mobile it respects the safe-area inset and allows vertical touch scrolling; tapping outside, pressing Escape, following a notice, or choosing the close button dismisses the panel. The realtime channel refreshes the feed after inserts and read-receipt changes.

## Attendance saves

Attendance controls update their visible selection as soon as the manager chooses a status. Requests for a member are sent in order, while a newer choice is queued and saved after the current request. The UI rolls back to the last confirmed status if the final save fails and shows an accessible error. One row’s save does not block marking another member.

## Database and security

The backend migration adds the activity kind, backfills historical notices to the member-only audience, and enforces membership-only reads with RLS. Notification generation runs in database triggers so activity is captured consistently for changes made through the app or database. The frontend only reads notification rows allowed by RLS and stores each member’s own read receipts.

For deployment steps, use the [backend migration runbook](https://github.com/tarunchaudharydev/techtronica-backend/blob/main/supabase/migrations/README.md) and [Realtime guide](realtime.md).

### Read receipts and personal activity

Each notification receipt stores the matching `public.profiles.id`, which is the application identity used for Clerk sign-ins. The receipt foreign key and the `private.current_profile_id()` row-level security checks use the same profile identity, so Clerk-only users can save read status without an `auth.users` row. Members can also read only their own meeting attendance rows and the meeting session details for those rows; this supplies the private latest-activity list on their account page.

## Check notification audiences locally

Follow the [isolated test setup](testing.md) first. Use a Clerk development instance and a disposable non-production database. Stop if either points to production.

1. Register fictional accounts through local sign-up in separate browser profiles. In the test fixtures, give one publisher `content.manage`. Prepare four readers as listed below. Keep the nonmember signed in so the check distinguishes membership from sign-in.
2. From `/manage/notifications`, publish two announcements with distinct titles such as `QA-17 all` and `QA-17 members`, an internal link to `/` and the audiences below. Use a fresh prefix for each run.
3. Open the bell in each reader session, then refresh. Compare both titles with the expected feed access. Record the reader role and any mismatch.

| Test reader | everyone | society_members |
| --- | --- | --- |
| Society Admin | Visible | Visible |
| Active society member in club A | Visible | Visible |
| Active society member outside club A | Visible | Visible |
| Signed-in nonmember without admin rights | Hidden | Hidden |

The feed itself requires membership or Society Admin access. The [publish action](../app/manage/notifications/actions.ts) has no club-only audience. Record that case as unsupported. Naming a club in the title does not restrict delivery.

4. Mark one notice read as the club A member. Confirm it remains unread for the other member.
5. Restore the disposable database snapshot from before the run, remove the test users from the development instance and close their sessions. Check that neither test title remains.
