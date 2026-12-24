# Life Tracker - User Guide

<div align="center">

**Everything Life Tracker does, in the order you are likely to need it**

[Back to the README](./README.md) · [Open the app](https://personal-health-by-bonn.web.app)

[![Italiano](https://img.shields.io/badge/Leggi_in_Italiano-009246?style=for-the-badge)](./USER_GUIDE_IT.md)

</div>

---

## Table of contents

1. [Before you start](#1-before-you-start)
2. [Trying the demo](#2-trying-the-demo)
3. [Your account](#3-your-account)
4. [Finding your way around](#4-finding-your-way-around)
5. [The Today tab](#5-the-today-tab)
6. [Body weight and measurements](#6-body-weight-and-measurements)
7. [Vital parameters: sleep, heart rate, glucose, blood pressure](#7-vital-parameters-sleep-heart-rate-glucose-blood-pressure)
8. [Diet: meal plan, food diary, water and vices](#8-diet-meal-plan-food-diary-water-and-vices)
9. [Workout: catalogue, sessions, plans, steps, calories](#9-workout-catalogue-sessions-plans-steps-calories)
10. [Medicines and reminders](#10-medicines-and-reminders)
11. [Insights and the summary for your doctor](#11-insights-and-the-summary-for-your-doctor)
12. [Importing and exporting](#12-importing-and-exporting)
13. [Customizing the app](#13-customizing-the-app)
14. [Working offline](#14-working-offline)
15. [Your data and deleting your account](#15-your-data-and-deleting-your-account)
16. [Life Tracker and AI assistants (MCP)](#16-life-tracker-and-ai-assistants-mcp)

---

## 1. Before you start

Life Tracker runs in the browser. There is nothing to download from a store.

**What you need**

- A recent browser: Chrome, Safari, Firefox or Edge
- An email address you can read, for the verification message
- A connection the first time you open it

**Installing it like an app (optional, recommended on a phone)**

1. Open [personal-health-by-bonn.web.app](https://personal-health-by-bonn.web.app).
2. On Android (Chrome), open the browser menu and choose **Install app** or **Add to Home screen**. On iPhone (Safari), tap the Share button and then **Add to Home Screen**. On a computer, click the install icon at the right end of the address bar.
3. Life Tracker gets its own icon and opens without the browser bars.

On iPhone, medicine reminders by push work only from the installed app, not from a Safari tab: this is a limit of iOS.

> Life Tracker is a personal diary, not a medical device. The classifications it shows (for example blood pressure or glucose ranges) are general guidance and do not replace your doctor.

---

## 2. Trying the demo

On the sign-in screen tap **Try the demo** ("Prova la demo" if the app opens in Italian). You get the whole app filled with sample data, relative to today: weight, sleep, workouts, meals, medicines and insights.

- You can add, edit and delete anything. Nothing reaches the server.
- The data lives only in that browser tab and disappears when you close it.
- A banner at the top has **Exit demo** and **Sign up**.

There is no direct link to the demo: you always enter from the button on the sign-in screen.

---

## 3. Your account

### Signing up

On the sign-in screen choose the registration form, enter email and password, and tick the box accepting the [Privacy Policy](https://personal-health-by-bonn.web.app/privacy-policy.html) and the [Terms of use](https://personal-health-by-bonn.web.app/terms.html): health data are a special category under the GDPR (art. 9) and the app needs your explicit consent to store them. Then confirm. You receive a verification email: open the link in it. Until you do, the profile menu shows a warning with **Resend verification email** and **I verified**.

### Signing in and out

Sign in with email and password. Sign out from the profile menu in the header. On a shared device, always sign out: the next person starts from a clean app.

### Forgot your password

Tap **Forgot password?** on the sign-in screen and enter your email: you receive a link to set a new one.

There is no "change password" command inside the app. To change it, sign out and use **Forgot password?**.

### Your profile

From the profile menu open your profile and fill in: city, region and country, date of birth, gender, physical activity level and any medical conditions. Height, target weight and target date are set in the weight tab (see [chapter 6](#6-body-weight-and-measurements)). Profile data feeds BMI, the daily calorie need (TDEE) and the printable summary for your doctor.

---

## 4. Finding your way around

The app has six tabs, in this order:

| Tab | What is inside |
|---|---|
| **Today** | What you logged today, quick entry, your week, the consistency heatmap |
| **Body Weight** | Weight entry, trend, calendar, analysis, history, body measurements, cross-metric insights |
| **Vital Parameters** | Sleep, heart rate, glucose, blood pressure, summary for your doctor, CSV import |
| **Diet** | Meal plan, food diary, water and vices |
| **Workout** | Exercise catalogue, live training session, workout plans, completed workouts, steps, calories burned |
| **Medicines** | Medicine management and reminders |

On a phone the tab names get shorter (Weight, Vitals, Training, Meds).

The header holds the profile menu: profile, theme, language, sign out.

Every tab except Today has a **Reorder and hide sections** button: see [chapter 13](#13-customizing-the-app).

### One record per day

Weight, glucose, blood pressure and calories keep **one record per day**. If you save a second value for a day that already has one, the app asks whether to replace it. Heart rate, sleep, steps, body measurements and the food diary accept several entries per day.

Every list has edit and delete commands next to each row.

---

## 5. The Today tab

- **Today card**: what you have already logged today, with quick entry fields. Saving from here is the same as saving from the section of that metric.
- **Your week**: a weekly digest that appears in the Today tab. You can close it; it comes back the next week.
- **Consistency, last 12 months**: a grid of the last year, one square per day. The darker the square, the more different metrics you logged that day. It shows whether you keep the habit, not how good the values are.

---

## 6. Body weight and measurements

### Recording your weight

In **Enter Your Weight** choose the date (today by default), type the weight in kg and save. One record per day (see [chapter 4](#one-record-per-day)).

### Target

Set a target weight and a target date. The app then shows how far you are and colours the calendar: green when you move towards the target, red when you move away.

### What you get

- **Weight Trend**: chart with week, month and year filters
- **Calendar**: one month at a time, tap a day to see its details
- **Advanced Analysis**: weekly analysis, monthly trend, speed of progress, plateau detection
- **Weight History**: every entry, with edit, delete and **Export CSV**
- **BMI**, computed from your height and the last weight, with its category and the ideal weight range. Tap the height next to it to set or change it.

### Body measurements

The **Measurements** section records waist, neck and hip circumferences in cm. You do not have to fill in all three. From them the app computes the waist-to-height ratio and an estimate of body fat (US Navy formula), and draws a chart.

### How your data moves together

At the top of the tab, up to three short insights on pairs of metrics: sleep and weight, steps and systolic pressure, alcohol and sleep, calories and weight, steps and glucose. A pair appears only when the relationship in your data is strong enough; with few data points the section stays empty. A correlation is not a cause.

---

## 7. Vital parameters: sleep, heart rate, glucose, blood pressure

### Sleep

Enter the hours and minutes slept, or the time you went to bed and woke up (the hours are computed for you). Optionally set the quality: excellent, good, fair or poor. You get a trend chart and insights on schedule, quality, consistency, trends and weekly comparisons.

### Heart rate

Enter date, time and beats per minute. Each reading is a separate entry, so you can log more than one per day. Two charts, daily average and min/max, over 7, 30, 90 or 365 days.

### Glucose

Enter the value in mg/dL. The section suggests measuring while fasting for comparable readings, classifies the value and keeps the history. One record per day.

**Alert thresholds**: the button of the same name in the glucose section sets a minimum and maximum for glucose, systolic, diastolic and weight. When a value falls outside, the app warns you. The warning is informational: the value is saved anyway.

### Blood pressure

Enter systolic and diastolic, ideally at rest. The app classifies the reading and keeps the history. One record per day.

### Summary for your doctor and Import a history

Both sit at the bottom of this tab: see [chapter 11](#11-insights-and-the-summary-for-your-doctor) and [chapter 12](#12-importing-and-exporting).

---

## 8. Diet: meal plan, food diary, water and vices

### Meal Plan

A weekly plan. For each meal (breakfast, morning snack, lunch, afternoon snack, dinner) and day of the week you create one or more alternatives, with name, ingredients with their amounts, and calories. Useful when you follow a diet with options to rotate. **Export CSV** exports the whole plan.

### Food Diary

What you actually ate: meal, food name, weight, quantity and calories, with the time of the entry. Several entries per day.

### Water & Vices

Daily counters for water, coffee, cigarettes and alcohol (beer, wine, cocktails, shots). Tap to add or remove. The day's counters are one record, updated every time you change them. Charts with a 7-day average and monthly statistics.

---

## 9. Workout: catalogue, sessions, plans, steps, calories

### Exercise catalogue

1,324 exercises with text instructions, in Italian or English following the app language. Search by name (as you type, a list of suggestions opens under the field), filter by body part and equipment, or show only your favourites. A star adds an exercise to your favourites (up to 50), which appear in a strip at the top.

### Workout Plan

Create a plan with a name, the day of the week and a list of exercises. For each exercise you can pick it from the catalogue (or type a name) and set sets, repetitions, load and time. Repetitions written in a way the app cannot read (for example "to failure") are kept as text and flagged while you type: the session then cannot suggest a progression for that exercise.

### Training session

Start a session from a plan card (or from the "what now" card at the top of the Workout tab). During the session you log each set: repetitions and load. The screen stays on while the session is open.

- Every set is saved on the device immediately, and to your account about once a minute and when you leave the page.
- Closing the session window does not end the session: it stays open and the section shows a row to resume it, even from another device.
- **Finish workout** closes it and adds it to your history. A finished session can no longer be edited.
- **Abandon without saving** throws the session away, after a confirmation.

From the history of your sessions the app suggests the next load (double progression), notices when you are stuck and proposes a deload.

### Completed Workouts

Any other activity: date, sport, start and end time (or duration) and notes. Counters for today, this week, this month and total. The list also includes finished training sessions; those rows have no edit or delete button, because a finished session cannot be changed.

### Daily Steps

Enter date and number of steps. You get statistics against your goal, the 7-day average and a chart. The section also estimates the distance in km, today and as weekly and monthly averages.

### Burned Calories

Choose between the total for the day or rest plus activity, and save. One record per day. You get a chart against your goal, a weekly forecast, your record and the **Caloric Needs** box: maintenance calories (TDEE, from your profile) and the daily deficit or surplus needed to reach your target weight by the target date.

---

## 10. Medicines and reminders

### Adding a medicine

In the Medicines tab tap **Add Medicine** and fill in name, time, dosage, notes and doctor. Then choose the schedule: none (a single dose), every 8 hours, every day, every X days, every week or every month.

The app creates the doses for the next **3 months**. The schedule cannot be edited afterwards: to change it, delete the medicine and create it again. Do the same when the three months are over, if you keep taking it.

The medicine coming next is shown in a strip at the top of the tab.

### Taken, Undo

Next to each dose, **Taken** records that you took it, with the time. **Undo** removes the mark. A taken dose leaves the "next medicine" strip.

### Push reminders

1. In the Medicines tab tap **Turn reminders on**.
2. Accept the browser's request to show notifications.
3. When you create or edit a medicine, tick **Enable notifications for this medicine**.

Reminders arrive even when the app is closed, because they are sent by the server. The notification has three actions:

- **Taken**: records the dose (with the app closed it opens it on that dose)
- **Snooze 10 min**: you get the reminder again in ten minutes, up to three times
- tapping the notification opens the app

Repeat step 1 on every device where you want reminders. The notification contains no medicine name in transit: the name is shown by the device, from its local copy.

If notifications do not arrive, check that the browser and the operating system allow notifications for the site (on iPhone, that you installed the app, see [chapter 1](#1-before-you-start)).

---

## 11. Insights and the summary for your doctor

- **Automatic insights**: weekly analysis, monthly trend, progress speed and plateau detection in the weight tab; sleep insights in the sleep section; cross-metric insights at the top of the weight tab ([chapter 6](#how-your-data-moves-together)).
- **Summary for your doctor**: in the Vital Parameters tab. Choose the period (the last 3 months by default), tap generate and then print. Printing goes through the browser dialog, where you can also save the page as PDF to send it.

---

## 12. Importing and exporting

### Exporting

Every section has an **Export CSV** button that downloads that section's data. There is no single button that exports everything at once: export each section you need.

### Importing a history

To bring in data from another app or a spreadsheet: Vital Parameters tab, **Import a history**.

1. Choose the data to import: weight, glucose, blood pressure, steps or calories.
2. Choose the `.csv` file and tap **Import**.

The file must have a header row with:

- a date column, named `date`, `data`, `day` or `giorno`, in the format `YYYY-MM-DD` (for example `2026-03-15`);
- the value column, named as in this table (upper or lower case does not matter). The headers of the app's own CSV export are accepted as they are.

| Data | Value column |
|---|---|
| Weight | `weight` or `peso`, in kg (30-300) |
| Glucose | `glucose`, `glicemia` or `mg/dl` (50-500) |
| Blood pressure | `systolic` or `sistolica`, and `diastolic` or `diastolica` (both required) |
| Steps | `steps` or `passi` (0-100,000) |
| Calories | `calories`, `calorie` or `kcal` (0-10,000), the total of the day |

Values outside the range in brackets are reported as wrong rows.

Example for weight:

```csv
date,weight
2026-03-14,81.2
2026-03-15,80.9
```

Rules:

- comma as separator; a decimal comma inside a value is read as a decimal point
- at most 2,000 rows and 1 MB per file
- dates in the future are rejected
- days that already have a record are skipped, never overwritten, and the app tells you how many
- wrong rows are reported with their row number and do not stop the rest of the import

---

## 13. Customizing the app

- **Sections**: every tab except Today has **Reorder and hide sections**. Drag the sections into the order you prefer and hide the ones you do not use. Hidden sections keep their data.
- **Theme**: profile menu, **Theme**: automatic (follows the system), light or dark. The choice belongs to the device.
- **Language**: Italian or English, from the profile menu or from the sign-in screen. The switch is instant.
- **Alert thresholds**: see [chapter 7](#glucose).

---

## 14. Working offline

After the first online visit the app opens even without a connection. What you enter offline is kept on the device and sent to your account when the connection comes back. Commands that need the server do not work offline: signing up and in, deleting the account, enabling reminders. Charts and lists show the data already on the device.

---

## 15. Your data and deleting your account

- Your data is stored in Firebase (Google Cloud), in Europe. Each account can read only its own data: the database rules enforce it.
- Your data is not sold, shared or used for advertising.
- The theme choice and the open training session also live in the browser of the device.

### Deleting your account

Profile, **Danger Zone**, **Delete Account**. The app lists what will be deleted and asks you to confirm with **Yes, delete everything**, then asks for your password. The account and all its data (every metric, workouts, sessions, medicines, diary, profile and settings) are deleted. It cannot be undone: export what you want to keep first.

Who processes your data, on which legal basis and for how long is written in the [Privacy Policy](https://personal-health-by-bonn.web.app/privacy-policy.html). Technical details in the [Security Policy](./SECURITY.md).

---

## 16. Life Tracker and AI assistants (MCP)

> **Status: an example, built for personal use.** LifeTracker MCP was built to connect Life Tracker to my own assistant, and for now I am its only user. The release is public as an example of what you can do with your own health data and an AI assistant, not as a supported service: no guarantee of support, updates or continuity. If you want to use it with your account, [get in touch](https://github.com/AndreaBonn/LifeTrackByBonn/issues/new) before turning it on: database reads have a daily limit shared with the app.

### What it is

LifeTracker MCP is a small program that runs on your computer and lets an MCP-compatible AI assistant (Claude Code, Claude Desktop and others) answer questions about your Life Tracker data. MCP is the protocol an assistant uses to call external tools.

There is no Life Tracker server in between. The program signs in to Firebase with your account, reads only that account's data and goes through the same security rules as the app. You download it, configure it once and register it in your assistant.

It is an option for people who want to ask an AI assistant about their own health data. If you do not use it, you lose nothing of the app.

### What it reads and what it can write

By default it **only reads**. Four tools, which the assistant picks by itself according to the question:

| Tool | What it returns |
|---|---|
| `health_overview` | The last 30 days of every metric and your weight target |
| `metric_stats` | Statistics of one metric over a period, up to 366 days |
| `list_records` | The single entries of one metric over a period, up to 92 days |
| `list_medicine_doses` | The scheduled medicine doses of a period, up to 31 days |

Metrics it reads: weight, glucose, blood pressure, heart rate, steps, calories, sleep, body measurements, food diary, medicine doses. It does not read workouts, training sessions, the meal plan or water and vices.

Text you wrote yourself (sleep notes, food names) is left out of `list_records` unless the assistant explicitly asks for it.

**Writing is off unless you turn it on** (see [Turning writing on](#turning-writing-on)). Even then it can only add measurements, add food diary entries and mark a dose as taken or not taken. It never deletes anything and never touches profile, settings, workout plans or the medicines themselves.

### Requirements

- **Node.js 20 or later**, from [nodejs.org](https://nodejs.org). `node --version` tells you which version is installed.
- **Linux or macOS.** On Windows the program refuses to start: use it inside WSL.
- A Life Tracker account (see [chapter 3](#3-your-account)).
- An MCP-compatible assistant, for example Claude Code or Claude Desktop.

### Install and verify

The commands go in the Terminal (on macOS: Applications > Utilities > Terminal). Download the file from the latest release and check that it is the published one:

```bash
mkdir -p ~/.local/share/lifetracker-mcp && cd ~/.local/share/lifetracker-mcp
curl -LO https://github.com/AndreaBonn/LifeTrackByBonn/releases/latest/download/lifetracker-mcp.mjs
curl -LO https://github.com/AndreaBonn/LifeTrackByBonn/releases/latest/download/lifetracker-mcp.mjs.sha256
# Linux
sha256sum -c lifetracker-mcp.mjs.sha256
# macOS (instead of the Linux line)
shasum -a 256 -c lifetracker-mcp.mjs.sha256
```

The check must answer `OK`. If it does not, delete the file and download it again: do not use it. If `curl` fails, open the [Releases](https://github.com/AndreaBonn/LifeTrackByBonn/releases) page: the LifeTracker MCP releases are the ones named `LifeTracker MCP <version>` (the first is 0.1.0), and both files are attached there. `node lifetracker-mcp.mjs --version` prints the version, `--help` the commands.

### Set up the credentials with `init`

```bash
node lifetracker-mcp.mjs init
```

The program's messages are in Italian. It asks, in this order:

| Question | What to type |
|---|---|
| `Email di LifeTracker` | your Life Tracker email |
| `Password` | your password (it is not shown as you type) |
| `Firebase apiKey` | the `apiKey` value in `https://personal-health-by-bonn.web.app/config/firebase-config.js` |
| `Firebase authDomain` | `personal-health-by-bonn.firebaseapp.com` |
| `Firebase projectId` | `personal-health-by-bonn` |

The last three are the public address of the Life Tracker project, the same for everyone; they are not secrets. Then:

1. It tries the sign-in. If email or password is wrong it writes nothing.
2. It writes the credentials file to `~/.config/claude-assistant/lifetracker/credentials.json`, readable only by you, and prints its path.
3. If the file already exists it stops. To replace it (for example after changing your password) run `node lifetracker-mcp.mjs init --force`.

Ctrl-C cancels.

### Connect it to Claude Code

Find the full path of `node` with `command -v node`, then:

```bash
claude mcp add lifetracker -- /full/path/of/node ~/.local/share/lifetracker-mcp/lifetracker-mcp.mjs
```

The program must be registered with no other arguments: an unknown argument makes it exit with an error. With the credentials file in the default place no variable is needed. If you keep it elsewhere, add `--env LIFETRACKER_CREDENTIALS_PATH=/full/path/credentials.json` before the `--`.

### Connect it to Claude Desktop

Claude Desktop reads MCP servers from `claude_desktop_config.json`, which you open from **Settings > Developer > Edit Config**. On disk it lives at:

- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`

On Windows the program does not start natively: there use Claude Code inside WSL, as described above.

Add a `lifetracker` entry. If the file already has an `"mcpServers"` block, the entry goes inside that one, separated from the others by a comma. Paths must be written in full: inside the JSON the tilde `~` is not expanded (`echo $HOME` prints the first part for you). Example on macOS:

```json
{
  "mcpServers": {
    "lifetracker": {
      "command": "/usr/local/bin/node",
      "args": ["/Users/<your-name>/.local/share/lifetracker-mcp/lifetracker-mcp.mjs"]
    }
  }
}
```

Use the path printed by `command -v node` as `command`. Save, then quit Claude Desktop completely (Cmd+Q on macOS) and reopen it.

### Check that it works

- In Claude Code, `claude mcp list` must show `lifetracker` as connected.
- Ask one of the questions below. If it answers with your own numbers, it works.

### Questions to try

- "How did my weight, sleep and blood pressure go in the last 30 days?" (`health_overview`)
- "What was my average glucose this year, and the highest value?" (`metric_stats`)
- "Show me my blood pressure readings of the last two weeks." (`list_records`)
- "Which medicine doses are scheduled this week, and which did I take?" (`list_medicine_doses`)

### Turning writing on

Only if you want the assistant to log data for you. Register it with the variable `LIFETRACKER_MCP_ENABLE_WRITES=1` (exactly `1`):

```bash
claude mcp add lifetracker --env LIFETRACKER_MCP_ENABLE_WRITES=1 -- /full/path/of/node ~/.local/share/lifetracker-mcp/lifetracker-mcp.mjs
```

In Claude Desktop the entry becomes:

```json
"lifetracker": {
  "command": "/usr/local/bin/node",
  "args": ["/Users/<your-name>/.local/share/lifetracker-mcp/lifetracker-mcp.mjs"],
  "env": { "LIFETRACKER_MCP_ENABLE_WRITES": "1" }
}
```

Restart the assistant after the change. To turn writing off again, register it without the variable (in Claude Code: `claude mcp remove lifetracker`, then the `claude mcp add` of the previous section).

Nothing is written in one step:

1. The assistant prepares a **preview** (`preview_measurement`, `preview_food_entry`, `preview_medicine_taken`). Nothing is written yet. The preview returns a `summary` built by the program: metric, date, old and new value.
2. Only after your yes, the assistant calls `apply_preview`, which writes exactly what the preview showed.

Before approving, read the `summary` in the result of the preview tool (in Claude Code and Claude Desktop the tool result can be expanded under the call). The approval prompt of `apply_preview` shows only the preview id, and the assistant's own description of the change is not a guarantee: if you cannot see the summary, ask the assistant to quote it word for word, and say no if it does not match what you asked. A preview is valid for 15 minutes.

- Weight, glucose, blood pressure and calories keep one record per day as in the app: if the day already has one, the preview says `replace` and shows both values.
- Values outside the app's allowed ranges are refused.
- There is no "undo" from the assistant: a dose is unmarked with a new preview, a replaced value is restored with a new preview carrying the old value, and new entries are deleted from the app.

### Limits

5,000 documents read per hour and 10,000 per day; with writing on, 30 writes per hour and 300 per day. Beyond them the tools answer `RATE_LIMITED` with the wait time. They exist so that a wrong question or an assistant stuck in a loop cannot read without end.

### Updating it

Download the new release over the old file with the same `curl` commands and repeat the check. The credentials file and the registration stay as they are; restart the assistant. To know when a new version is out, watch the [Releases](https://github.com/AndreaBonn/LifeTrackByBonn/releases) page (**Watch > Custom > Releases** on GitHub).

### Removing it

```bash
claude mcp remove lifetracker                       # Claude Code; in Claude Desktop delete the entry from the config file
rm -r ~/.local/share/lifetracker-mcp                 # the program
rm -r ~/.config/claude-assistant/lifetracker         # credentials file and read counter
```

Remove the credentials folder only if no other program uses it. Your data in the app is untouched.

### When something does not work

| Code | What it means | What to do |
|---|---|---|
| `AUTH_FAILED` | Email and password do not match | Run `init --force` with the right details, then restart the assistant (the running program waits 5 minutes before trying again) |
| `CREDENTIALS_NOT_FOUND` | The credentials file does not exist | Run `init` |
| `CREDENTIALS_INSECURE` | File or folder permissions too open, another owner, or a symbolic link | Usually `chmod 600` on the file and `chmod 700` on its folder |
| `CREDENTIALS_INVALID` | The file is not valid JSON or a field is missing | Run `init --force` |
| `CREDENTIALS_MISSING` | No usable path for the credentials file | Register it again, with `LIFETRACKER_CREDENTIALS_PATH` if the file is not in the default place |
| `UNAVAILABLE` | Network or Firebase not reachable | Check the connection and try again |
| `PERMISSION_DENIED` | The security rules deny the operation | Try `init --force`; if it persists, report it ([feedback guide](./FEEDBACK.md)) |
| `VALIDATION_ERROR` | A value is not valid: a date not written as year-month-day, a period too long, a value out of range | Rephrase with dates as `2026-03-15` and a shorter period |
| `RATE_LIMITED` | Hourly or daily limit reached | Wait the time indicated |
| `PREVIEW_EXPIRED`, `PREVIEW_NOT_FOUND`, `PREVIEW_STALE` | The preview is older than 15 minutes, already used, or the day changed in the meantime | Ask for a new preview |
| `INTERNAL` | Unexpected error | Try again; if it persists, report it |

A tool error does not close the program. The `CREDENTIALS_*` errors are different: the file is read at startup, so the program writes the message and stops. For every call the program writes one line to stderr with no values, texts or email, for example `tool=health_overview outcome=ok docs_read=312`.

### What to know before using it

- **The password is on disk, in plain text.** The credentials file holds your Life Tracker password. The only protection is that it is readable only by you.
- **The read-only limit is in the program, not in the database.** Your account could also write; that the program does not, unless you turn writing on, is guaranteed by its code and by the tests that check it.
- **An assistant that reads your health data can leak it.** If the same assistant can send email or browse the web, a malicious page or message could ask it to send out what it read. Use it in conversations you trust and keep confirmation on for the tools that send something outside.
- **The data goes to the assistant.** What the program reads is shown to the model of the assistant you use, under its provider's terms. These are health data: decide consciously.

### License

LifeTracker MCP can be used for personal, non-commercial purposes, in unmodified copies, with your own account: see the [LICENSE](./LICENSE.md).

---

## Still stuck?

Read the [feedback guide](./FEEDBACK.md) for how to report a problem, or open an [issue](https://github.com/AndreaBonn/LifeTrackByBonn/issues/new).

<div align="center">

[Back to the README](./README.md) · [Read in Italian](./USER_GUIDE_IT.md)

**© 2025-2026 Andrea Bonacci**

</div>
