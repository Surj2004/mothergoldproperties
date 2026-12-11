# Mother Gold Properties website (preview)

Premium real estate website for Mother Gold Properties, Dubai, with listings, property pages, enquiries, a tenant portal and a manager dashboard. This is a front-end preview that runs on sample data.

## Files

- `index.html` is the page frame: navigation, menu, footer and the logo sprite.
- `css/style.css` holds all styles: fonts, colours, layout, the arch hero and responsive rules.
- `js/main.js` holds the sample data, page templates, hash router (`#buy`, `#rent`, `#p-MG-1024`, `#tenant`, `#manager` …), scroll motion and forms.
- `media/` holds the photos (`l/` large, `s/` small) and the two hero videos.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
# or
python3 -m http.server 8080
```

## Publish

- **GitHub Pages:** push this folder to a repository, then go to Settings → Pages → Deploy from branch → `main` / root.
- **Vercel:** import the repository, choose the "Other" framework preset, no build command, output directory `.`.

## Notes

- Fonts are Cormorant Garamond and Urbanist, loaded from Google Fonts.
- Photos and videos come from Unsplash and Pexels contributors and are free to use under their licences.
- Listings, tenants, payments and sign-in are sample data. Forms don't send anything yet. They will be connected to the backend (database, Stripe payments, email) in the build phase.
