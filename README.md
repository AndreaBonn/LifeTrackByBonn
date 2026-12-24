# Life Tracker by Bonn

<div align="center">

**Your health, all in one place**

[![Open the App](https://img.shields.io/badge/OPEN_LIFE_TRACKER-4285F4?style=for-the-badge&logo=google-chrome&logoColor=white&labelColor=1a73e8)](https://personal-health-by-bonn.web.app) &nbsp; [![Try the Demo](https://img.shields.io/badge/TRY_THE_DEMO-14957F?style=for-the-badge&logo=googlechrome&logoColor=white)](https://personal-health-by-bonn.web.app) &nbsp; [![User Guide](https://img.shields.io/badge/USER_GUIDE-294870?style=for-the-badge)](./USER_GUIDE.md)

<sub>No sign-up needed for the demo: open the app and tap <b>Try the demo</b> on the sign-in screen.</sub>

Installable as app &nbsp;·&nbsp; Cloud sync &nbsp;·&nbsp; Works offline &nbsp;·&nbsp; Light and dark theme

[![Versione Italiana](https://img.shields.io/badge/🇮🇹_Versione_Italiana-009246?style=flat-square)](./README_IT.md) &nbsp; [![Security Policy](https://img.shields.io/badge/Security-green?style=flat-square)](./SECURITY.md)

</div>

---

## Table of Contents

- [What is Life Tracker](#what-is-life-tracker)
- [Screenshots](#screenshots)
- [Getting started](#getting-started)
- [Key features](#key-features)
- [Life Tracker for AI assistants (MCP)](#life-tracker-for-ai-assistants-mcp)
- [Technologies](#technologies)
- [Privacy and security](#privacy-and-security)
- [FAQ](#faq)
- [Support](#support)
- [Author and license](#author-and-license)

---

## What is Life Tracker

**Life Tracker** is a free web app for personal health monitoring. Weight, body measurements, sleep, heart rate, glucose, blood pressure, meals, water and vices, workouts, steps, calories and medicines live in one application, on any device, with nothing to install from a store.

What you enter is analysed for you: trends, plateaus, comparisons between periods and relationships between your habits (for example sleep and weight). You can print a summary for your doctor, get push reminders for your medicines and, if you want, ask an AI assistant about your own data.

This repository holds the documentation of the app: the source code is private. Every section is explained step by step in the **[user guide](./USER_GUIDE.md)**.

> Life Tracker is a personal diary, not a medical device. Its classifications are general guidance and do not replace your doctor.

<div align="center">

<img src="./docs/assets/dashboard.png" alt="Life Tracker dashboard: weight tracking with trend chart, BMI, and insights" width="820">

</div>

---

## Screenshots

<table>
  <tr>
    <td colspan="2" align="center"><img src="./docs/assets/insights.png" alt="Automatic insights: weekly analysis, monthly trend, progress speed, and plateau detection" width="560"><br><sub>Automatic insights and trends from your data</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="./docs/assets/login.png" alt="Sign in and sign up screen" width="420"><br><sub>Sign in and sign up</sub></td>
    <td align="center" width="50%"><img src="./docs/assets/heart-rate.png" alt="Daily average heart rate chart" width="420"><br><sub>Heart rate, daily average</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="./docs/assets/sleep.png" alt="Sleep hours trend chart" width="420"><br><sub>Sleep hours trend</sub></td>
    <td align="center" width="50%"><img src="./docs/assets/steps.png" alt="Daily steps chart with goal line" width="420"><br><sub>Daily steps with goal</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="./docs/assets/calories.png" alt="Calories burned trend chart" width="420"><br><sub>Calories burned</sub></td>
    <td align="center" width="50%"><img src="./docs/assets/mobile.png" alt="Mobile layout of the weight dashboard" width="240"><br><sub>Mobile layout</sub></td>
  </tr>
</table>

---

## Getting started

1. **Try it without an account.** Open **[personal-health-by-bonn.web.app](https://personal-health-by-bonn.web.app)** and tap **Try the demo** ("Prova la demo" if the app opens in Italian). You get the whole app filled with sample data: add, edit and delete whatever you like. Nothing leaves your browser tab and everything disappears when you close it. The banner at the top has **Exit demo** and **Sign up**.
2. **Sign up** with email and password, then open the link in the verification email.
3. **Install it** (optional, recommended on a phone): on Android choose **Install app** from the Chrome menu, on iPhone use Share > **Add to Home Screen** in Safari, on a computer click the install icon in the address bar. On iPhone medicine reminders work only from the installed app.
4. **Fill in your profile** from the profile menu: date of birth, gender, activity level, medical conditions. In the weight tab set height, target weight and target date. From these the app computes BMI and your daily calorie need.
5. **Start logging.** The app has six tabs: **Today**, **Body Weight**, **Vital Parameters**, **Diet**, **Workout**, **Medicines**. Weight, glucose, blood pressure and burned calories keep one record per day: a second value for the same day asks whether to replace the first.
6. **Hide what you do not use** with **Reorder and hide sections**, in every tab except Today.

Bringing data from another app? Use **Import a history** in the Vital Parameters tab (CSV, see the [guide](./USER_GUIDE.md#12-importing-and-exporting)).

---

## Key features

### Today

- What you logged today, with quick entry
- A weekly digest of your week
- A **consistency heatmap** of the last 12 months: one square per day, darker when you logged more metrics

### Body weight and measurements

- Trend chart with week, month and year filters, monthly calendar coloured by progress towards your target
- BMI with category and ideal range, target weight with target date
- Advanced analysis: weekly analysis, monthly trend, speed of progress, plateau detection
- **Body measurements**: waist, neck and hip, with waist-to-height ratio and estimated body fat
- **Cross-metric insights**: sleep and weight, steps and blood pressure, alcohol and sleep, calories and weight, steps and glucose, shown only when your data supports them

### Vital parameters

- **Sleep**: hours and minutes, or bedtime and wake-up time, with quality and insights on schedule, consistency and trends
- **Heart rate**: several readings per day, daily average and min/max charts
- **Glucose** and **blood pressure**: classification of each reading and full history
- **Alert thresholds**: your own minimum and maximum for glucose, systolic, diastolic and weight, with a warning when a value falls outside
- **Summary for your doctor**: a printable report of a period you choose, which you can also save as PDF

### Diet

- **Meal plan**: weekly plan with alternatives for each meal, ingredients and calories
- **Food diary**: what you actually ate, with weight, quantity and calories
- **Water and vices**: daily counters for water, coffee, cigarettes and alcohol, with averages and charts

### Workout

- **Exercise catalogue**: 1,324 exercises with text instructions in Italian or English, search with suggestions as you type, filters, favourites
- **Workout plans** by day of the week, with sets, repetitions and load
- **Live training session**: start from a plan, log each set, resume it later or from another device; the screen stays on while you train
- **Progression suggestions**: next load, stall detection, deload
- **Completed workouts** for any other sport, one history together with your sessions
- **Daily steps** with goal and estimated distance, **burned calories** with daily calorie need and the deficit or surplus needed to reach your target

### Medicines

- Medicines with dosage, time, notes, doctor and a schedule (every 8 hours, daily, every X days, weekly, monthly), planned for the next 3 months
- **Push reminders**, even with the app closed, with **Taken** and **Snooze 10 min** right in the notification
- **Taken** and **Undo** on every dose, and the next medicine highlighted at the top

### Your data

- **CSV export** in every section, **CSV import** of weight, glucose, blood pressure, steps and calories
- Account deletion from the profile, with all its data
- **Italian and English**, switched instantly
- **Light, dark or automatic theme**
- **Works offline**: what you enter without a connection is sent when it comes back

---

## Life Tracker for AI assistants (MCP)

An advanced, optional feature. **LifeTracker MCP** is a small program that runs on your computer and lets an MCP-compatible AI assistant (Claude Code, Claude Desktop and others) answer questions about your Life Tracker data: "how did my blood pressure go this month?", "which medicines did I take this week?".

> **Status: an example, built for personal use.** LifeTracker MCP was built to connect Life Tracker to my own assistant, and for now I am its only user. The release is public as an example of what you can do with your own health data and an AI assistant, not as a supported service: no guarantee of support, updates or continuity. If you want to use it with your account, [get in touch](https://github.com/AndreaBonn/LifeTrackByBonn/issues/new) before turning it on: database reads have a daily limit shared with the app.

- There is no Life Tracker server in between: the program signs in with your account, reads only your data and follows the same security rules as the app.
- **Read-only by default.** Writing (adding measurements and diary entries, marking doses as taken) is off until you turn it on, and even then every write needs a preview and your yes. It never deletes anything.
- Requires Node.js 20 or later, on Linux or macOS (Windows through WSL).

```bash
mkdir -p ~/.local/share/lifetracker-mcp && cd ~/.local/share/lifetracker-mcp
curl -LO https://github.com/AndreaBonn/LifeTrackByBonn/releases/latest/download/lifetracker-mcp.mjs
curl -LO https://github.com/AndreaBonn/LifeTrackByBonn/releases/latest/download/lifetracker-mcp.mjs.sha256
sha256sum -c lifetracker-mcp.mjs.sha256      # macOS: shasum -a 256 -c lifetracker-mcp.mjs.sha256
node lifetracker-mcp.mjs init                # asks for your email, password and the project values
```

The values `init` asks for, how to register it in Claude Code or Claude Desktop, the questions to try, turning writing on and the risks to know before using it with health data are in **[chapter 16 of the user guide](./USER_GUIDE.md#16-life-tracker-and-ai-assistants-mcp)**.

---

## Technologies

- **Frontend**: Vanilla JavaScript, HTML5, CSS3, no framework and no build step
- **Backend**: Firebase (Firestore, Authentication, Cloud Functions, Hosting, Cloud Messaging for push)
- **Charts**: Chart.js
- **Architecture**: installable PWA with Service Worker and offline persistence
- **Security**: Firestore security rules with per-user isolation and data validation
- **MCP server**: Node.js, a single file with no dependencies to install

---

## Privacy and security

- **User isolation** - each account can read and write only its own data, enforced by the database rules
- **Encryption** - data travels over HTTPS and is encrypted at rest by Firebase, in European data centers
- **No sharing** - your data is never sold, shared or used for advertising
- **Medicine names stay private** - push reminders carry only opaque ids; the name is shown by your device
- **Deletion** - you can delete your account and all its data from the profile

For details, see the [Security Policy](./SECURITY.md).

---

## FAQ

### Is it really free?

Yes. No subscriptions, in-app purchases or ads. Donations are welcome and entirely optional.

### Do I need to install anything?

No, it works in the browser. You can add it to your home screen to use it like an app, and on iPhone you need to for medicine reminders.

### Does it work offline?

Yes, after the first online visit. What you enter offline is kept on the device and synced when you are back online. Signing in, enabling reminders and deleting the account need a connection.

### Can I use it on multiple devices?

Yes, your data is saved in your account and appears on every device where you sign in. Turn reminders on separately on each device.

### Does it sync with Google Fit?

No longer: the Google Fit integration was removed. Data synced in the past stays in your account. To bring in data from other apps, use the CSV import.

### Can I export my data?

Yes, every section has an **Export CSV** button.

### How do I delete my account?

Profile, **Danger Zone**, **Delete Account**. You confirm twice, the second time with your password. Everything is deleted and it cannot be undone.

### Can I connect an AI assistant?

Yes, experimentally, with LifeTracker MCP: see [above](#life-tracker-for-ai-assistants-mcp).

---

## Support

- **User guide**: [USER_GUIDE.md](./USER_GUIDE.md), every section step by step
- **Bugs and ideas**: open an [issue](https://github.com/AndreaBonn/LifeTrackByBonn/issues/new); the [Feedback Guide](./FEEDBACK.md) says what to include
- **Security issues**: do not open a public issue, see the [Security Policy](./SECURITY.md)
- **Star**: leave a star if Life Tracker has been useful to you!

---

## Author and license

**Life Tracker** is created and maintained by **[Andrea Bonacci](https://github.com/AndreaBonn)**.

### License

The source code of Life Tracker is **private** and not publicly distributed. The web application is **free** for personal use, and LifeTracker MCP can be run in unmodified copies for personal use with your own account.

**What you can do:**
- Use the app for free for personal purposes
- Run LifeTracker MCP on your own computer with your own account
- Share the link with friends and family
- Suggest improvements and new features

**What you cannot do:**
- Copy, modify, or distribute the source code or LifeTracker MCP
- Create derivative versions or clones of the application
- Use the app for commercial purposes without authorization

For more details, see the [LICENSE.md](./LICENSE.md) file.

---

## Support the project

Life Tracker is free to use. If it helps you and you want to give something back, you can leave a tip via PayPal. The amount is up to you and it is entirely optional.

<div align="center">

[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?logo=paypal&logoColor=white&style=for-the-badge)](https://paypal.me/AndreaBonacci19)

</div>

---

<div align="center">

### [OPEN LIFE TRACKER](https://personal-health-by-bonn.web.app)

**No installation required · Works on all devices · Data safely stored in the cloud**

---

If Life Tracker has been useful to you, leave a star to this repository!

Check out my other projects on **[GitHub](https://github.com/AndreaBonn)** too.

---

**© 2025-2026 Andrea Bonacci - All Rights Reserved**

[![Versione Italiana](https://img.shields.io/badge/🇮🇹_Versione_Italiana-009246?style=flat-square)](./README_IT.md) &nbsp; [![Security Policy](https://img.shields.io/badge/Security-green?style=flat-square)](./SECURITY.md)

</div>
