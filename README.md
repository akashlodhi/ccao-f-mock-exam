# CCAO-F Mock Exam Website

A standalone, responsive, browser-based practice exam with 60 original scenario-based questions. It uses plain HTML, CSS, and JavaScript: no server, package installation, login, API key, or external runtime dependency is required.

## What is included
- `index.html` — entry page (keep this at the repository root)
- `styles.css` — responsive layout and styling
- `app.js` — 60 questions, exam logic, timer, scoring, review, and local save/resume

## Important note about the exam
This is an **independent practice resource**, not an official Anthropic certification exam and not affiliated with or endorsed by Anthropic. Questions are original study questions written to cover relevant foundational themes; they are not copied from certification PDFs. The **720/1000 benchmark is a requested practice target only**, not an official passing score. The estimated score is a simple linear conversion: correct answers ÷ 60 × 1000.

Single-select questions require the one correct option. Select-two questions are scored only when both correct options—and no incorrect options—are selected.

## Run it on your computer
1. Download and extract the ZIP.
2. Open the extracted `ccao-f-mock-exam` folder.
3. Double-click `index.html`. It should open in your browser.

No installation is needed.

## Progress and privacy
Progress is stored in your browser's local storage. It can be resumed in the same browser profile on the same device. **It does not automatically sync between devices or browsers.** Clearing browser/site data can delete saved progress. No answers are sent to a server by this website.

## Upload manually to GitHub
You do not need to connect GitHub to ChatGPT.
1. Download the ZIP and extract it on your computer.
2. Open the extracted `ccao-f-mock-exam` folder. You should see `index.html`, `styles.css`, `app.js`, and `README.md` directly inside it.
3. Sign in to GitHub and open <https://github.com/akashlodhi/ccao-f-mock-exam>.
4. On the repository page, choose **Add file → Upload files**.
5. Select the four files inside the extracted folder. Upload the files themselves—not an extra enclosing folder.
6. Enter a commit message such as `Add standalone CCAO-F mock exam`.
7. Click **Commit changes**.

If the repository already contains files with these names, review the changes before committing so you do not overwrite anything you need. Keep `index.html` at the repository root.

## Enable GitHub Pages
1. Open <https://github.com/akashlodhi/ccao-f-mock-exam>.
2. Click **Settings**.
3. In the left sidebar, select **Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Set the branch to **main** and the folder to **/(root)**.
6. Click **Save**.
7. Wait a few minutes. Refresh the Pages settings screen to see the published status or link.

Expected public URL: <https://akashlodhi.github.io/ccao-f-mock-exam/>

If the page does not appear immediately, wait a few minutes and check the **Actions** tab for the Pages deployment status. Ensure the repository is public and `index.html` is at the root.

## Scoring and exam behavior
- 60 questions, 120-minute countdown.
- Previous/next controls and a numbered question palette.
- Answered/unanswered status and mark-for-review flags.
- Submit confirmation and automatic submission at zero seconds.
- Results show raw score, percentage, estimated score out of 1000, an explicit **PASS** or **FAIL**, and an explanation for every question. The site displays **PASS — Practice benchmark reached** when the estimated score is 720/1000 or higher; otherwise it displays **FAIL — Practice benchmark not reached**. This is only the practice benchmark, not an official Anthropic passing score.
- A fresh attempt replaces the previous saved attempt.
