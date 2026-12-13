# Nelson E Kopi Cafe

Old Friend Gathering.

One-page site for a neighbourhood cafe. Plain HTML and CSS with a small script for the editable menu. There is no build step.

## Run locally

```
npm run dev
```

Or open `index.html` in a browser.

## Deploy to Vercel

1. Import this repository at vercel.com/new.
2. Leave the framework preset as **Other**. No build command or install command is needed.
3. Deploy. `vercel.json` already sets the output directory and security headers.

Every push to `main` redeploys the site.

## Notes

- The name, address, hours, menu and prices are sample details. Replace them in `index.html`.
- Menu edits made with **Edit menu** are saved in the visitor's own browser only. To change the menu for everyone, edit the `SAMPLE` list in the script at the bottom of `index.html`.
