# Owen Gurney — Final Web Development Project

A buildless static site for GitHub Pages. Open `index.html` for the portfolio; internet access is required for the YouTube and Tableau embeds. For reliable embed testing, serve the folder over HTTP or deploy it over HTTPS rather than using a file URL.

## Files and rubric map

| Requirement | Implementation |
| --- | --- |
| Professional design and Bootstrap | `index.html`, `resume.html`; local Bootstrap 5.3.3 plus `assets/portfolio.css` |
| HTML résumé | `resume.html` |
| Separate scratch page, no Bootstrap | `scratch.html` uses only `assets/scratch.css` |
| Nested ordered/unordered lists | Three notebook topics with nested bullet lists |
| Non-theme image | Original local `assets/court.svg`, with alternative text |
| Embedded YouTube video | Film room on scratch page |
| On-page anchor | Film room, Data lab, and Back to top links |
| Custom background, fonts, and colors | Independent scratch stylesheet; more than four style definitions |
| Three or more divs for layout | Hero, hero-copy, hero-image, notebook, video-wrap, tableau-wrap |
| Live interactive Tableau embed | NBA salary/performance dashboard on scratch page; not a screenshot |
| Return to professional pages | Scratch navigation and footer |
| Creative single-file AI-assisted app | `app.html`, with all CSS and JavaScript inline |
| Scratch-to-app navigation | Shot Lab links and buttons |
| Online hosting | Pending deployment; instructions below |
| Student scratch-page authorship | Pending your contribution; see `LEARNING-GUIDE.md` |
| Graduate extension | Not applicable: undergraduate |

The supplied diagram was reviewed. Professional pages use Custom CSS 1; scratch uses Custom CSS 2; scratch and app link both ways. Résumé is on the professional side and both external embeds are on scratch.

## Résumé accuracy

Content uses only the supplied facts: BYU undergraduate, cybersecurity major, Information Systems minor, Security+ certification, and IT experience at BYU and Canyons School District. The referenced `Resume (Updated 11_10_2026).pdf` was not available through the accessible Pages search or local Documents filename search. This was not an exhaustive personal Library search. Dates, official job titles, achievements, specific duties, graduation date, GPA, and certification dates were deliberately omitted. Verify these against your résumé before adding them. The selected web project is labeled as AI-assisted.

## Deploy on GitHub Pages

1. Sign in to your GitHub account and create a public repository, for example `final-web-project`.
2. Extract the ZIP. Upload the **contents** of the site folder into the repository root. `index.html` must be at the root, next to `resume.html`, `scratch.html`, `app.html`, and `assets/`. Include `.nojekyll` if your upload method supports hidden files; the site also works with the default static processing.
3. Commit to `main`. Open repository **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/(root)`, and save.
4. Wait for GitHub's Pages deployment to finish. Open the published URL shown in Settings → Pages. For a project repository it normally has the form `https://YOUR-USERNAME.github.io/final-web-project/`.
5. Submit both the professional URL and `https://YOUR-USERNAME.github.io/final-web-project/scratch.html` if requested. The app is at `app.html` in the same directory.
6. Test all links on the deployed site, play ten possessions, play the YouTube video, and interact with Tableau. A source URL returning HTTP 200 does not prove video playback or dashboard interaction works. External providers can impose browser, region, cookie, or embedding restrictions.

Official publishing instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

No deployment has been performed by this package. Relative links support both a root domain and GitHub Pages repository subpaths. There are no API keys, server dependencies, contact forms, or placeholder social links.

## Sources and assets

- Bootstrap 5.3.3 CSS is vendored from https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css. Its license header is preserved; see `assets/BOOTSTRAP-LICENSE.txt`.
- `assets/court.svg`, `assets/mark.svg`, and the portfolio shield illustration were created for this project. No remote image dependencies or official team logos are used.
- MasterClass, *Stephen Curry: Where Steph Aims*: https://www.youtube.com/watch?v=nievJITvq_o
- Tableau dashboard: https://public.tableau.com/views/502465_IndividualDashboard/Dashboard1
- Dashboard provenance: https://github.com/h-kuo/Tableau_Dashboard_NBA_Salary . The author's description identifies historical salary and player-performance data, with salary data covering 1985–2018. The page does not present this as current-season data.

See `QA-REPORT.md` for actual checks and remaining verification limits.
