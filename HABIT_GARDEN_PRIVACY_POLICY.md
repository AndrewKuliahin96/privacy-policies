# Privacy Policy — Habits Garden

**Last updated: 24 December 2026**

## In short

Habits Garden collects nothing about you and sends nothing to us. There is no
account to create and no server to sync with, and the app itself opens no
network connection. Your garden lives on your device — and in your
device's own backup, if you have that turned on.

## What the app stores

- the habits you plant: their names, icons, colours, flower shapes and how
  often you mean to do them, and, if you set them, a time, a reminder of their
  own and a duration
- a timer you start: how long it has left, and nothing about what you did
- which days you marked done, which you took as rest, and which you left
- when a habit was in the greenhouse, and habits you dug up, for thirty days
- your settings: theme, garden palette, the calendar's style, flower size, how
  Today is ordered, whether the garden bed and the four-week summary show and
  the flowers sway, week start, language, whether reminders are on and at what
  time, and quiet week. Version 1.9.0 adds the style, text size, the calendar's
  colours, how the awards are laid out and, on Android, whether you asked for
  more precise reminders
- a short summary for the app's widget: for each day from today to two weeks
  ahead, the names, flowers and states of up to three habits and that day's
  totals, such as how many habits are done. On Android it also notes the phone's
  time zone
- from version 1.9.0, a random identifier of your garden and, when one is
  needed, of each habit. They are made on the device and say nothing about you;
  after you import a file made in version 1.9.0 or later, they keep the same leaf
  from being given twice
- if a habit is linked with Lahidno (the link is made on iPhone or iPad, from
  version 1.9.0), that choice and the leaves the habit has earned; they stay here
  after you turn the link off
- after an import, a copy of the garden it replaced, so that the import can be
  undone once
- up to seven dates on which the app was opened, and whether it has already
  asked once for a rating — kept apart from your garden and used for nothing
  else

## Where it is stored

Your habits and their days live in a SQLite database file inside the app's
private support directory. Settings live in Android's `SharedPreferences` or
iOS's `UserDefaults`. Both locations are sandboxed by the operating system: no
other app can read them, and neither is visible in the Files app or through a
USB connection. The widget's summary sits in a container that only this app and
its own widget can open; the widget reads nothing else. If you use leaves for
Lahidno, their file is described [below](#leaves-for-lahidno). There is no account, no sign-up and no sync, because there is
no server for any of those to talk to.

On Android this is checkable rather than merely claimed: the build has **no
`INTERNET` permission at all**, which Android shows in the app's info screen.
Without that permission the operating system will not let the app open a
network connection, so the app cannot send your garden anywhere — not by our
decision, and not by our mistake. The iOS build opens no network connection
either, though iOS has no equivalent permission to point at as proof.

The Android build asks for only these permissions. They are for reminders, and
one of them also refreshes the home-screen widget:

- `POST_NOTIFICATIONS`, to show a reminder
- `RECEIVE_BOOT_COMPLETED`, to put reminders back after the phone restarts; the
  widget, if you added one, refreshes then too
- `VIBRATE`, so that a reminder can vibrate
- from version 1.9.0, `SCHEDULE_EXACT_ALARM`, only for the optional setting
  **More precise reminders** on Android 12 and later. That setting is off until
  you turn it on, even if Android already allows the access;
  [Notifications](#notifications) says what it changes

One more entry, `com.habitgarden.habit_garden.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`,
is not a permission over your device at all. The AndroidX library declares it
in the app's own name so that messages between parts of the app cannot come
from another developer's app.

## Your device's own backup

Your device can keep a copy of the app's data in its own backup, and the app
lets it, so that your garden can come with you to a new phone:

- **iPhone and iPad:** iCloud Backup, or a backup to your computer, includes
  the app's data when it is turned on, and so does moving to a new device from
  one of those backups or directly from the old one.
- **Android:** the system backup to your Google account includes the app's
  data when it is turned on, and so does the system's transfer to a new phone.
  Two things are left out: the app's queue of upcoming reminders and the
  widget's summary. The app makes both again when you first open it after a
  restore; until then no reminder comes. If the new phone does not yet allow the
  app's notifications, reminders turn themselves off, and you can turn them on
  again in Settings.

That copy is made by the operating system, not by the app. It is held by
Apple or Google under your account and under their privacy policies
([Apple](https://www.apple.com/legal/privacy/),
[Google](https://policies.google.com/privacy)), or on your own computer. The
developer cannot see it and receives nothing from it. If you would rather the
app's data were not in that backup, turn the backup off — or, where your phone
lets you choose apps, leave Habits Garden out of it.

## What the app does not do

- No analytics, no crash reporting, no advertising, no tracking of any kind.
- No third-party SDK that transmits anything.
- No access to contacts, photos, location, health data, the camera, or the
  microphone.
- No backup or sync to any service run by us.

## Notifications

If you turn on the daily reminder, or give a habit a reminder of its own, the
app schedules local notifications on your device for the times you choose. They
are generated on the device. No push
service is involved and no reminder passes through any server.

The reminder is skipped on days when everything is already done, which the app
works out on the device from the garden itself.

On Android the system chooses the exact moment, so a reminder can arrive later
than the time you set, especially when the phone has been idle. From version
1.9.0, on Android 12 and later, **Settings → More precise reminders** can reduce
that delay. The setting appears while reminders are on. It is optional, off by
default, and works only while Android lets the app use **Alarms & reminders**;
if Android has not allowed that yet, turning the setting on opens the system
page where you decide.

- **Without it**, reminders keep working in the ordinary way.
- **With it**, the app also keeps an ordinary reminder in reserve for each
  precise one. The first to arrive is shown and the other is cancelled. If you
  take the access away later, the ordinary one stays; if you allow it again,
  precise timing comes back by itself, because the app remembers your choice.
- **Neither way promises the exact minute.** Battery saving and some phone
  makers' own settings can still delay a reminder or stop it.

This access is only about timing. It tells the app nothing new about you, and
using it sends nothing to us or to anyone else. Your choice is kept with the
app's other settings. Your device's own backup includes it if the backup is
turned on; a file you export does not include it.

## Export and import

**Settings → Export** writes your whole garden to a JSON file and hands it to
the system share sheet. From that point the file goes wherever you send it —
a messaging app, a cloud drive, your own computer — and this policy no longer
covers it, because it is no longer in the app's hands. The app has no
destination of its own and no default: it cannot send the file anywhere you did
not choose. From version 1.9.0 the file also holds the random identifiers of the
garden and its habits, whether each habit is linked with Lahidno and how many
marks make a leaf, and any leaves already given. It does not hold the app's
settings.

**Settings → Import** reads a file you pick through the system file picker and
replaces the current garden with it. The app sees only the file you select.
Before replacing anything it keeps a private copy of the current garden, on the
device, so that **Undo last import** can bring it back once. That copy goes when
you use it or when you import again.

If you import a file from a different garden, made in version 1.9.0 or later,
that garden's leaves replace the ones kept in the app. The file Lahidno reads
follows only when a habit in the new garden is linked and that garden has a leaf;
until then it keeps the old leaves. A file made before version 1.9.0 does not say
which garden it came from, so after importing it the leaves already in the app
stay.

Neither feature needs a storage permission on Android: both go through the
system's own pickers, which hand the app a single file rather than access to
your device.

## Leaves for Lahidno

From version 1.9.0, a habit can give leaves to the tree in Lahidno, another app
of ours, if Lahidno is installed on the same iPhone (or on an iPad, where it runs
as an iPhone app). This is off by default, and you turn it on for each habit
separately. Days you marked before that count too, and importing a file in which
a habit was linked brings its link back.

Once a linked habit has earned a leaf, Habits Garden keeps a small file that
Lahidno can read. For each leaf it holds the name and icon the habit had when the
leaf was given, how many done marks the leaf took, the first and last day of
those marks, the leaf's number, and identifiers of the garden and the habit:
random ones, and the habit's number in the app. It also says when it was last
written.

Only these two apps can open the folder it is in. Habits Garden does not send the
file anywhere, but your device's own backup can include it. Lahidno reads the
file only after you also turn on “Habits from Habits Garden” in Lahidno, under
Settings → Modules; it then copies the leaves into its own data and keeps them.
They then go wherever Lahidno's data goes: your device's own backup, the backup
copies Lahidno makes, its exports, the folder outside the app if you chose one
there and, if you turned on sharing, your other devices.
[Lahidno's policy](LAHIDNO_PRIVACY_POLICY.md) covers its copies, its exports and
that folder.

Turning the link off stops new leaves; the leaves already given stay in the file.
The switch is shown only while Lahidno is installed, so turn the link off before
you delete Lahidno. If you delete Lahidno with a link still on, Habits Garden goes
on adding leaves to the file; to stop that, install Lahidno again and turn the
link off. If you delete Habits Garden and keep Lahidno, the file can stay with it.

## Buttons that open other apps

A few buttons in Settings open another app, and none of your garden goes with
them:

- **Privacy policy** (from version 1.2.0) opens this page in your browser.
- **Rate the app** and **Our other apps** open this app's page, or our other
  apps' pages, in the App Store or Google Play. The app may also, once, ask the
  store to show its own rating dialog; whether it appears is up to Apple or
  Google, and a rating you give goes to the store under its policy, as any
  store rating does.
- **Feedback** opens your mail app with our address and a subject line naming
  the app's version, your platform and your language. Nothing is sent unless
  you send the email yourself; if you do, we receive what you wrote and your
  email address, and use them only to answer you.

## Who else sees your garden

Nobody through the app — not the developer, not any third party. The only
copies outside the app and its widget are the ones described here: your device's
own backup, the leaves you chose to give to Lahidno, and any file you export
yourself.

## Deleting your data

A habit you dig up is kept for 30 days so it can be restored from the Herbarium,
hidden from the garden, then removed permanently. If you import a file during
those days, the copy kept for undoing that import can still hold the habit until
that copy goes. If the habit gave leaves to Lahidno, the name, icon and days
recorded in those leaves stay in the app, in the file Lahidno reads, in files you
export and, once Lahidno has read them, in Lahidno's own data. Deleting Habits
Garden removes everything it stored on the device, except the leaves file while
Lahidno is still installed; the copy inside Lahidno stays.

A copy can remain in your device's own backup until that backup is replaced
or you delete it there, and restoring it can bring the garden back — on
Android, reinstalling the app can restore it too. That is what the backup is
for. The developer holds no copy, so there is nothing we could restore or
delete for you.

## Children

The app is not directed at children and collects nothing from anyone, of any
age.

## App stores

If you installed the app from Google Play or the App Store, that store
collects its own data about the installation under
[Google's Privacy Policy](https://policies.google.com/privacy) or
[Apple's Privacy Policy](https://www.apple.com/legal/privacy/). That is
between you and them; the app itself neither sees nor receives any of it.

## Changes

If this policy changes, the date at the top changes with it, and the previous
wording stays in this file's history.

On 15 October 2026 this policy stopped saying that nothing is sent anywhere,
that there is no way for your garden to leave the device and that uninstalling
deletes all of it: the device's own backup and transfer had always carried the
garden, deliberately, and the app now says so instead of promising otherwise.
The same day it started naming the buttons that open other apps (they arrived
in version 1.1.0) and gave a direct contact address. On 16 October 2026 it
added the Settings link to this page, which arrives in version 1.2.0. On
23 December 2026 it added the optional Android permission for more precise
reminders, which arrives in version 1.9.0. It also updated the lists of
settings and of Android permission entries, and corrected what it says about
the widget: on Android, too, the app keeps a summary for it, and leaves that
summary out of the backup. On 24 December 2026 it described the leaves a habit
can give to Lahidno, and the random identifiers behind them, from version 1.9.0.

## Contact

Questions about this policy: **kulagin.andrew38@gmail.com**

The same address is shown on the app's store listings, under **Contact the
developer** on Google Play and **App Support** on the App Store.
