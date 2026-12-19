# Productivity features

My Desktop Pet keeps an eye on your time for you. Instead of a pop-up, a pet walks over and says it in a speech bubble.

All of these live on the **Notifications** page of the main window, in this order:
1. **Do not disturb**
2. **Break reminders**
3. **Sleep schedule**
4. **Calendar**
5. **To Do Lists** (marked **Coming soon**)

**Reset to defaults** at the bottom of the page brings back the default break, sleep and calendar settings.

- [Break reminders](#break-reminders)
- [Sleep schedule (bedtime reminders)](#sleep-schedule-bedtime-reminders)
- [Meeting reminders from your calendar](#meeting-reminders-from-your-calendar)
- [Do not disturb](#do-not-disturb)
- [How reminders reach you](#how-reminders-reach-you)
- [Recipes](#recipes)
- [What is not there](#what-is-not-there)

## Break reminders

After a long stretch of continuous work, a pet comes over and suggests a break.

| Setting | Choices | Default |
|---|---|---|
| **Remind me to take breaks** | on / off | **on** |
| **Remind me after** | 30, 45, 60, 90, 120 minutes | 60 minutes |
| **Minimum break** | 5, 10, 15 minutes | 5 minutes |

**What counts as work:** continuous use of the keyboard and mouse, not how long the app has been open.
- Short pauses do not reset the count.
- These count as a break:
  - being away from the computer for at least the **Minimum break**;
  - putting the PC to sleep;
  - locking it.
- If the app restarts, it continues the same work session.

**What the pet says:** for example, *"You've been working for 1 hour. Time to stretch?"* The bubble has two buttons:
- **Good idea** — you take the break. If you keep working anyway, the pet asks again in 20 minutes.
- **Later** — the pet asks again in 15 minutes.

If you don't answer, it asks again in 10 minutes. These three times are fixed; they are not settings.

## Sleep schedule (bedtime reminders)

The pets help you get to bed on time.

| Setting | Choices | Default |
|---|---|---|
| **Use sleep schedule** | on / off | **on** |
| **Bedtime** | any time | 23:30 |
| **Wake time** | any time | 07:30 |
| **Remind before bedtime** | 0, 15, 30, 45, 60 minutes | 30 minutes |
| **Remind me if I stay up late** | on / off | on |

**What happens:**
- **Before bedtime**, a pet comes over, yawns and lies down. It may say *"Bedtime soon... I'm getting sleepy"*.
- **At bedtime**, it asks *"It's bedtime. Shall we call it a day?"* with the buttons **Okay** and **A little longer**.
- **If you stay up late**, it asks again: *"It's getting late. Ready to wind down?"*. The gaps between these questions start at 30 minutes and grow to at most 3 hours.
- **At night**, the pets don't play. They say things like *"It's late... even pets need to sleep."*

The wake time only marks the end of the night. It is not an alarm.

## Meeting reminders from your calendar

A pet tells you about a meeting shortly before it starts.

| Setting | Choices | Default |
|---|---|---|
| **Remind me about meetings** | on / off | **off** |
| Calendars | **Windows Calendar**, **Outlook Calendar** | none connected |
| **Remind before a meeting** | 5, 10, 15, 30 minutes | 15 minutes |
| **Today's all-day events** | on / off | on |

**Connecting a calendar:**
- **Windows Calendar** uses the calendars stored on this PC. Outlook events may not be stored there.
- **Outlook Calendar** signs in to your Microsoft account.
- Both are read only.
- The app checks for new events every 2 minutes, for today and tomorrow.

**What the pet says:**
- Before a meeting: *"In 15 min: Team sync"*.
- With **Today's all-day events** on, once a day when you first sit down at the computer: birthdays, holidays and other all-day events, for example *"Today: Mom's birthday"*.

Each meeting is reminded once. A reminder that could not be delivered before the meeting started is dropped.

## Do not disturb

**Do not disturb** mutes notifications for all pets at once. It is also in the tray menu and in every pet's right-click menu.

While it is on:
- the pets don't start conversations and don't ask anything;
- their idle chatter is hidden;
- the break and bedtime reminders wait until you switch it off.

The pets keep living as usual, and you can still play with them. Off by default; the app remembers your choice.

## How reminders reach you

- **A pet delivers every reminder.** It walks to you and shows a speech bubble.
  - If no pet is on the desktop, nobody can deliver the reminder: keep at least one pet out.
- **No sound and no Windows notification** come with reminders.
- **In the background.** Closing the main window only hides it; the app keeps running in the system tray, and the reminders keep coming. With **Launch when you sign in to Windows** (Settings → General) it starts in the tray by itself.
- **On top of other windows.** Pets stay on top of other windows.
- **Full-screen apps** (games, videos, presentations):
  - with **Show pets over full-screen apps** on (the default), pets stay on top;
  - with it off, the pets on that screen step aside and stay quiet, and reminders wait until you leave full screen.
- **When reminders wait:**
  - while **Do not disturb** is on;
  - while you are away from the computer;
  - break reminders also wait during your night and shortly before bedtime.

## Recipes

### "I work in 50/10 blocks"

The app has no 50-minute choice. Pick the nearest:
1. **Notifications → Break reminders:** turn on **Remind me to take breaks**.
2. Set **Remind me after** to **45 minutes** and **Minimum break** to **10 minutes**.
3. Keep at least one pet on the desktop.

Ten minutes away from the keyboard counts as a full break, and the next block starts.

### "I study and want regular breaks"

1. Set **Remind me after** to **30 minutes** (the shortest) and **Minimum break** to **5 minutes**.
2. Before an exam or a call where you mustn't be interrupted, turn on **Do not disturb**. The reminders wait; switch it off afterwards.

### "I stay up too late at the computer"

1. Turn on **Use sleep schedule**, set your **Bedtime** and **Wake time**.
2. Set **Remind before bedtime** to 30 or 60 minutes and keep **Remind me if I stay up late** on.

### "I miss meetings"

1. Turn on **Remind me about meetings** and connect **Outlook Calendar** (or **Windows Calendar**).
2. Set **Remind before a meeting** to 5–15 minutes.

## What is not there

My Desktop Pet does not have:
- a Pomodoro timer, countdown or stopwatch;
- a clock widget;
- alarms;
- drink-water reminders, or a separate stretch reminder (only the break reminder above);
- the 20-20-20 eye rule (the shortest break interval is 30 minutes);
- statistics of your time at the PC;
- a focus mode.

It does not read the Windows Focus Assist setting and does not change its behaviour on battery power. The **To Do Lists** section is marked **Coming soon**.
