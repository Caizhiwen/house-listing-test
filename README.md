# Private House Listing Test Site

This is a static HTML/CSS/JavaScript listing preview. It is ready for free static hosting and does not require a build step.

## What Is Included

- `index.html` - the listing page
- `styles.css` - all page styling
- `script.js` - theme toggle and photo lightbox
- `house-photos/` - public-safe photos referenced by the page
- `.nojekyll` - keeps GitHub Pages from applying Jekyll processing

## Privacy Notes

This test version removes street, city, ZIP, inferred house number, exact price, market-comparison details, and contact email from the visible page.

The original address-visible exterior photo has been moved out of the deployable photo folder into `private-source/`, which is ignored by Git. A sanitized edited copy without the visible number is included as `house-photos/pic1.jpg`.

## Cheapest Publishing Path

Use GitHub Pages for a free test URL.

1. Create a new GitHub repository.
2. Push this folder to the repository.
3. In GitHub, open `Settings` -> `Pages`.
4. Set the source to deploy from the main branch.
5. Open the GitHub Pages URL when GitHub finishes publishing.

You only need to purchase a domain if you want a custom URL later.
