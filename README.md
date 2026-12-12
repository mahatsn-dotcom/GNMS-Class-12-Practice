# GNMS Plus Two Exam Preparation – app and teacher dashboard

Guru Nanak Matriculation Hr. Sec. School, Velachery, Chennai

| Part | What it is |
|---|---|
| Top-level files (`index.html`, `config.js`, `papers.json`, `bank.json`, `pp/` …) | The student app. Upload these to GitHub. |
| `teacher-dashboard/` | `Code.gs` and `Dashboard.html`. These turn a Google Sheet into the results store and the teacher dashboard. Do **not** upload this folder to GitHub. |

**How it works:** students open the app link and enrol once with their name, roll number, section and group (the form is on the app's Dashboard). Each enrolment is added to the **Students** tab of the Google Sheet, so the dashboard's *students enrolled* count goes up as students join. Each finished practice or test is saved on the phone and sent to the school's Google Sheet when the phone is online. Teachers open the dashboard link and enter a PIN.

## Part A – results sheet and teacher dashboard (10 minutes)
1. Sign in to the **school's Google account** and create a new Google Sheet named *GNMS Plus Two Results*.
2. Click **Extensions → Apps Script**. Delete the sample code in `Code.gs` and paste in everything from `teacher-dashboard/Code.gs`.
3. Change `TEACHER_PIN = '2026'` to the PIN you want teachers to use.
4. Click **+ → HTML**, name the file exactly `Dashboard`, and paste in everything from `teacher-dashboard/Dashboard.html`. Click **Save**.
5. Choose **setup** in the function list at the top and click **Run** once. This creates the **Results** and **Students** tabs. Allow the permissions. (If you see "Google hasn't verified this app", choose Advanced → Go to project.)
6. Click **Deploy → New deployment → gear icon → Web app**. Execute as: **Me**. Who has access: **Anyone**. Click **Deploy**.
7. Copy the **Web app URL** (it ends in `/exec`). This one link receives results from the app **and** is the teacher dashboard link.

> If you change `Code.gs` later, use Deploy → Manage deployments → Edit → New version. The URL stays the same.

## Part B – publish the app on GitHub
1. Open `config.js` and paste the Web app URL between the quotes:
   `var RESULTS_URL = "https://script.google.com/macros/s/AKfy.../exec";`
2. Upload all top-level files and the `pp` folder to a **public** repository (GitHub Desktop is easiest; the website allows 100 files per upload).
3. Settings → Pages → Branch `main`, folder `/ (root)` → Save.
4. After 1–2 minutes the app is at `https://<username>.github.io/<repository>/`.

## Part C – students
Share the link on WhatsApp or as a QR code. Students open it in Chrome → ⋮ → **Add to Home screen**. It works offline after the first opening. They fill in **Your details** on the Progress page (or after their first test).

## Teacher dashboard
Open the Web app URL in any browser and enter the PIN. It has a dark theme and shows students enrolled, students active, sessions, questions answered, overall accuracy and average test score; the student list (every enrolled student; those not started and lowest accuracy first, tap for one student's work); accuracy by subject and chapter; most-missed questions; recent attempts. **Open Google Sheet** shows every result row.

## Updating
Replace the changed file on GitHub, then in `sw.js` change `gnms-v3` to `gnms-v4` (and so on) so every phone gets the new version.
