# DuE-SmarT — Never Miss a Deadline

A responsive, standalone HTML/CSS/JavaScript assignment and deadline-management **prototype**. No paid API or backend is required for its existing local features.

## What's included

- Professional local login/registration, guest mode, password change, and recovery code (a fresh code is issued after a successful recovery)
- Assignment dashboard, subject filters, date-aware reminders, calendar and 48-hour deadline clash alerts
- Paste & Parse for selected English assignment-message patterns (rule-based, not an AI service)
- **New:** assignment checklist for up to 20 steps; progress persists with the task
- **New:** onboarding for empty accounts and a quick guide in Settings
- **New:** real usability-testing log under **Settings → Usability testing**; record anonymous participant IDs, three task outcomes/times, clarity ratings and notes; export CSV or JSON
- **New:** data safety notices and testing-record preservation when restoring sample tasks
- Local JSON backup export/import, with checklists and testing logs included
- Dark/light mode; responsive layout for mobile and desktop; Presentation Mode remains removed

## Before upgrading

1. In your old DuE-SmarT/DueSmart version, choose **Settings → Export backup**.
2. Save the JSON backup someplace you control.
3. Open the new version. If your old tasks do not appear, create/use a local profile and choose **Settings → Import backup**.
4. Review the replacement confirmation carefully. Import **replaces** current task/profile data, including testing logs, so back up the new version first if it contains anything valuable.

**Important:** the browser storage for a `file://` HTML page and a published HTTPS site is separate. A GitHub Pages/Netlify deployment will not automatically show tasks from the local file. Use JSON export/import to transfer them.

## Publish on GitHub Pages (recommended)

1. Sign in at <https://github.com>.
2. Click **+ → New repository** and name the repository `DuE-SmarT`. For a free Pages project, choose **Public** and create it.
3. **Extract this ZIP** and upload the file named `index.html` to the **repository root** using **Add file → Upload files**. (You may also upload this README.) Commit directly to `main`.
4. Open **Repository → Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**; choose `main` and `/(root)`, then click **Save**.
6. After deployment completes, copy the **published site URL shown in Settings → Pages**. A project URL generally looks like `https://USERNAME.github.io/DuE-SmarT/` but copy the actual URL rather than assuming it.
7. Open that URL in Chrome on your Windows laptop and on your Android phone. Test guest access, registration, adding an assignment, and backups.

Reference: <https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site>

## Quick alternative: Netlify Drop

1. Go to <https://app.netlify.com/drop>.
2. Extract this ZIP, then drag the folder containing `index.html` into the drop area, or follow Netlify's available ZIP upload option.
3. Netlify provides a site URL. Copy it for your Excel prototype-link column.
4. Open it on phone and PC to verify the final deployed version.

Reference: <https://docs.netlify.com/start/quickstarts/netlify-drop-quickstart/>

## Security and limitations

- Login is **browser-local demonstration functionality**. There is no secure server authentication, email verification, account syncing, password-reset email, cloud database or shared profile between devices. Never use a reused important password for this prototype.
- Browser data removal may remove local profiles, assignment data and recovery verifiers. Save JSON backups frequently. Backups do **not** contain passwords or recovery codes.
- Saved recovery codes work only for the local account record on that same browser; recovering a password creates a new recovery code that replaces the old one.
- Browser notifications require the page to remain open; this version cannot guarantee background alerts when closed.
- Paste & Parse supports selected English phrasing and may need manual correction. Always verify extracted dates and times.
- Usability testing is **not automatically performed**. Only log actual, consented testing observations; no records are pre-filled.
- Hosting the static page makes its code accessible to visitors, not its browser-local data.

## Validation performed (November 28, 2026)

- JavaScript syntax checked with Node.js; standalone real WebCrypto PBKDF2 derivation checked separately.
- Isolated Chromium UI simulations passed **31 core checks**, **18 additional behavior/security checks**, **13 backup/mobile checks** and **135 layout checks** across **15 viewport widths (320–1920 px)**.
- Tested guest mode, local profiles, register/sign-in/password reset (using mocked cryptographic storage inside an isolated browser), task actions, checklists, data persistence simulation, parsing, calendar, filters, themes, notifications, feedback CSV/JSON export, backup import/export, data isolation, and basic HTML/CSV injection defenses.
- **Limitations of validation:** the browser harness blocks direct file/localhost navigation. UI/account flows were simulated with mock localStorage and mock WebCrypto in the browser, not tested through an actual HTTPS origin. No physical Android phone, iPhone, Safari or Firefox was available in this environment. These tests do not guarantee performance on every device/browser; perform a short real-device check on the published site.
