# CIIINDION website (static, GitHub Pages)

The whole site is one self-contained file: `index.html`. Fonts, logos, photos and all scripts are embedded in it, so it needs no other files to run.

## What changed in this update
- `index.html` is the redesigned site (dark theme, dot-field hero, all sections).
- `css/` and `js/` from the previous site are removed; the new `index.html` does not use them.
- `CNAME`, `.github/workflows/static.yml`, `google-apps-script/` and `assets/` are unchanged.

## Contact form (Google Apps Script)
- The form posts to the Apps Script web app set in `index.html`. Search for `const SCRIPT_URL` near the bottom of the file to change it.
- It sends the same JSON as the previous site: `name`, `email`, `phone`, `message`, `website` (honeypot) and `elapsed`, as `text/plain` so there is no CORS preflight. Organisation, if filled in, is added to the top of `message`.
- The web app must be deployed with access set to "Anyone". Run `authorizeMail` once in the Apps Script editor so the emails can be sent.

## Map
- The address panel and "Get directions" button open Google Maps for "Satya The Hive, Sector 102, Dwarka Expressway, Gurugram". Search `google.com/maps` in `index.html` to change it.

## Deploy
Pushing to `master` runs `.github/workflows/static.yml`, which publishes the repository to GitHub Pages at www.ciiindion.com (see `CNAME`).

## Test checklist
- [ ] Every nav link scrolls to its section; the active item highlights
- [ ] Menu button works at phone width
- [ ] Empty or invalid name, email, phone and message each show a message
- [ ] Valid submit: "Sending…", success message, new row in the Sheet, notification and auto-reply emails
- [ ] Sending again from the same email within 30 seconds shows the "please wait" message
- [ ] "Get directions" and the map panel open Google Maps
