# Support — Habits Garden

A habit tracker that does not push. Plant a habit, tend it on the days you can,
and watch it grow.

Most questions about this app have the same answer, so they are written out
below rather than left for an email.

## Where is my data?

On your phone, in the app's own private storage. There is no account and no
server. Nothing is uploaded to us, so there is nothing to log into and nothing
for a support desk to recover.

If your phone's own backup is turned on — iCloud or a computer backup on iPhone
and iPad, the Google backup on Android — it includes the app's data too. That
copy is made and held by Apple or Google under your account, not by us.

On iPhone and iPad, from version 1.9.0, a habit you link with Lahidno also keeps
its leaves in a small file that Lahidno can read.

The full detail is in the [privacy policy](HABIT_GARDEN_PRIVACY_POLICY.md).

## I am moving to a new phone. How do I bring my garden?

**Settings → Export** writes your garden to a single file and hands it to the
share sheet. The app's settings are not in it, and a habit you have dug up does
not come back from it. Send it to yourself however you like, then on the new
phone use **Settings → Import** and pick that file. This is the way that always
works, including from Android to iPhone and back.

If you move with your phone's own transfer, or set the new phone up from a
backup of the old one, your garden may already be there when you open the app.
That is the system's doing and has not been checked on every phone, so look
before you rely on it — and keep the exported file until you have.

Import **replaces** the current garden rather than merging with it. Two gardens
with the same habit names and overlapping days have no honest way to be
reconciled, and a silent merge would leave you unsure what you now have.

## I deleted the app. Can I get my garden back?

From a file you exported yourself, or from your phone's own backup if it was
turned on: on Android, reinstalling the app can restore it; on iPhone, only
restoring the whole phone from a backup made before the app was deleted brings
it back. We hold no copy, so there is nothing we can send you. Export before
you delete.

## Why did my streak not break when I took a rest day?

Because that is the point of the app. A day has three answers, not two: done,
rest, or not yet.

Rest freezes a streak instead of breaking it — and it does not extend it
either. The tag shows both numbers, "9-day streak · 2 rest days", so the streak
stays honest and the rest stays free.

## Why can I not tick a day from three weeks ago?

Adding a mark is limited to the last seven days. Removing one never is.

The asymmetry is deliberate: it stops a streak being drawn in after the fact,
without getting in the way of fixing a tap you made by mistake.

## The daily reminder is not appearing

Three things to check, in this order:

1. **Settings** in the app — the reminder toggle, and the time next to it.
2. Whether a **quiet week** is running. It turns the reminder off for seven
   days and back on by itself.
3. Your phone's own notification settings for Habits Garden. If notifications
   are switched off there, nothing the app does can override it.

There is also a case where it is silent on purpose: the reminder is skipped on
days when everything is already done. A nudge about a finished garden is noise.

## My reminder arrived late

On Android the system chooses the exact moment and may hold a reminder back to
save battery, especially when the phone has been idle for a while.

From version 1.9.0, on Android 12 and later, you can ask for more precise
timing: with reminders on, turn on **Settings → More precise reminders**. If
Android has not allowed it yet, its own **Alarms & reminders** page opens, and
you decide there. This is optional. Without it reminders keep working in the
ordinary way, and you can take the access back at any time: the app always
keeps an ordinary reminder in reserve. If you allow the access again, precise
timing comes back by itself.

Even with it on, a reminder may not arrive at the exact minute. Battery saving
and some phone makers' own settings can still delay it or stop it.

## A habit disappeared

Two possibilities. If you put it in the **greenhouse** it is paused, not gone:
from version 1.5.0 it is listed under **Garden → Herbarium** (with the Lahidno
style, from version 1.9.0, under **Habits → Herbarium**), where it opens and can
be brought back. If you **dug it up**, it is listed there too for thirty days,
with an Undo button, after which it is removed for good.

## Why is there no sync between my devices?

Because syncing needs a network, and this app has none. On Android you can
confirm that yourself: it ships with no `INTERNET` permission at all, which is
visible in Android's app info screen. That is the trade, made deliberately.
Export and import move a garden between devices instead.

## The flowers moving bothers me

**Settings → Flowers sway** turns it off. The system's own "Reduce Motion"
setting stops it too, if you would rather set it once for every app.

## Something else

Write to **kulagin.andrew38@gmail.com** — **Settings → Feedback** opens your
mail app with the address and the app's version already filled in — or open
an issue in
[this repository](https://github.com/AndrewKuliahin96/privacy-policies/issues)
if you would rather it were public.

Please say which phone and which OS version. For anything that looks like a
crash, the store consoles already collect the report automatically, so the
version number is usually enough to find it.
