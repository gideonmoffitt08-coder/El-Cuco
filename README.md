# El Cuco

A static marketing site for **El Cuco**, an authentic Salvadorian restaurant in Houston, TX.

- **Address:** 8102 W Tidwell Rd, Suite H, Houston, TX 77040
- **Stack:** Plain HTML, CSS, and a tiny vanilla JS file — no build step required.

## Run locally

Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Files

- `index.html` — page structure and content
- `styles.css` — visual design
- `script.js` — sticky nav, mobile menu, scroll reveal, contact form

## Customizing

- Update phone number / social links in `index.html` (currently placeholders).
- Swap the gradient "art cards" in the About section for real photos by changing the `background` rules on `.art-card-1/2/3` in `styles.css`.
- Replace the contact form's client-side handler in `script.js` with a real endpoint (Formspree, Netlify Forms, etc.) when ready.
