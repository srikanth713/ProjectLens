# ProjectLens - Project Evaluator – Website

A single-page website (one file, `index.html`) for the Project Evaluator API. No build step and no installs.

Students enter their project details and GitHub link, wait about a minute, then see:
score out of 100, how the score was built, feedback (good, weak, improve, README, structure,
safety, next steps, ideas), the mentor skills needed, and repository facts.
The last 5 reviews are saved in the student's own browser.

## 1. Check the API address

Open `index.html` and look at the top of the script:

```js
const API_BASE = 'https://msgi-project-evaluator-api.onrender.com/api/v1';
```

Change it only if your API address is different.

## 2. Run on your computer

Do not double-click the file. Start a small server in this folder (PowerShell):

```powershell
python -m http.server 3000
```

Open http://localhost:3000. This address is already allowed by the API (`CORS_ORIGINS` defaults to `http://localhost:3000`).

## 3. Put it online (free)

Pick one:

- **Render Static Site:** push this folder to a GitHub repository. In Render choose **New +** → **Static Site**, select the repository, leave Build Command empty, set Publish Directory to `.` and click **Create**.
- **Netlify:** go to https://app.netlify.com/drop and drag this folder in.
- **GitHub Pages:** push the folder, then in the repository open Settings → Pages and choose the `main` branch.

## 4. Allow your website in the API (important)

A browser blocks the website unless the API allows its address. On Render open the **API** service (msgi-project-evaluator-api), go to **Environment**, and set `CORS_ORIGINS` to your website address and keep localhost for testing:

```
https://YOUR-SITE.onrender.com,http://localhost:3000
```

Rules: use the address only (no path, no slash at the end), separate several with commas, and do not use `*`. Save. Render restarts the API by itself.

## Notes

- The first review after the API was idle can take up to a minute (free Render sleeps). The site wakes the API when the page opens.
- The API works with public repositories only.
- The score is an AI estimate. The site says so next to the score and at the bottom.
- All text from the API is inserted as plain text, never as HTML.
