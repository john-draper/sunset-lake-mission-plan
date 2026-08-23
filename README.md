# Sunset Lake Ward — Mission Plan 2026 Website

A simple two-page website for the Sunset Lake Ward Mission Plan.

## Pages

| File | Purpose |
|---|---|
| `index.html` | The ward mission plan — SHARE, INVITE, MINISTER, SUPPORT with descriptions and ideas |
| `my-plan.html` | Interactive personal plan — fill in the blanks, answers auto-save in the browser, then print (or save as PDF) |
| `styles.css` | Shared styling, including a clean print layout |

No build tools, no dependencies — just plain HTML, CSS, and a little JavaScript.

## Publish to GitHub Pages

1. Create a new repository on [github.com/new](https://github.com/new)
   (for example, `sunset-lake-mission-plan`). Leave it public.
2. Upload the three files (`index.html`, `my-plan.html`, `styles.css`) to the repository —
   drag-and-drop upload works fine, or use git:
   ```bash
   git init
   git add .
   git commit -m "Sunset Lake Ward mission plan website"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/sunset-lake-mission-plan.git
   git push -u origin main
   ```
3. In the repository, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to *Deploy from a branch*, **Branch** to
   `main` and folder `/ (root)`, then click **Save**.
5. Wait a minute or two, then open the URL shown at the top of the Pages settings
   (`https://YOUR-USERNAME.github.io/sunset-lake-mission-plan/`).

## Updating the plan

Edit the text directly in `index.html` and `my-plan.html` — the four sections
(SHARE, INVITE, MINISTER, SUPPORT) are clearly marked. Commit or re-upload, and
GitHub Pages updates the live site automatically.

## Notes

- This is John Mark Draper's unofficial web version of the official Sunset Lake Ward Mission Plan.
- Personal answers on *My Personal Plan* are stored only in each visitor's own browser
  (localStorage). Nothing is sent to a server.
- The print button opens the browser's print dialog; choosing **Save as PDF** there
  produces a printable copy of the filled-in plan. The *My Personal Plan* page is laid
  out to print on a single page — the four sections print in a compact two-column grid
  with the questions and your goals (descriptions and idea lists stay on the website).
