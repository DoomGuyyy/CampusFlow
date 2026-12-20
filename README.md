# 🎓 CampusFlow

A dot-matrix styled student dashboard for timetable, attendance, marks, study and daily life. It is a single HTML file with no build step and no dependencies. Your data stays in your browser.

<!-- Add a screenshot: save it as screenshot.png in the repo root and uncomment the line below -->
<!-- ![CampusFlow dashboard](screenshot.png) -->

## Features

| Area | What it does |
| --- | --- |
| **Home** | Today's classes, overall attendance ring, CGPA ring and water intake at a glance |
| **Study** | Pomodoro timer (15, 25, 45, 50 min presets) with focus sounds, plus an exam planner that turns your topics into a day-by-day revision plan |
| **Health** | Water tracker and calorie log with daily totals |
| **Attendance** | Per-subject attendance with a 75% calculator that tells you how many classes to attend or how many you can skip |
| **Timetable** | Weekly class schedule, holidays and upload slots for your timetable, syllabus and calendar files |
| **Marks** | Exam marks with a 10-point grading scale, SGPA per semester and overall CGPA |
| **Money** | Simple expense tracking |
| **Points** | Goals and points with a progress target |
| **Documents** | Keep timetable, syllabus and calendar files on your device (max 1.5 MB each) |
| **Themes** | Five themes: Ember, Cyan, Lime, Violet and Paper (light) |
| **Onboarding** | First-launch profile setup that personalises the dashboard |

## Run it

No install needed.

```bash
git clone https://github.com/<your-username>/campusflow.git
cd campusflow
python3 -m http.server 8000   # or just open index.html
```

Then visit `http://localhost:8000`.

## Deploy free with GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Push to `main`. The included workflow (`.github/workflows/pages.yml`) publishes the site.

Your app will be live at `https://<your-username>.github.io/<repo-name>/`.

## Install on your phone

**Option 1: install as an app (easiest).** After deploying to GitHub Pages, open the site in Chrome on Android, tap the menu, then **Install app** (or **Add to Home Screen**). On iPhone, open it in Safari, tap Share, then **Add to Home Screen**. It runs full screen and works offline.

**Option 2: build an APK.** The repo includes a workflow that wraps the app with [Capacitor](https://capacitorjs.com/) and builds a debug APK in the cloud:

1. Push the repo to GitHub.
2. Open the **Actions** tab, choose **Build Android APK**, and click **Run workflow**.
3. When it finishes, download the `campusflow-apk` artifact, unzip it, and copy `app-debug.apk` to your phone.
4. Open it and allow **Install unknown apps** when Android asks.

This is an unsigned debug build for personal use. To publish on Google Play you would create a signed release build.

## Data and privacy

All data is stored in your browser's `localStorage`. Nothing is sent to a server, and there are no accounts or tracking. Because storage is per browser, data does not sync between devices, and clearing site data erases it. Uploaded documents are stored on the device too.

## Disclaimer

CampusFlow is a personal tracking tool. Grade, CGPA and attendance figures are calculated with a standard 10-point scale and a 75% attendance target, which may differ from your university's rules, so check your institution's official numbers. Calorie and health logs are for personal tracking only and are not medical advice.

## Roadmap

- [ ] Auto-read timetable and syllabus from PDFs
- [ ] Backup export and import (JSON)
- [ ] Backend and accounts so data syncs across devices
- [x] Installable PWA and APK build
- [ ] Class reminders and notifications
- [ ] Customisable grading scales

## Tech

Plain HTML, CSS and JavaScript. No frameworks, no build tools.

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for more information.
