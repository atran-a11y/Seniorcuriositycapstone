# Flint Hill Capstone Navigator

A standalone browser app for the Class of 2027. The app is entirely in `index.html`. Open that file for a local preview.

## Portfolio workflow

Each stage shows where student work belongs on the school-provided Google Site. Students can prepare text from their existing planning notes and hours-log journal entries, then copy it into the portfolio. The app links to the official forms, rubric, and portfolio resources. The portfolio map follows the linked student sample. Copy-ready sections cover Home, Organization, Journal, and Evidence of Learning. Use the Class of 2027 guidebook for official deadlines, forms, and evaluation requirements. The sample journal headings are prompts.

To update an existing deployment, replace the repository-root index.html and keep the same published URL. This version uses the existing browser data key and backup format.

## Publish on GitHub Pages

1. Create a repository such as `capstone-navigator`. Upload `index.html` to the root of its main branch.
2. Open **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, choose **main** and **/(root)**, and save.
3. When Pages finishes deploying, copy the URL from **Settings → Pages → Visit site** and open it. For a typical project it looks like `https://YOUR-USERNAME.github.io/capstone-navigator/`.

## Embed in the guidebook

1. In the Google Sites editor, use **Pages → + → Full page embed** to give the Navigator its own page. To add it to an existing page, use **Insert → Embed**.
2. Paste the published GitHub Pages URL and select **Insert**. Publish the Google Site and test the published page on a school-managed device.
3. Try saving a checkbox, reloading the page, and downloading and restoring a backup. Add an **Open Navigator in a new tab** button with the same URL so students can open it directly if their browser limits storage or downloads inside embeds.

Work stays in the current browser context. The app has no accounts, backend, or analytics. An embedded copy and a standalone tab may have separate saved state. Use the backup buttons to transfer work between contexts or devices. Keep student records and backups out of the GitHub repository. Official submissions still use the student portfolio and Flint Hill forms.

## Update for another cohort

Review the official guidelines, timeline, and forms before updating dates, hour rules, and milestone copy in `index.html`. The storage key and backup filename are cohort-specific. No rubric scores or pass/fail judgments are calculated. Spring-break eligibility depends on the student's confirmation of dates and school approval.

- [Flint Hill guidebook](https://sites.google.com/flinthill.org/seniorprojectguidebook/home)
- [GitHub Pages publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [Google Sites embed instructions](https://support.google.com/sites/answer/90569)
