# Verification report

Checked December 11, 2026 (America/Denver).

## Site and navigation

- All 42 local file references and anchors resolve. All four HTML pages have unique IDs.
- The four pages were opened in Chrome and visually reviewed at desktop width and a 400-pixel responsive viewport.
- The scratch page's Data lab anchor was activated and reached the embedded dashboard.
- Professional styling uses local Bootstrap plus custom CSS. Scratch does not import Bootstrap. The app contains all of its own styles and scripts, with an inline favicon.
- Local HTTP preview returned 200 after restarting the server with browser-accessible permissions. Initial connection timeouts were an execution-environment issue, not missing site files.
- No remote image dependency or placeholder social/contact link is included. The Tableau dashboard may itself show third-party imagery.

## App behavior

In Chrome, taking a shot updated points, possession count, expected points, feedback, and the history table.

The shipped JavaScript was also executed in a Node test harness with lightweight DOM objects and controlled timers. Passing cases:

- Initial values and expected-value calculation.
- 100% shots always make; 0% shots always miss.
- Three-pointers score three points.
- Ten possessions end the game and prevent an eleventh shot.
- Rapid repeated clicks do not add duplicate possessions.
- The log preserves accuracy at shot time when settings change during animation.
- New game clears scores and history and preserves the selected assumptions.
- Restarting during a shot cancels the pending result.
- Equal expected values display all tied shot choices.

These behavioral checks complement browser inspection; they are not an exhaustive browser compatibility or accessibility certification.

## External embeds

- YouTube: the actual MasterClass player loaded on the HTTP preview. Playback was started and advancing video/captions were observed inside the page.
- Tableau: the NBA salary/performance dashboard rendered inside the scratch page. Changing the “Select Lower-Left Chart” radio option from Points to WinShare visibly changed the selection.
- Both embeds include direct fallback links and attribution. Fallback links do not replace the rubric's live-embed requirement.
- The source video and dashboard project were located through public web search. External availability may change after this check.

## Remaining submission steps

1. Review the limited résumé against your actual PDF; detailed dates, titles, and duties were not verified or fabricated.
2. Complete your personal scratch-page authorship contribution using the learning guide and your instructor's AI policy.
3. Deploy the site to GitHub Pages using README.md. Hosting has not been performed.
4. On the final HTTPS URL, confirm navigation, video playback, Tableau interaction, and a full app round again. Local verification cannot guarantee the deployed account's configuration.

The requirements and diagram were reviewed, but the work is not represented as satisfying the online-hosting or student-authorship requirements until those steps are completed.
