# Better reminders for the stock Calendar of Sailfish OS

Birthday reminders, a sound and a snooze interval for each calendar or event, and an alarm screen that you can use without aiming.

**This is not a new application.** It adds features to the apps that come with the phone: the **Calendar** and the **alarm screen**. Your calendars, events, contacts and accounts stay where they are, and nothing new appears in the app grid.

Tested only on the **Jolla Phone (2026)** with **Sailfish OS 5.2.0.22** (aarch64).

![Alarm screen, birthday details and reminder options of a calendar](screenshots/overview.png)

All the screenshots show a made-up person and made-up calendars.

## Why

My Nokia N9 rang at 10:00 on the day of each birthday. Sailfish OS lists the birthdays of your contacts in the Calendar, but never rings for them: Jolla turned that off in 2013, because many contacts then came from social networks. This project brings the reminder back as an option, **off by default**, and improves the other Calendar reminders along the way.

## What it adds

| Where | Stock | With this project |
|---|---|---|
| Birthdays | never ring | ring at the time you choose, e.g. 10:00 |
| Snooze interval | 5 minutes | your choice, for each calendar or event |
| Last ring of the day | no limit | your choice, e.g. 22:00 |
| Sound | one for all the calendars | one for each calendar or event, from the Jolla tones or your Music folder |
| Alarm screen | pull down and aim at a menu item | swipe down to snooze, swipe up to stop, big button for the details |
| Birthday details | date and calendar only | photo of the contact, birth date, age, ring times |

### The alarm screen

![Alarm screen](screenshots/alarm.png)

- **Swipe down**, anywhere on the screen: snooze. It rings again after the snooze interval.
- **Swipe up**, anywhere on the screen: stop.
- **Big button in the middle**: stop, and open the event in the Calendar.

It applies to all the Calendar reminders, not only to birthdays. Clock alarms and timers are unchanged.

### Options for each calendar

![List of calendars and options of the Birthdays calendar](screenshots/settings.png)

In the Calendar app, open **Settings** and scroll to **Reminders by calendar**:

- **Sound**: the usual Calendar sound (the one of the phone's sound settings), another one, or none.
- **Snooze every**: hours and minutes between two rings.
- **Last ring**: no ring later than this time of the day.
- For **Birthdays** only: the **Reminder** switch and the **Time**.

With 10:00, every 4 hours and a last ring at 22:00, a birthday rings at 10:00, then at 14:00, 18:00 and 22:00 if you snooze it each time. The ring times are shown under the options.

### Options for one event

![Options of one event and choice of the sound](screenshots/event.png)

The details page of an event that has a reminder shows the same options. Each one follows the calendar, marked "(as the calendar)", until you change it.

- **As the calendar** always stays at the top of the sound list, so you can go back with one tap.
- **Use the calendar options** removes all the changes made to that event.
- Tap a sound to listen to it, tap it again to stop.

The time of an ordinary reminder is still set in the event itself. All the birthdays ring at the same time.

## What is modified on the phone

| Part | What it is | Change |
|---|---|---|
| Calendar (`jolla-calendar`) | stock app | Patchmanager patch: `SettingsPage.qml`, `EventViewPage.qml` |
| Alarm screen (`jolla-alarm-ui`) | stock app | Patchmanager patch: `jolla-alarm-ui.qml`, `AlarmDialogBase.qml`, `CalendarAlarmDialog.qml` |
| `contactsd` 1.5.0 | stock system service, open source | rebuilt package: puts a reminder on the birthdays when you ask for it |
| `mkcal` 0.7.33 | stock system library, open source | rebuilt package: accepts a reminder later than the start of an event (10:00 on an all-day event) and its snooze interval |

The two packages are needed only for the birthday reminders. Without them, the patch should still give the alarm screen, sounds, snooze intervals and last ring for the other calendars, but I have not tested it that way.

## Privacy and sync

- Nothing is sent anywhere. The options are stored on the phone (dconf), not in the events, so a Google sync neither sees them nor erases them.
- The Calendar gets no new permission: its sandbox is unchanged. That is why the sound is chosen by browsing the Music folder instead of the media library.

## Install

You need [developer mode](https://docs.sailfishos.org/Support/Help_Articles/Enabling_Developer_Mode/) and [Patchmanager](https://openrepos.net/content/patchmanager/patchmanager) 3.x. Back up your data first: two system packages are replaced.

**1. Keep the stock packages**, to be able to go back. As root (`devel-su`):

```
mkdir -p /root/stock && cd /root/stock
pkcon -p -y download . contactsd mkcal-qt5
```

**2. Install the two rebuilt packages** from the [release page](https://github.com/bigbob-fun/sailfishos-patch-calendar-reminders/releases). As root, in the folder where you downloaded them:

```
rpm -Uvh contactsd-1.5.0+bigbob.fun*.aarch64.rpm mkcal-qt5-0.7.33+bigbob.fun*.aarch64.rpm
```

Then restart the phone.

**3. Install the patch.** As root, copy the `patch` folder to `/usr/share/patchmanager/patches/bigbob.fun-calendar-birthday-reminder/` (it must contain `patch.json` and `unified_diff.patch`). In Settings → Patchmanager, apply **Calendar reminders: sound, snooze, birthdays (bigbob.fun)**, then close and reopen the Calendar.

**4. Turn the birthdays on**: Calendar → Settings → Reminders by calendar → Birthdays → **Reminder**.

### Uninstall

1. Turn the birthday **Reminder** off, then unapply the patch in Patchmanager.
2. As root, put the stock packages back, then restart the phone:

```
cd /root/stock && rpm -Uvh --oldpackage contactsd-*.rpm mkcal-qt5-*.rpm
```

### Build the packages yourself

The changes are in [`packages`](packages), as patches on the source code published by Jolla:

```
git clone https://github.com/sailfishos/mkcal && cd mkcal
git checkout 295ed6f && git am /path/to/packages/mkcal-0.7.33/*.patch
sfdk config target=SailfishOS-5.2.0.22-aarch64 && sfdk build
```

Same steps for [contactsd](https://github.com/sailfishos/contactsd), from commit `79b20ce`.

## Limits

- Tested only on the Jolla Phone (2026), Sailfish OS 5.2.0.22. The patch declares only that version as compatible.
- A Sailfish OS update may put the stock packages back. The birthdays then stop ringing until new packages are built.
- The added texts are in French when the phone language is French, in English otherwise.
- The ring time of the birthdays is common to all of them.
- The "last ring" setting decides whether a snoozed reminder rings again. It does not prevent the first ring.
- The age is wrong for a contact whose birthday has no year (not tested).

## See also

[Topic on the Sailfish OS forum](https://forum.sailfishos.org/t/37937): questions and feedback.

[Birthdays: date and age on the home screen](https://github.com/bigbob-fun/sailfishos-patch-calendar-birthday-age): my other patch, for the Calendar widget of the Events view. They are independent and work together.

## Licence

- My changes to the Calendar and to the alarm screen: BSD 3-Clause, see [LICENSE](LICENSE). The context lines inside `unified_diff.patch` come from Jolla's files and remain under their original licences (proprietary, © Jolla Ltd.).
- The patches for contactsd and mkcal, and the packages built from them, keep the licences of these projects (LGPL).

---

*(Written with help from Claude Code; tested and checked by me.)*
