# UI patterns from shipped apps

Research for issue #6, "How do shipped apps design countdown, reminder and wallpaper screens?".

- **Source:** the Mobbin connector (screen and flow search), searched on 2026-12-04. Every link below opens the screen or flow on Mobbin.
- **Platform:** every example is an **iOS** screen. The connector searches iOS and web only and has no Android filter, so no Android example could be retrieved for any area. Treat each pattern below as "seen on iOS only".
- **What is reported:** only what the returned screenshots show. Each "What suits this app" paragraph is a recommendation with its reasoning, not something a screenshot shows.
- Vocabulary follows `GLOSSARY.md` (Countdown, Pinned Countdown, Alert, Ping, Time's up). Words such as "reminder" and "event" appear only where they are the label on another app's screen.

## Answer

The patterns the prototypes should start from:

1. **List of Countdowns.** One list ordered by soonest deadline, with a labelled "Pinned" section at the top (Apple Notes, Cursor, Garmin Connect's "Primary event"). Pick Pinned Countdowns in a picker whose title counts toward the cap, as Digg does with "Pin Communities 0/3". Reorder only the Pinned section, in an edit mode with drag handles (Apple Photos, Starling, SiriusXM).
2. **Create and edit.** One form, not a wizard: title, then date and time as two tappable chips that open the system pickers (Fixtured, Snapchat, WhatsApp). Repeat is one row that opens a short preset list worded from the chosen date, such as "Monthly on the 19th" (Monzo, Discord, Wise). Alerts are a list of lead-time presets the person adds to, with "Custom" last (Rodeo, Google Calendar, Apple Reminders). Pings are a single-choice frequency list (Waking Up, Realtor.com), with an optional daily window (Vocabulary, 5 Minute Journal).
3. **Time remaining.** At a glance, show the two largest units with unit letters: "5d 2h left" (Once), "14w 1d" (Garmin Connect). Far away, show days only: "163 days to competition" (Alma). Close, switch to ticking hours, minutes and seconds with a label under each number (Fanatics Live, DoorDash). In the last stretch, change colour as Duolingo's dark red "Last chance" card does. In detail, put the absolute date next to the number (Alma, Fanatics Live).
4. **Wallpaper and theme.** A grid of built-in themes with the person's own photo as the first tile (Opera, WhatsApp), each thumbnail carrying sample text so legibility is visible before choosing (stoic., Headway, Linktree). Then a full-screen preview in lock-screen context with one "Set" button (Me+, Opera, Headway).
5. **Onboarding.** One screen before the system permission prompt: a benefit headline, a mock of the real notification, one primary button and a visible skip (Luma, Slack, Brilliant), with one example per kind of notification as Fixtured shows. For a system setting, numbered steps beside a phone illustration, ending in a button that leaves for the system screen (Truecaller, Vocabulary, Duolingo). When the permission is off later, an inline banner with "Open settings" (Google Drive, Spotify).
6. **Empty states and history.** Empty: a small icon or illustration, one sentence and one create button (Grok, Dropbox). History: a two-way "Upcoming / Past" switch on the same screen (Canopi, Strava, Meetup, GroupMe), with rows grouped by month or year (Muse, Lloyds) and a status label per row (BlaBlaCar, Queue).
7. **Widgets and lock screen.** One-Countdown widget: one large number, its unit and the title, optionally over a photo (Polarsteps). Three-Countdown widget: three rows, each a title plus one value (Todoist, Microsoft Outlook, Cursor's lock-screen card). Lock screen: title plus short time remaining in a card low on the screen (Once).

## 1. Lists of countdowns, deadlines, reminders or events; marking, pinning and reordering

Searches run: "countdown app list of countdowns", "event countdown app home screen", "upcoming events list showing days left until each event", "upcoming bills list with due dates", "reminders app list with pinned items", "reorder list items with drag handles", "pinned limit reached message".

### Apps and screens found (all iOS)

Lists of dated items:

- [Garmin Connect, My Events](https://mobbin.com/screens/e956b035-0fb8-4ff9-8b04-28b4e214f13e?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a "Primary event" section holding one event with a "Change" action and a "Countdown 14w 1d" row under it, then an "Upcoming events" section with an "Edit priority" action.
- [Canopi, Next / Past](https://mobbin.com/screens/69d3d0ae-1452-4bd6-a462-49c8f26ec0e1?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): the screen title is a "Next / Past" switch. Each event has a small "In 3 Days" chip above a large title. A floating "+" button adds one.
- [Rocket Money, Recurring](https://mobbin.com/screens/01d9cc58-851a-4e29-9b1b-a6f0bef3b85d?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): "Upcoming / All" tabs; "Coming later" rows with the name, "in 9 days" under it and the amount at the right.
- [Ubank Money App, Upcoming bills](https://mobbin.com/screens/aa1a374b-ac27-4f23-9f7c-a1e3fe6d9e8b?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a vertical timeline where each entry is headed "Due in 29 days · Tue 1 Jul", relative time first and the date second.
- [Up, Upcoming](https://mobbin.com/screens/f74de08d-881e-46b4-bb44-1715b802d238?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a timeline with the day at the left of each row; the item that is due is labelled "Due" in the accent colour.
- [Cleo, Bills due](https://mobbin.com/screens/9224a5eb-dc3a-4d9b-b17b-e43aff643c01?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): two sections, "Bills this budget" and "Future bills", with an "Add a bill" button fixed at the bottom.
- [Mercury, Scheduled](https://mobbin.com/screens/7cc96da8-f0a8-4c9c-8ab5-cd2d49531a74?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): one card per item with "Tomorrow" under the name and a second line stating the repeat: "Pay once on 29 Oct 2025" or "Pay monthly on the 28th".
- [Strava, club Events](https://mobbin.com/screens/19cf74bc-5fc2-4e71-97bd-e1806025eeea?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp) and [Meetup, group events](https://mobbin.com/screens/d424e651-5d6b-40b9-8994-d396e1464bcd?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): an "Upcoming / Past" segmented switch above the list. Strava shows each date as a calendar-leaf tile.
- [Attio, My tasks](https://mobbin.com/screens/c45cd1e7-9589-42fd-8408-b8a6fe179a4b?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): collapsible "Today", "Upcoming" and "Completed" sections with counts; each row has a date chip, and a late item's chip is red and reads "6 days ago".

Pinning and marking the most important:

- [Apple Notes, notes list](https://mobbin.com/screens/ff5bb02d-d35d-4eb6-80ce-e6668947104a?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp) and [Cursor, All Agents](https://mobbin.com/screens/968ea1e2-797e-46cf-a30b-b6551cc0375e?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a "Pinned" section header at the top of the same list, followed by the rest under a second header.
- [Digg, Pin Communities](https://mobbin.com/screens/0175c30b-c3b6-4039-bbb6-f284dc0489e4?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a picker titled "Pin Communities 0/3" with "Done". The cap of three and the running count sit in the title.
- [Apple Photos, Pinned](https://mobbin.com/screens/a09aa2c2-486d-4e86-a920-54143f6e9cec?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): one sheet does both jobs. Pinned rows have a red minus and a drag handle; a "Suggestions" section below has rows with a green plus.
- [Apple Maps, Pinned](https://mobbin.com/screens/87abb936-af75-4a64-8e0e-5185f23ad7ef?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a "Pinned" group, then suggestions each with a pin icon at the right.
- [Craft, Tasks](https://mobbin.com/screens/d43e4958-083d-477b-a99c-ee0c4284f7f4?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): "Pin" is an entry in a pop-up menu on the task list.
- [X, Pinned hashtags](https://mobbin.com/screens/9b23f87e-c127-47d6-ad95-bc68896a0c19?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): pinned rows with drag handles, one row lifted mid-drag.

Reordering:

- [SiriusXM, Edit](https://mobbin.com/screens/a29d4250-9d1a-4d95-bb99-6c5f6cb28178?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): edit mode with Cancel and Save, a dismissible hint "Press and drag an item to move it.", a handle at the left of each row and a delete icon at the right.
- [Starling, Reorder Spaces](https://mobbin.com/screens/d810aebe-5441-4228-99c5-8af010a10fd6?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a sheet with Close and Save and one line of instruction; handles at the right.
- [Hevy, Reorder](https://mobbin.com/screens/e6ea3069-8ef6-47c6-9358-fec40bef4368?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Numo, Reorder](https://mobbin.com/screens/a2117024-cb61-4360-b675-6fe6f18eb848?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Bevel, Reorder exercises](https://mobbin.com/screens/67246ea6-180e-4f18-a15a-a9fe7756b0e6?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Canva, Edit order](https://mobbin.com/screens/719e5c94-4bb8-4112-95bc-c3e840ea0e1d?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Linktree, Reorder services](https://mobbin.com/screens/3dfe97c9-6ee6-4adb-b849-7c15e146a6ed?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a separate reorder screen or sheet with a handle on every row. Hevy and Numo add a remove control on the same rows; Canva numbers the rows.
- [Rocket Money, Customize Dashboard](https://mobbin.com/screens/08e5646c-aa94-482f-ba8c-216eae2c71e3?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): handles plus an on/off switch per row, and a "One Card Required" note beside the section header.

Reaching a cap:

- [Starling, Connected Space limit](https://mobbin.com/screens/ad20f182-7e58-4e96-8375-bbd8f12265f1?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a full sheet that states the limit and what to do: "You already have 1, which is the limit… you'll need to archive an existing one."
- [Rivian, key limit](https://mobbin.com/screens/4dede705-8ea4-48f4-9ed5-f853edc9cf6b?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a bottom sheet, "You've reached the key limit", with the number allowed and the way out.

### Patterns that recur

- Rows carry three things: a title, the relative time ("in 9 days", "In 3 Days", "Tomorrow") and the absolute date. Which of the last two is larger differs by app; the bill and trip apps put relative time first.
- Sections split the list by time or status ("This budget / Future", "Today / Upcoming / Completed"), or a two-way switch separates upcoming from past.
- The important items sit in a labelled section at the top of the same list, not in a separate tab.
- Reordering happens in a distinct edit mode or sheet with visible handles and an explicit Save or Done. No returned screen shows reordering by long-press in the normal list.
- A cap is stated in the picker (Digg) or explained in a sheet when hit (Starling, Rivian), with the way to free a slot.

### What suits an app whose only job is showing time remaining

Start from one list ordered by soonest deadline, where the time remaining is the largest thing in each row and the date is the secondary line. The ordering then needs no control, because the deadline already decides it. Put Pinned Countdowns in a "Pinned" section at the top, as Apple Notes and Cursor do, so the person sees in the app the same three they will see on the lock screen. Choose them in a picker that shows "n/3" in its title, as Digg does: the cap is known before it is reached, which avoids an error sheet for a rule that is part of the product. Garmin Connect is the closest single reference: one elevated item with a "Change" action, a countdown value directly under it, and "Edit priority" for the rest. Offer drag-handle reordering only inside the Pinned section, since that is the only place order is the person's choice.

## 2. Creating and editing a dated item: date and time, repeat, notification lead times and frequency

Searches run: "new reminder form with date, time and repeat", "create event screen with date and time picker", "repeat options picker for a recurring event", "event alert time options such as 1 day before", "notification frequency setting, how often to be reminded", "reminder settings with number of notifications per day".

### Apps and screens found (all iOS)

The form, date and time:

- [Fixtured, New Event](https://mobbin.com/screens/70b23371-d26d-4891-b5e3-3d5a87f69616?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): one grouped form. Title; an "All-day" switch; "Starts" with a date chip and a time chip; "Repeat: Never"; "Alert: None". Close and confirm buttons sit in the top corners.
- [Snapchat, New Plan](https://mobbin.com/screens/31961a56-8a1b-4864-b120-5665de4c634a?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [GroupMe, New Event](https://mobbin.com/screens/1cfd5746-837e-4afd-8f81-966db1d00f5b?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [WhatsApp, Create event](https://mobbin.com/screens/fe0e51fb-e02b-41f0-871b-1e7c61497199?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): the same date chip plus time chip pair. Tapping a chip opens a wheel inline (WhatsApp) or in a pop-over (GroupMe).
- [Luma, Create Event](https://mobbin.com/screens/d05ce40a-de15-49ca-8c34-84f817d39f27?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): one row, "Start: Tue, Jun 30 at 5:00 PM", opening a single wheel that combines day, hour and minute, with "Today" as a named day.
- [Apple Reminders, New Reminder](https://mobbin.com/screens/a0a98bdb-52b7-4e57-9ffc-19a82e64731d?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): time is optional behind a switch that reveals an inline wheel; "Repeat" and "End Repeat" rows follow, the second with a "Never / On Date" menu.
- [Amazon Alexa, Add Reminder](https://mobbin.com/screens/c4008ec9-fa32-4e60-b443-8df6318b306b?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp) and [Add Event](https://mobbin.com/screens/5d760b11-b9a8-42d3-a3b8-25ba1f7bb6b8?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): label at the left, value at the right in the accent colour, for Date, Repeat ("Does not repeat") and Time.
- [Discord, event details (step 2 of 3)](https://mobbin.com/screens/45c4ddea-d329-4aa3-8892-38a3749b998f?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a stepped flow; separate date and time fields and an "Event Frequency" drop-down.
- [Meta AI, reminder editor](https://mobbin.com/screens/66acc71c-8729-4ec0-a900-0777978c21ba?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): title, a switch for date and time, and a month calendar shown inline.
- [Evernote, Reminder](https://mobbin.com/screens/4b543479-9f11-4de3-842a-7d81ac31cf2e?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): Date and Time rows plus a "Suggested" list of one-tap choices: "Tomorrow, 9:00 AM", "In 2 days", "In 1 week".

Repeat:

- [Monzo, Schedule](https://mobbin.com/screens/12af3a3b-f3b4-43ed-9e4a-7398c8e144df?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a single-choice list worded from the chosen date: "Doesn't repeat", "Every day", "Every week", "Every 2 weeks", "Monthly on the 19th", "Every year", "On the last day of the month".
- [Wise, Schedule payment](https://mobbin.com/screens/99e0cdf3-1da5-4a22-8b80-c6091991ca53?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): each option has a second line saying what it means for this date: "Weekly: Every Sunday", "Monthly: 23 of every month".
- [Discord, Event Frequency](https://mobbin.com/screens/2afd551b-f096-44f7-88b9-f8e79297149d?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): "Does not repeat", "Weekly on Tuesday", "Every other Tuesday", "Monthly on the first Tuesday", "Annually on Oct 07", in a bottom sheet.
- [Saturn Calendar, New Event](https://mobbin.com/screens/3a67d827-e5d0-4136-94b7-752e2f170ecb?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a pop-up menu on the "Repeats?" row: Never, Every day, Every week, Every 2 weeks, Every month, Every year.
- [Microsoft Outlook, Repeat](https://mobbin.com/screens/dd54cf69-e606-4f55-82c1-5b9f029b41d1?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): None, Daily, Weekly, Monthly, Yearly, then "Interval" and "Until" rows and a one-line summary: "Repeats daily until 11 Sep 2026".
- [Structured, Repeat](https://mobbin.com/screens/1a370844-e95e-48d4-af3c-fd5c670b967c?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a "Once / Daily / Weekly / Monthly" segmented control, an "Every month" stepper, a start date, "Set End Date" and the note "This task repeats indefinitely."
- [Insight Timer, Repeat](https://mobbin.com/screens/1876d1d6-f7fd-4aba-8942-fd20c87e62e5?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [ChatGPT, Custom](https://mobbin.com/screens/75230ae8-6281-47cc-8b2f-df9509d627d6?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Strava, New Event](https://mobbin.com/screens/3156d7b7-d71d-4990-b6ad-860ce750f666?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): fuller builders with a frequency, an "every N" value and a day picker. ChatGPT adds a sentence summary, "Event will occur every week."
- [GoodRx, refill reminders](https://mobbin.com/screens/f1bf6e00-d4d0-4095-9c7b-3fd2dc49d816?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): an inline calendar for the next date and a segmented "28 days / 30 days / 90 days / Custom" interval on the same screen.

Notification lead times (the nearest match to Alerts):

- [Rodeo, Reminders](https://mobbin.com/screens/7e9ee657-b95b-4c8e-bba2-7b6171e6683d?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a sheet listing the current ones as removable rows ("1 week before", "1 day before", "1 hour before") with "+ Add reminder" below.
- [Google Calendar, event editor](https://mobbin.com/screens/02726986-2a8b-472f-a0a5-b39d56872624?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): each notification is its own row with "Add another notification" under them; the menu offers "Day of the event at 9:00 AM", "The day before at 9:00 AM", "1 week before…", "Custom…".
- [Apple Reminders, Details](https://mobbin.com/screens/7e663498-1bc7-4e00-9b74-5eacc1668147?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): one menu running from "5 minutes before" to "1 month before", with "None" first and "Custom" last.
- [Amie, Reminders](https://mobbin.com/screens/5b8cbf91-f165-438c-aeab-95e85fb44446?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): every preset is a row with its own switch, from "At start of event" to "1 hour before", so several can be on at once; "Custom +" is the last row.
- [Nike, Notify Me](https://mobbin.com/screens/b0e51ce0-452a-46ba-8366-485a4dc80e4f?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): three switches only: "1 week before", "1 day before", "15 minutes before".
- [Structured, Add Alert](https://mobbin.com/screens/5f61ff27-4c98-41a5-93e4-c3c63b5b6b4f?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a wheel reading "0 hours 15 min before" with quick chips "1m / 15m / 30m" and an "Add Alert" button.
- [Runna, Select Reminder Time](https://mobbin.com/screens/980d1578-59b4-4541-8e2e-527c655eccc5?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): presets phrased in everyday terms: "6pm (night before)", "9pm (night before)", "6am".

Notification frequency (the nearest match to Pings):

- [Waking Up, Interval Time](https://mobbin.com/screens/97d4fdeb-ef0c-4340-bc88-7e82a80446a4?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a single-choice list: "No Interval Bell", "Every Minute", "Every 2 Minutes", "Every 5 Minutes", "Every 10 Minutes", "Halfway".
- [Realtor.com, Notification settings](https://mobbin.com/screens/81321dde-b10d-42e8-8000-3c68e6dd5d1c?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): "None / Once a day / As they come in".
- [Binance, Frequency](https://mobbin.com/screens/c88862e3-b831-4cf9-8c13-871a4fb238e5?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): three options, each with a second line stating the volume: "More often: Up to 10 times a day", "Less often: Up to 3 times a day".
- [Vocabulary, Edit reminder](https://mobbin.com/screens/e17281e7-8944-4016-ad58-6dc56cccc88d?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): "How many" with minus and plus ("4x"), "Start at" and "End at" times, and a row of weekday circles. Its [Reminders list](https://mobbin.com/screens/194a89c5-906c-4158-b32a-8bbcadb1e2fb?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp) sums each one up as "3x · Every day · 9:00AM-12:00PM" with a switch.
- [5 Minute Journal, Reminders](https://mobbin.com/screens/c34722c8-d76d-46bb-a2a0-e6e591e3e41b?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a slider labelled "I want 5 reminders a day" with "From" and "To" times.
- [Mindvalley, reminder time](https://mobbin.com/screens/d674fb6a-0827-4a2c-bf83-6586503d133d?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp) and [stoic., reminder times](https://mobbin.com/screens/96c48da3-a75f-4fd7-a7a3-d312ea6b2222?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): "Once a day / Twice a day" buttons, or up to three named times each with a switch.

### Patterns that recur

- Creation is a single scrolling form with the title first. Only Discord splits it into steps.
- Date and time are two separate chips or rows showing the current value, and each opens the system picker inline or in a pop-over. Time is optional behind a switch in Apple Reminders and Meta AI.
- Repeat is one row showing the current value ("Never", "Does not repeat"). It opens a short list of presets, and the better lists are phrased from the chosen date. A custom builder is a second level, not the default.
- Lead times are presets plus "Custom". The apps differ on how many can be active: one from a menu (Apple Reminders), several switches (Amie, Nike), or an add-and-remove list (Rodeo, Google Calendar).
- Frequency is a short single-choice list, or a count with a daily start and end time.
- A plain-sentence summary of the outcome appears in Outlook, ChatGPT, Structured and Mercury.

### What suits an app whose only job is showing time remaining

A Countdown has a title and one target date and time, so the form can be shorter than any of these: title, a date chip, a time chip, then three rows for Repeat, Alerts and Pings, each showing its current value. Use the system date and time pickers behind the chips, as Fixtured and Snapchat do; nothing in the results suggests a custom picker earns its cost. For Repeat, copy Monzo and Wise: a single-choice list phrased from the chosen date, since a Repeating Countdown only needs "when does it start counting again". For Alerts, the add-and-remove list (Rodeo, Google Calendar) fits best, because an Alert is a one-off at a lead time and a person may want several, including one at the deadline itself; Amie's "At start of event" row is the equivalent preset. For Pings, a single-choice frequency list in the style of Waking Up and Realtor.com is the simplest match. Vocabulary and 5 Minute Journal show the extra control worth testing: a daily window so repeating notifications stay inside waking hours. A one-line summary under each row, as Mercury and Outlook do, lets the person check the result without opening it.

## 3. How time remaining is displayed, at a glance and in detail, far away and close

Searches run: "countdown to a date in days, hours, minutes and seconds", "deadline approaching with time left shown in urgent state", "countdown finished, time is up screen", plus the list searches in area 1.

### Apps and screens found (all iOS)

Far away (days or weeks):

- [Garmin Connect, My Events](https://mobbin.com/screens/e956b035-0fb8-4ff9-8b04-28b4e214f13e?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): "14w 1d", two units with unit letters, in a labelled "Countdown" row.
- [Alma, Manage competitions](https://mobbin.com/screens/2e73e6b5-2e40-464e-bdd7-561fd9782ec7?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): the date "13 Jun 2026" is large, and "163 days to competition" sits under it with a calendar icon.
- [MacroFactor, Strategy](https://mobbin.com/screens/1b4ce7f7-79c4-4cd5-a8c4-a18cfd850ef2?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): "7 DAYS" in capitals inside a ring, with "until check-in" under it.
- [Duolingo, Suit Event](https://mobbin.com/screens/9f5376b7-6952-41dd-9de4-eebb79c72a6a?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a clock icon and "20 DAYS" under the title.
- [Ubank Money App](https://mobbin.com/screens/aa1a374b-ac27-4f23-9f7c-a1e3fe6d9e8b?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Rocket Money](https://mobbin.com/screens/01d9cc58-851a-4e29-9b1b-a6f0bef3b85d?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Canopi](https://mobbin.com/screens/69d3d0ae-1452-4bd6-a462-49c8f26ec0e1?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): "Due in 29 days", "in 9 days", "In 3 Days" as a sentence fragment in list rows.

In between (days and hours):

- [Joi, event detail](https://mobbin.com/screens/91561e9e-aa39-426f-b774-557819a529e6?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): the date and time at the top, the title, then a full-width pill reading "In 13 days and 23 hours".
- [Once, lock-screen card](https://mobbin.com/screens/92eef9f6-ebe1-4195-8ebf-c06ebfe56384?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp) and [Dynamic Island](https://mobbin.com/screens/ddf569d6-e636-4b69-9e66-1f8fce6f86fa?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): "5d 2h left" beside a clock icon, under the title.
- [Crypto.com, Upcoming Events](https://mobbin.com/screens/2ad21cac-720c-4568-9433-7ee1aa66c845?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): "Starts in 04D 01H 31M 05S", four units on one line with small unit letters.
- [DoorDash, DashPass Trivia](https://mobbin.com/screens/d078a30c-209b-46a5-921b-d1d3eed1c75c?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): four two-digit numbers side by side with "days / hrs / min / sec" under them.
- [Life Reset, home](https://mobbin.com/screens/f09ee87b-f39a-4104-a2ee-cde344e4fa00?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): "29 h 47 m" under a small "Next monster" label.

Close (hours, minutes, seconds):

- [Fanatics Live, show countdown](https://mobbin.com/screens/82cdce39-f1ad-4d74-a4ea-e8cd17cdc9cb?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): "Show starts Today - 7:00 PM" above a large "04 : 05 : 21" with "hrs / min / sec" beneath.
- [Lapse, Develops in](https://mobbin.com/screens/b59bdbee-12de-4995-b037-3964264f4674?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a small label "Develops in" above a large "11:59:59" in one accent colour.
- [stoic., home](https://mobbin.com/screens/62a9fc87-4ce2-4424-8c7e-6ab5f997b760?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a sentence, "Tomorrow's activities will be ready in", then "9hr 21min 47sec" in bold.
- [Structured, task detail](https://mobbin.com/screens/f724a5db-76fd-4df5-92e6-88ab2a51ebb9?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): the title and time range, then a very large "29:53" with "REMAINING" under it.
- [Waking Up, timer](https://mobbin.com/screens/c07eb338-1b01-402f-9819-95e86a9cc377?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): the remaining time large, with a bar below reading "Timer finishes at 4.12 PM".
- [Brick, Dynamic Island](https://mobbin.com/screens/0b264e6e-5f6b-411f-9bc0-5177c9d08580?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): "1h 15m 12s" with unit letters.

Urgent, the last stretch:

- [Duolingo, lock-screen card](https://mobbin.com/screens/269fa3a3-12a4-4b07-b3d3-87cfce4b95aa?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): the card turns dark red, with "1:48:13" and "Last chance" under it.
- [BeReal., lock-screen card](https://mobbin.com/screens/237d50a1-7845-4be2-a2d2-b4a7cdbe9245?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): warning icons around the title and a large "1:11".
- [DoorDash Dasher, Dash Paused](https://mobbin.com/screens/731d968c-6684-49d4-9c6c-2e7c3435db04?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a red ring around "34:48", with a sentence saying what happens at zero.
- [Placify, offer](https://mobbin.com/screens/3866cef7-dea3-4979-bb93-edab028f59ec?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): the time in a red pill.

At or past zero:

- [Quizlet, game](https://mobbin.com/screens/9a9bf6a6-24ed-449c-b866-d9b21456dfc5?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): the words "Time's up!" replace the timer.
- [Opal, timer](https://mobbin.com/screens/44c98949-fd76-4334-a2b8-9ccb9fd28ed1?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): the display stays at "00:00".
- [Attio, My tasks](https://mobbin.com/screens/c45cd1e7-9589-42fd-8408-b8a6fe179a4b?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a late item's date chip turns red and counts up, "6 days ago".

### Patterns that recur

- The number of units shrinks with distance. Far away: one unit (days) or two (weeks and days). Mid-range: two units ("5d 2h", "In 13 days and 23 hours"). Close: hours, minutes and seconds, ticking.
- There are two formats. Compact with unit letters ("14w 1d", "5d 2h left", "1h 15m 12s") appears in rows and small surfaces. Large separate numbers with a word under each appear on full screens (Fanatics Live, DoorDash).
- A short label says what the number means: "until check-in", "to competition", "Develops in", "REMAINING", "left".
- The absolute date or end time sits beside the relative time on detail screens (Alma, Joi, Fanatics Live, Waking Up).
- Urgency is shown with colour: a red card, ring or pill. Words reinforce it in Duolingo and BeReal.
- Rings and progress bars appear where the thing has a fixed length: session timers, deliveries, and MacroFactor's weekly check-in.

### What suits an app whose only job is showing time remaining

Use one rule for precision and apply it on every surface: show the two largest non-zero units with unit letters ("14w 1d", "5d 2h", "3h 12m"), and switch to ticking hours, minutes and seconds only inside the final day and only where the surface can update every second. That gives the list, the widgets and the lock screen the same short string, which Once and Garmin Connect show reading well at small sizes. On the Countdown's own screen, use the large-numbers-with-labels layout from Fanatics Live and DoorDash and print the target date and time next to it, as Alma and Joi do, since the date is what the person checks the number against. Take the colour shift for the last stretch from Duolingo's card. Leave out rings and progress bars: in the results they belong to things with a fixed length, and the glossary says a Countdown shows time remaining and no progress. For Time's up, Quizlet's plain words in place of the digits are the only direct precedent found.

## 4. Choosing a wallpaper, background photo or theme, with a preview

Searches run: "choose wallpaper screen with preview", "theme picker with background preview", "full-screen wallpaper preview with a set button", and the flow search "setting a lock screen wallpaper from the app".

### Apps and screens found (all iOS)

Pickers:

- [Opera, Wallpaper](https://mobbin.com/screens/830fb689-5fc4-4257-895e-f209d38e8101?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): the first row is an add tile, the person's own uploaded photo and "Default"; a grid of built-in wallpapers follows, several of them split into a lighter and a darker half. Full flow: [Opera, Adding a wallpaper](https://mobbin.com/flows/0c065deb-a4ba-43f3-b5ad-03e6d1861162?tab=screens&utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp).
- [WhatsApp, Wallpaper](https://mobbin.com/screens/77f7c5b2-c4df-4b4d-bc1d-c6ed6355106b?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): two rows at the top, "Choose from Photos" and "Set a color", then a three-column grid with a tick on the current one.
- [Revolut, Background](https://mobbin.com/screens/d898938f-4a71-40c8-8d15-eef60b4d9e38?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): category tabs ("Uploaded", "Glow", "Lava", "Lights") over a grid, with "Upload" in the top bar.
- [Evernote, Change background](https://mobbin.com/screens/6cc20631-9446-4e14-881d-83b584104cfd?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): an "Include Background" switch, a grid of built-ins, then "Use your own image: Select a file" with the recommended size stated.
- [Apple Invites, Add Background](https://mobbin.com/screens/dd68854b-cf02-4703-8051-0ea76cea4796?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): sections by kind, "Photographic" and "Colours".
- [Headway, Choose wallpaper](https://mobbin.com/flows/ab273f46-7710-4bac-82b1-651b6c36a711?tab=screens&utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp) (flow "Setting up a wallpaper"): filter chips "All / Photos / Colors / Illustrations"; every thumbnail has sample letters "AA" over it.
- [stoic., Select theme](https://mobbin.com/screens/27d6c013-3dd4-4b3a-a42c-784f41b3f9b5?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): large photo tiles, each with the word "Hello." set in that theme's typeface and a credit name beneath.
- [Monzo, Wallpaper](https://mobbin.com/screens/c277bfef-6b7f-4cb8-bad8-4aa6b97fc1a6?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): each thumbnail is a small mock of the app's own screen over that wallpaper.
- [Linktree, Theme](https://mobbin.com/screens/bc455a06-613e-4827-8375-2aaa12f21cb6?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a bottom sheet with "Customizable / Curated" tabs; thumbnails show "Aa" and a button shape; the page being themed stays visible above the sheet.
- [Fable, customise sheet](https://mobbin.com/screens/7a477507-bd36-4cd1-bc29-90e06c5652a5?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): tabs "Text / Shelf / Wallpaper" in a sheet, with the result visible above it.
- [Telegram, Appearance](https://mobbin.com/screens/6683d9ce-cc3e-40a0-86b2-2cd55ea81e48?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a sample chat at the top, a horizontal strip of themes under it, then rows for "Chat Themes" and "Chat Wallpaper".
- [Microsoft Outlook, Appearance](https://mobbin.com/screens/ddd53880-03d7-4e20-ba00-83ea708b15a4?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp) and [Opera, Appearance](https://mobbin.com/screens/b1cc40d7-6221-4837-9295-f1931081158e?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): light, dark and system mode, accent colours and background images on one screen.

Previews before applying:

- [Me+, lock-screen preview](https://mobbin.com/screens/f6f701a3-3376-4f69-9475-3221c9c74353?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): the wallpaper fills the screen with a lock-screen clock and date drawn over it, and "Cancel / Set" at the bottom.
- [Opera, Preview](https://mobbin.com/screens/023189fd-f779-4f69-be8a-acec6d192ebf?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): the photo behind a ghosted version of the start page, a hint "Pinch to zoom and position the image", and "Set Wallpaper".
- [Headway, Set up wallpaper](https://mobbin.com/screens/fd6606bb-88e1-48bd-9791-eeceeb21c809?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a phone frame showing the wallpaper with a clock and the app's text under it; options below ("Choose wallpaper", an "Include quote" checkbox) and "Set wallpaper".
- [Snapchat, Preview Wallpaper](https://mobbin.com/screens/616a855f-4af6-4cfd-ab9c-aee6b19507d7?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): placeholder message bubbles over the image, a "Blur" chip, and "Remix / Confirm".
- [Messenger, theme preview](https://mobbin.com/screens/4fbde695-e154-458d-9931-f682b7777a89?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): the preview is made of sample messages that explain the theme, with "Cancel / Select".
- [Runbuds, share card](https://mobbin.com/screens/f00311e8-97d7-4d79-9645-768c82f0349c?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a photo with numbers laid over it, a strip of alternative text layouts and a row of colour dots.
- [Philips Hue, photo colours](https://mobbin.com/screens/9609cc27-f973-41dd-bfbd-019d19214e55?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): the chosen photo with colours taken from it shown beneath, and "Use a different photo".

### Patterns that recur

- A three-column grid of portrait thumbnails, with the person's own photo offered first (Opera, WhatsApp) or in the top bar (Revolut).
- Built-ins are grouped by kind with tabs, chips or section headers (Revolut, Headway, Apple Invites).
- Thumbnails carry sample content, so the choice is judged with text on top: "Hello." (stoic.), "AA" (Headway), "Aa" (Linktree), a mock app screen (Monzo).
- The current choice is marked with a tick or an outline.
- Choosing leads to a separate preview that shows the wallpaper in its real context and has exactly two actions, apply and cancel (Me+, Opera, Messenger, Snapchat).
- A custom photo gets a positioning step (Opera) and sometimes a legibility aid (Snapchat's "Blur").

### What suits an app whose only job is showing time remaining

The wallpaper exists to sit behind the Pinned Countdowns, so every thumbnail and the preview should show Countdown text on top. Start from Opera's layout (own photo first, then built-in themes) and take the sample-text thumbnails from stoic. and Headway, using a real time-remaining string in place of "Hello.". Then show a full-screen lock-screen preview with the clock drawn in, as Me+ and Headway do, using the person's actual Pinned Countdowns, with one "Set" button. For the person's own photo, add Opera's pinch-to-position hint. Test a dim or blur control like Snapchat's, because a personal photo is the case where the text is most likely to be hard to read. Runbuds shows a way to offer two or three text layouts over a photo if one layout does not suit every picture.

## 5. Onboarding that asks for notification permission or walks through a system setting

Searches run: "notification permission priming screen during onboarding", "step-by-step instructions to change a setting in the system Settings app", "how to add the home screen widget instructions", "notifications are turned off prompt with a button to open settings".

### Apps and screens found (all iOS)

Asking for notification permission:

- [Luma, Get Notified](https://mobbin.com/screens/f8b9c208-0980-466d-a9f3-696fb4cd6876?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a headline, one sentence, three mock notifications over a phone outline, "Turn On Notifications" and "Skip" in the top corner.
- [Slack, Notifications](https://mobbin.com/screens/10fd9845-2226-4d9c-9cb4-d1a128e33f26?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): the same structure, plus a line saying notifications can be paused at any time.
- [Fixtured, Never miss a moment](https://mobbin.com/screens/fac12af3-b7ad-4ea7-a2ef-ab09e53a3d37?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): "Enable notifications to receive:" then three example notifications, one per kind the app sends: "Starting in 15 min: Reminders before your events start", "Daily summary of your schedule", and alerts for new content.
- [Brilliant, reminders](https://mobbin.com/screens/c33921fd-b1a6-4f0e-8c59-70b4121a18c7?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): one mock notification, a benefit headline, and two equal buttons, "Allow notifications" and "No thanks".
- [Strava, Don't miss a thing](https://mobbin.com/screens/c43f3937-d7e3-4af8-9a56-1bb85e63a06d?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a mock notification and a note about the next step: "Make sure you select "Allow" on the next step".
- [Afterpay](https://mobbin.com/screens/1cc89e1c-2848-4b1d-a0c1-59d0d5462568?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Wispr Flow](https://mobbin.com/screens/098e3f93-4e51-4f85-9ce0-0e73ba4b1dc6?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Noom](https://mobbin.com/screens/525233d0-eabe-423d-94e0-ed37b4e21b53?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [The Outsiders](https://mobbin.com/screens/66485262-6b44-43b2-8f43-fdb625fdee25?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [ShopBack](https://mobbin.com/screens/83eb2b8b-2d28-496c-af88-858d98f2acb8?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): variations on the same screen. Wispr Flow lists three benefits and says "you can opt out anytime"; The Outsiders says "We won't spam you"; all except ShopBack show a skip.

Walking the person through a system setting:

- [Truecaller, Widgets](https://mobbin.com/screens/3515c637-eb2f-450a-9012-3e23b69850f2?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a "Home screen / Lock screen" switch, an illustration, then five numbered steps on one screen with the words to tap in bold.
- [Ladder, Add Widget To Your Phone](https://mobbin.com/screens/613f7bb6-5a8b-43f1-8a29-c7a3940dd5e8?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a picture of the finished result at the top, three steps each with a small picture, and "Got it".
- [Vocabulary, Add a widget](https://mobbin.com/screens/63802e05-866b-448e-a91a-7909fb958878?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): two steps and an "Install widget" button. Its [lock-screen widget flow](https://mobbin.com/flows/080d0663-2c35-49e2-b039-dc1b950892d4?tab=screens&utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp) uses one step per page with a screenshot of the system screen, page dots, and "Got it!" on the last step.
- [Google](https://mobbin.com/screens/73101647-2740-45fb-aa4d-82aebce34ebf?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Shelf](https://mobbin.com/screens/73251716-0ae6-4dfe-9040-662dffc8ca87?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Airbuds Widget](https://mobbin.com/screens/3bd83cf0-9207-46ac-b5c0-a70b9014e242?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Philips Hue](https://mobbin.com/screens/33d43984-b0a2-46cf-8790-dacb586078fe?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): one step per page, a simplified phone drawing with the place to tap highlighted, and page dots or "Next".
- [Duolingo, widget step](https://mobbin.com/screens/11243abc-d521-46f0-ba2b-871bd71551d9?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): inside onboarding with a progress bar; the instruction is a speech bubble, and the button "Go to home screen" sends the person off to do it.
- [Alma, widget steps](https://mobbin.com/screens/8feef010-1d8d-44e3-ba8c-7ef30e7b772d?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Insight Timer](https://mobbin.com/screens/e3255c92-e788-4dd5-bb81-ca664203b688?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Alta](https://mobbin.com/screens/c37fdd40-3de4-46d6-a1ea-a18e152ebf84?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Google Arts & Culture](https://mobbin.com/screens/dc6d445d-947b-45a3-ba09-abd9c9cca423?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): each step shows a mock of the system's widget picker with the app's own entry in it.
- [Cal AI, Lock Screen Widget](https://mobbin.com/screens/24f7bfa5-c0d5-4287-af72-85277ff02685?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a picture of the lock screen with the widget in place, then numbered step cards, with "Done" fixed at the bottom.
- [CapWords, Step 1 Open Settings](https://mobbin.com/screens/b73b43a9-a135-4fc5-b246-9f35bb3d5afa?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Cash App, eSIM steps](https://mobbin.com/screens/99208919-11c6-42f4-a1a6-353ba875fe6f?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Nike Run Club, Heart Rate](https://mobbin.com/screens/40ab8762-1a0d-403b-ad71-a6352f562d4b?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Bears Gratitude, Settings](https://mobbin.com/screens/2dbeca16-a762-42b5-b652-38ea3d0f8285?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): steps through the system Settings app. CapWords and Cash App show a screenshot of the Settings screen for each step; Nike Run Club lists every step as a row with the icon of the app to open.

When the permission is off later:

- [Google Drive, Notifications](https://mobbin.com/screens/6b0dbe4d-37d1-4edf-9231-cab69b351931?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a banner at the top of the app's own notification settings, "Notifications are being delivered quietly", with an "Open settings" button.
- [Spotify, notification category](https://mobbin.com/screens/9a6ecd6c-7967-45da-bda7-5999a7884ae4?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): "This device has notifications turned off. You won't be notified, even if you turn on 'Push' below." with "Go to Settings".
- [Telegram](https://mobbin.com/screens/24793c63-044a-4396-85aa-dc25d7812bea?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [AllTrails](https://mobbin.com/screens/25e56484-c32f-46d4-90d9-a42e8fc489ca?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Phantom](https://mobbin.com/screens/735da2f0-92b6-4675-8686-638663d7e3cb?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Character AI](https://mobbin.com/screens/a5b69a91-6976-4666-ba2c-dcbbdcf1fe47?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): the same message as a card, an inline line or a full empty state, each with one link to the system settings.

### Patterns that recur

- The permission gets its own screen before the system prompt: a benefit headline, a drawn example of the notification, one primary button and a quiet way to decline.
- The example notification uses the app's real content. Fixtured shows one example per kind of notification.
- Reassurance is one short line ("opt out anytime", "We won't spam you", "Pause notifications anytime").
- System-setting guides use numbered steps and a simplified drawing or screenshot of the system screen with the target highlighted. Two layouts appear: all steps on one screen (Truecaller, Ladder, Nike Run Club) or one step per page (Google, Shelf, Vocabulary).
- Several guides open with a picture of the end result (Ladder, Cal AI, Vocabulary).
- Recovery lives where the person manages notifications in the app: a banner that names the consequence and links to system settings.

### What suits an app whose only job is showing time remaining

Ask for notification permission on one screen modelled on Fixtured: two example notifications that are an Alert ("1 day before…") and a Ping (time remaining), because those are the only two kinds this app sends and seeing them is the whole explanation. Keep the skip visible, as Luma and Brilliant do, since the wallpaper and widgets work without notifications. Consider asking only when the person first adds an Alert or Ping; none of the returned screens shows that timing, so it is a prototype question, not a finding. For setting the live wallpaper and adding a widget, use the widget-guide layout: a picture of the finished lock screen first (Ladder, Cal AI), then numbered steps with the system screen drawn and the target highlighted, ending with a button that opens the system screen (Vocabulary's "Install widget", Duolingo's "Go to home screen"). Put all steps on one screen if there are three or fewer, since the person leaves the app to carry them out and cannot page forward while away. Reuse the Google Drive banner wherever Alerts and Pings are edited, for the case where permission has been turned off.

## 6. Empty states before anything has been created, and history or archive lists

Searches run: "reminders list with no reminders yet", "home screen empty state before the first item is created", "archive list of past or completed items", plus the list searches in area 1.

### Apps and screens found (all iOS)

Empty states:

- [Grok, Tasks](https://mobbin.com/screens/bc0ad1d2-47a9-4806-8d83-573f0a3ccb1f?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a small icon, "Get started by adding a task", one sentence, and a "+ Create Task" button, all centred.
- [Dropbox, Home](https://mobbin.com/screens/98bf90ad-ef5b-485f-816a-13265123781a?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): an illustration, one friendly sentence, "+ Add content".
- [GoodRx, Daily med reminders](https://mobbin.com/screens/68f913a9-51fb-4859-9d31-99ea99638afe?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): an illustration, "No reminders scheduled", a sentence on why to add one; shown just after a delete, with a confirmation toast.
- [Amazon Alexa, Reminders](https://mobbin.com/screens/cfe719ec-b313-42fa-ac7f-3fe77f0ef0d7?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a large "+" as the visual, "Add Reminder", and two example phrases.
- [Yahoo Finance, Event Reminders](https://mobbin.com/screens/1b68cd52-a9da-4f60-aa20-ea358e6b45a2?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): an illustration of a notification, "Get notified with events"; the add control is a "+" in the top bar.
- [GroupMe, Calendar](https://mobbin.com/screens/75312f21-aa27-4bd0-a178-accd7d199486?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): "There are no upcoming events." under the "Upcoming / Past" tabs, with "+" in the top bar.
- [Greenlight, Chores](https://mobbin.com/screens/db1e1eea-0f9e-4f91-8c99-7f53be7f055f?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a banner illustration, "Let's add some chores", "Add chore" fixed at the bottom, and a "History" button in the header even while the list is empty.
- [ClassPass, Reservations](https://mobbin.com/screens/43ab9ec3-6da6-42cd-9acf-b264346a8d01?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Blackbird, home](https://mobbin.com/screens/ce50f71b-f613-4ab9-95b1-7ec69aa60afd?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Otter AI, Home](https://mobbin.com/screens/9c865a72-9ca6-472b-9d78-77da748a488e?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): similar parts; Otter AI has no button. Blackbird draws a dashed outline where content will appear.
- [Beli, list](https://mobbin.com/screens/fc92d022-b3ca-4b11-abe9-343fe02cd79b?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp) and [Grab, Bill Reminders](https://mobbin.com/screens/2ab00f5e-8579-4d27-a38a-6da014a74328?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): one line of text and nothing else.
- [Meta AI, Reminders](https://mobbin.com/screens/30cf4541-187a-4638-86c0-22e435a51e4d?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): after a delete the list is blank with no message; a snackbar offers "Undo". The tabs are "All / Upcoming / Past / Unscheduled".

History and archive:

- [Canopi, Next / Past](https://mobbin.com/screens/69d3d0ae-1452-4bd6-a462-49c8f26ec0e1?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Strava](https://mobbin.com/screens/19cf74bc-5fc2-4e71-97bd-e1806025eeea?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Meetup](https://mobbin.com/screens/d424e651-5d6b-40b9-8994-d396e1464bcd?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [GroupMe](https://mobbin.com/screens/75312f21-aa27-4bd0-a178-accd7d199486?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): past items are the second half of a two-way switch on the main list.
- [Lloyds Mobile Banking, Challenges](https://mobbin.com/screens/f4df8cfc-4ab9-49fe-b909-18f581f10c36?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): "Active / Completed" switch. The Completed side has a one-line empty message and an "Archive" section with one expandable row per year.
- [Muse, Completed goals](https://mobbin.com/screens/2199d0b0-c2cb-4c3c-899e-7321aeb9f726?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a separate screen grouped under month headings, with a menu on each row.
- [Queue, Recents](https://mobbin.com/screens/cda9f3b8-bf7b-49e5-ba27-a98f040007c0?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a paragraph at the top states the rules by which items end up there. Each row has a coloured status chip ("Archived", "Finished") and a "Requeue" action.
- [BlaBlaCar, Archived rides](https://mobbin.com/screens/0509616f-28f5-4d94-ac0a-4e92953325c8?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp) and [Crypto.com, Archived Recurring Purchases](https://mobbin.com/screens/627089ea-b250-46dd-aea5-87c3c71c1bd5?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): the same card as the live list, with a status label ("Cancelled") on it.
- [Slack, Later](https://mobbin.com/screens/0c96456d-af15-4a15-92d1-e795ac050d41?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): three tabs, "In Progress / Archived / Completed", and "Clear all" in the top bar.
- [GroupMe, Archive](https://mobbin.com/screens/6e02e314-0f84-4d30-baaa-5ca1857856e2?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): each row has an "Unarchive" button.
- [Attio, My tasks](https://mobbin.com/screens/c45cd1e7-9589-42fd-8408-b8a6fe179a4b?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): completed items are a collapsible section at the bottom of the same list.
- [Fable, Finished](https://mobbin.com/screens/203b8254-2ff3-43b1-b11d-9af7a7e709e1?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): each row has a chip for when it ended, "Read: Jan. 2025".

### Patterns that recur

- The fuller empty states have the same four parts in the same order: a small visual, a short headline, one sentence, one button. The button's label names the thing to create.
- The create control is either centred in the empty state (Grok, Dropbox) or stays in its permanent place, a top-bar "+" or a bottom button, with the empty state pointing at it only in words.
- History takes one of three forms: the other half of an "Upcoming / Past" switch, a collapsed section at the bottom of the same list, or a separate screen reached from a header button.
- History rows reuse the live row and add a status label. Long histories are grouped by month or year.
- Two apps tell the person why items are there: Queue in a paragraph, Lloyds in a one-line placeholder.

### What suits an app whose only job is showing time remaining

For the first run, use the four-part empty state with a centred button, as Grok does, and make the sentence say what a Countdown is for with an example such as an exam or a bill, in the way Alexa shows example phrases. That removes a separate explanation screen. Give the Pinned section its own one-line empty state telling the person they can pick up to three for the lock screen. For history, the "Upcoming / Past" switch (Canopi, Strava, Meetup) is the lightest option and keeps closed Countdowns one tap away without a new destination. If the main screen should stay free of controls, Greenlight's "History" header button to a separate screen grouped by month (Muse) is the alternative. Either way, reuse the Countdown row and replace the time remaining with the date it closed, as Fable's "Read: Jan. 2025" chip does. Borrow Queue's one-paragraph note to state the rule that a Countdown closes at the end of the day its deadline passes, since a person will otherwise wonder why one vanished from the list.

## 7. Home-screen widget and lock-screen designs

Searches run: "home screen widget showing days left", "home screen widgets in small, medium and large sizes listing upcoming items", "lock screen widget", and the flow search "setting a lock screen wallpaper from the app".

### Apps and screens found (all iOS)

Home-screen widgets:

- [Polarsteps, countdown widgets](https://mobbin.com/screens/5b09d425-6144-4c2d-91b6-5e2ef4be1423?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): medium and small sizes. A photo fills the widget; a large "3" sits on a small tile, with "nights until" and the title "Holiday" under it.
- [one year, year widgets](https://mobbin.com/screens/9323efb6-c985-4b5e-b0ef-16ad0927d838?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): three sizes. A grid of dots with "2026" and "323 days left" in small type along the bottom edge; the small size has the dots only.
- [Speak, widgets](https://mobbin.com/screens/1e1a66f8-9aca-42a1-9a4a-b7fff36500ad?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a small widget with "4" and "days" stacked large at the top left.
- [Todoist, widgets](https://mobbin.com/screens/d830160f-31d4-4753-b2d7-37e3739ff398?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): three sizes. The medium has a header and three rows of title with the date right-aligned in red; the large has more rows and a section header; the small drops to four titles with no dates.
- [Microsoft Outlook, widgets](https://mobbin.com/screens/25ccb821-186c-4f31-bbed-f434469e987c?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp) and [Google Calendar, widgets](https://mobbin.com/screens/b40f3cc5-6b2a-4e00-b54a-15cff92545dd?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): three sizes. The date is the anchor at the top left. Outlook's medium size shows three rows, each with a time at the left, a colour bar and a title.

Lock-screen cards and small system surfaces:

- [Once, lock-screen card](https://mobbin.com/screens/92eef9f6-ebe1-4195-8ebf-c06ebfe56384?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a dark card low on the screen with the title "Alex's party" and "5d 2h left" beside a clock icon.
- [Cursor, lock-screen card](https://mobbin.com/screens/695c0c3e-7c13-467f-82b6-5490ef869027?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): a count and label at the top ("1 Active"), then two rows of a title with a right-aligned value ("Done", "4:39").
- [AllTrails, lock-screen card](https://mobbin.com/screens/f49541e9-5f2d-4612-800c-c8ddfa556036?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): three columns, each a number with a small label under it.
- [Duolingo](https://mobbin.com/screens/269fa3a3-12a4-4b07-b3d3-87cfce4b95aa?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Flo](https://mobbin.com/screens/c04adbc7-f15d-4b84-9f92-2a7b34a4b833?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [BeReal.](https://mobbin.com/screens/237d50a1-7845-4be2-a2d2-b4a7cdbe9245?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Jomo](https://mobbin.com/screens/33f005dd-806b-467c-b7e0-563e8116e26a?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): one ticking time as the largest element, with one line of text and, in Flo and BeReal., one button.
- [Klook](https://mobbin.com/screens/8d34338c-66d4-4bbf-b41b-1d8a54d11e1f?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [Swiggy](https://mobbin.com/screens/b011ed21-a57f-4823-9b13-dbdc0b582183?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [talabat](https://mobbin.com/screens/8f4452f1-aa32-4967-b445-dc39185101ef?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp), [BitePal](https://mobbin.com/screens/6367f897-015b-4f82-8ce7-0b4d21b5b4d0?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): cards for a trip, a delivery or a fast. Swiggy, talabat and BitePal add a progress bar; Swiggy colours only the time, "Arriving in 5 mins".
- [Lumy](https://mobbin.com/screens/2a354e65-8db5-46f5-b8b4-773dbd598f9b?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp) and [Brick](https://mobbin.com/screens/0b264e6e-5f6b-411f-9bc0-5177c9d08580?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp) in the Dynamic Island: an icon at the left and the time at the right, nothing else. [Once](https://mobbin.com/screens/ddf569d6-e636-4b69-9e66-1f8fce6f86fa?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp) in its expanded form adds the title and "5d 2h left".

Lock-screen wallpaper and widget set-up screens that show the lock screen:

- [Headway, Set up wallpaper](https://mobbin.com/screens/fd6606bb-88e1-48bd-9791-eeceeb21c809?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): the app's text is centred in the middle of the wallpaper, below the clock, with a small app mark under it.
- [Me+, lock-screen preview](https://mobbin.com/screens/f6f701a3-3376-4f69-9475-3221c9c74353?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): the clock and date at the top of a photo wallpaper, the rest left clear.
- [Vocabulary, Lock Screen widgets](https://mobbin.com/flows/d52c1fb5-07f9-4efe-a95e-140b9d5da6d6?tab=screens&utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp) (flow "Customizing a widget (lock screen)"): a preview with two short text blocks side by side under the clock, and configuration rows "Categories", "Font" and "Refresh".
- [Cal AI, Lock Screen Widget](https://mobbin.com/screens/24f7bfa5-c0d5-4287-af72-85277ff02685?utm_source=claude-code&utm_medium=ai-assistant&utm_source_platform=mcp): small widgets in a row directly under the clock.

### Patterns that recur

- A single-item widget is one large number, its unit, and a title. Polarsteps and Speak both do this; Polarsteps puts it over a photo.
- A list widget at medium size holds three rows, each a title with one value: right-aligned in Todoist, at the left in Outlook.
- Sizes are steps of the same design. Going smaller removes rows and secondary text; it does not shrink the type (Todoist, one year).
- On the lock screen, content sits in a card in the lower part of the screen or in a narrow band directly under the clock. The largest element is the time value.
- Lock-screen cards with several values use rows of title and value (Cursor) or columns of value and label (AllTrails).

### What suits an app whose only job is showing time remaining

The one-Countdown widget can follow Polarsteps almost directly: the number large, the unit beside or under it, the title beneath, and optionally the person's wallpaper photo behind. The three-Countdown widget maps onto the medium list layout from Todoist and Outlook: three rows, with the title at the left and the time remaining right-aligned as Todoist places its dates, using the same two-unit string as the app's list so the surfaces agree. On the lock-screen wallpaper, three Pinned Countdowns fit either Cursor's rows or AllTrails' columns. Rows suit long titles; columns give larger numbers and suit short ones. Both should be prototyped against a real photo. Keep the text clear of the clock by placing it in the lower half, as Once and the other cards do. Start with only the title and the time: the buttons these cards carry belong to iOS notification-style cards, and whether a wallpaper can respond to taps is outside what these screens show.

## Areas where Mobbin had little or nothing

- **Android, in every area.** The connector's platform filter offers iOS and web only. No Android screen was returned or could be requested, so nothing here shows Material date pickers, Android notification channels, the Android runtime notification prompt, Android widget pickers or the Android wallpaper chooser. All seven areas rest on iOS examples.
- **Android live wallpaper.** Nothing. The wallpaper results are in-app backgrounds (chat, browser start page, profile page), and two apps (Headway, Me+) that set a still image as the iOS lock-screen wallpaper. No screen shows a live wallpaper that updates text, or the system's live-wallpaper preview and "set" step.
- **Dedicated countdown apps.** The searches "countdown app list of countdowns" and "event countdown app home screen" returned session timers, live-shopping and promotion countdowns and event apps, and no app whose main screen is a list of the person's own countdowns each with time remaining. The list patterns in area 1 are assembled from event, bill and task lists.
- **Pinning with a cap, for an outside surface.** Only Digg's "Pin Communities 0/3" shows a capped, hand-picked set. No screen shows choosing which items appear on a lock screen or widget.
- **Repeating time-remaining notifications (Pings).** No direct equivalent. The nearest are app-usage reminders with a daily count and window (Vocabulary, 5 Minute Journal), an interval bell (Waking Up) and digest frequency (Realtor.com, Binance). No screen sets "tell me how long is left every N hours or days" for one dated item.
- **One Countdown shown far away and then close.** No app was seen in both states. The far, mid and close formats in area 3 come from different apps, so the switch-over rule is a recommendation, not an observed design.
- **Time's up and closed states for a dated item.** The "finished" results are session timers and games ending (Quizlet, Opal, Insight Timer). For dated items only Attio's red "6 days ago" chip turned up. Nothing shows an item that stays in a finished state for the rest of the day and then moves to history.
- **A repeating item starting again.** No screen shows what a list row or detail screen looks like at the moment a repeating item rolls over to its next date.
- **Notification lead times combined with repeat on one screen.** Fixtured's New Event has both "Repeat" and "Alert" rows, but their option lists were not in the results. The lead-time and repeat pickers above come from different apps.
- **Three-item widget and single-item widget from the same app.** Not found together. The single-item examples (Polarsteps, Speak, one year) and the list examples (Todoist, Outlook, Google Calendar) are different apps.
- **Guides for system settings other than widgets.** Most walk-throughs found are for adding an iOS widget. A few step through the iOS Settings app (CapWords, Cash App, Nike Run Club, Bears Gratitude). None covers battery or background restrictions, exact-alarm access or choosing a wallpaper in system settings.
- **Not searched:** Mobbin's web platform and website sections, which are outside the ticket's scope of mobile app screens.
