# sardinia-2027

A trip planning page: https://dejagereric.github.io/sardinia-2027/

- `index.html` is the whole page. `img/` holds the photos, credited on the page (Unsplash License).
- GitHub Pages serves the `main` branch, so a push to `main` updates the live page.
- Notes, ratings, favorites and sliders are saved in Supabase, in a separate `sardinia` schema. The key in `index.html` is a publishable key, meant to be public.
- There is no sign-in. Anyone with the address can read the page and add notes.
