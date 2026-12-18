# Make the scratch page your own

The rubric says: “This page must be created from a blank HTML file” and allows AI to “help you clean it up or use copilot to autocomplete code.” The generated `scratch.html` is a complete reference implementation, not proof that you personally authored the required page. Small cosmetic edits alone may not satisfy your instructor's authorship expectation.

For the clearest match, create your own blank HTML file and build your submission yourself, using this version to understand the structure. Ask your instructor if you are unsure how much AI assistance is permitted. The app is explicitly an AI-collaboration assignment.

## A practical rebuild sequence

1. Start with `<!doctype html>`, `<html lang="en">`, `<head>`, and `<body>`. Add a title and viewport meta tag. Link your own stylesheet.
2. Write a heading and a paragraph explaining your actual interest in basketball. Replace the reference's generic editorial copy with your own observations.
3. Make three divs for a header, main content, and footer. Apply a different class to each and explain what its styles do.
4. Write an ordered list of three things you enjoy about basketball. Put an unordered list inside at least one list item. A nested list belongs inside the parent `<li>`.
5. Add the local court image or an image you have permission to use. Write useful `alt` text. Set its width responsively.
6. Add a section with `id="film"` and link to it with `href="#film"`. This is an on-page anchor: the fragment matches an element ID.
7. Use YouTube's Share → Embed option to obtain the player code. Give the iframe a meaningful title. The `/watch?v=` page is a fallback link; `/embed/` is the player source.
8. Add a Tableau Public visualization using its Share/Embed option. Interact with it on the deployed site. A static image or a link alone does not meet the embed requirement.
9. Add links to the professional page and the app. Use relative paths such as `index.html` and `app.html`.
10. In your CSS, define at least four selectors, including `color`, `font-family`, and a background. Change the layout, spacing, and palette intentionally. Explain why each choice improves readability.

## Understand and extend the app

The app stores points, possessions, and cumulative expected points. A shot's expected value is `point value × probability`. Each shot independently compares a random number with that probability. The possession log captures the settings when the shot is taken, even if you change the sliders afterward.

For a personal contribution, adjust the starting assumptions, add an explanation of your preferred strategy, or design a new rule such as a limited number of three-point attempts. Test the new rule at 0%, 100%, the final possession, and after restarting.

## Be ready to explain

- Why scratch does not import Bootstrap and how its independent stylesheet is applied.
- How a class selector differs from an ID and why anchor IDs must be unique.
- Why the app's actual score can differ from expected points.
- Why `clearTimeout` is used when restarting during the shot animation.
- How relative paths keep navigation working inside a GitHub Pages repository.

Before submission, review the résumé against your original PDF, document your own contributions honestly, and complete the hosted checks in the README.
