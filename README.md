# Xiaolin Wang — GitHub Academic Homepage

This is a small static academic website designed for GitHub Pages. It is intentionally simple: no Jekyll theme, no build step, and no external JavaScript dependencies.

## Files

- `index.html` — all page content
- `style.css` — visual style, inspired by the blue/classic ModernCV look
- `assets/` — place your CV, photo, or other files here if needed

## Publish as `username.github.io`

1. Create a GitHub repository named exactly `YOUR-GITHUB-USERNAME.github.io`.
2. Upload `index.html`, `style.css`, and the `assets` folder to the repository root.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and the root `/` folder, then save.
6. Your site will use the address `https://YOUR-GITHUB-USERNAME.github.io/`.

## Add your CV

Put your current PDF at:

`assets/Xiaolin_Wang_CV.pdf`

Then open `index.html` and uncomment this line near the top:

```html
<a href="assets/Xiaolin_Wang_CV.pdf">CV</a>
```

## Add Google Scholar / ORCID / GitHub links

In `index.html`, find the commented lines inside `contact-links` and replace the placeholder URLs.

## Add an invited talk

Replace the placeholder text in the `Invited Talks` section using the existing commented example. A typical entry is:

```html
<article class="timeline-item">
  <div class="timeline-date">2026</div>
  <div>
    <h3>Title of the talk</h3>
    <p>Conference / Seminar, University or Institute, City, Country.</p>
  </div>
</article>
```

For an academic homepage, list invited talks in reverse chronological order. I recommend recording the talk title, event or seminar name, host institution, place, and month/year.

## Privacy note

The public homepage intentionally does not display a mobile phone number. If you want it online, add it to the Contact section; otherwise it is better kept in the downloadable CV.
