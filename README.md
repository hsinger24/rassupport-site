# rassupport.org

Patient-facing guide to the supportive-care medicines for Rasonque (daraxonrasib):
the daily skin routine, rash, mouth sores, nausea, and diarrhea.

Content comes from the patient information guide
*Supportive Medications for Rasonque (daraxonrasib)*, v1.12 (12/4/26). No clinical
content is added beyond that guide.

## What this is

A static site. No accounts, no cookies, no analytics, no server. The one third-party embed is the
how-to video (`#video`): YouTube's privacy-enhanced player (youtube-nocookie.com), added to the page
only when the visitor taps play or a chapter. The video ID and chapter times are in `js/app.js` and
`index.html`. The daily checklist
is kept in the visitor's own browser (`localStorage`) and clears each day.

- `index.html` — the whole app; screens are sections switched by URL hash
  (`#home`, `#routine`, `#today`, `#symptoms`, `#rash`, `#mouth`, `#nausea`, `#diarrhea`,
  `#caregivers`, `#video`, `#guide`, `#about`)
- Home introduces the site on a visitor's first visit (the care team's wording), then greets them by
  time of day. Below the routine card: a video card with a thumbnail that opens the how-to video
  (the thumbnail and the Video page poster are the video's title frame, `img/video-poster.jpg`),
  one row into Symptoms, and a Learn card (patient guide, caregivers). The globe button opens the patient guide.
- `#about` holds what the site is, the medical disclaimer and the privacy note; Home's footnote
  carries the short version (education only, follow your care team, 911 in an emergency) and links to it.
- The routine is six steps in the morning (antibiotic pill, spray, two steroid creams,
  moisturizer, sunscreen) and five in the evening (no sunscreen). The sky at the top of each
  screen follows the routine being shown: clear blue for morning, a soft indigo for evening
  ("Clinical Blue" palette; blue marks progress). Type is Figtree throughout, in sentence case.
- No tab bar. Home links to everything (routine, today's checklist, the other routine, symptoms,
  caregivers); inner screens have a back button.
- No clinical contact features: no call button, phone numbers or Call screen. Warnings on the symptom
  screens say to contact your care team, as plain text.
- Website feedback: a "Send feedback to improve this website" button on `#about` and a link with the same wording in Home's footnote open an email
  to rassupport.website.feedback@gmail.com. The About card says the inbox is not for medical questions.
- `css/site.css`, `js/app.js` — styles and behaviour. `index.html` links them with `?v=<date>`; change that
  value whenever either file changes, so browsers don't pair a new page with a cached old file
- `img/` — product photos cropped from the printed guide
- `guide/` — the patient information guide as PDFs, one per language: English (`en`, v1.12, which adds
  a QR code to the footer and is otherwise the same as v1.11),
  Bengali (`bn`), Simplified Chinese (`zh-hans`), Greek (`el`), Hindi (`hi`), Korean (`ko`),
  Russian (`ru`) and Spanish (`es`), all still v1.11. Each has a row on the Guide screen.
- `CNAME` — custom domain for GitHub Pages
- `404.html` — sends unknown paths back to `/`

## Not yet in this version

- Rash photos for mild, moderate and severe, and what to do for each (from the dermatology team;
  the Rash screen shows labelled placeholders)

## Hosting

GitHub Pages, branch `main`, root folder. Custom domain `rassupport.org` with
"Enforce HTTPS" on. The page carries `<meta name="robots" content="noindex">` until
the care team clears it for search engines; remove that line to go public.
