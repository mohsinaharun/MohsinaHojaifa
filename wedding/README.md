# Mohsina & Hojaifa Wedding Invitation

A mobile-first, single-page wedding invitation. Open `index.html` directly for a visual preview. To test audio playback locally, serve this folder over HTTP with `python3 -m http.server 8765` and open `http://localhost:8765`.

## Personalise the page

- **Hero artwork:** `Golden Garden Wedding Portrait.png` is used directly in the hero. Keep it beside `index.html`; replace the image `src` and the `og:image` URL together if you change the artwork. The mobile hero uses a centered crop; desktop shows the full portrait.
- **Background texture:** `texture1.jpg` supplies the subtle embossed floral paper on ivory sections, and `texture.png` adds a faint embossed treatment on burgundy sections. Keep both beside `index.html`.
- **Monogram:** The supplied `Screenshot 2026-12-18 at 12.40.10 PM.png` provides the intertwined MH lettering on the welcome gate and closing. Keep it beside `index.html`; its SVG image reference crops and recolors the mark.
- **Nasheed:** The supplied `Abeer_Nehme_-_-_Bi_Saraha_(mp3.pm).mp3` is loaded from the project root. Replace the `src` on the `#nasheed` audio element if you change the filename. It starts only after the visitor opens the invitation.
- **Guest note:** Edit the evening and attire copy in the `#guest-notes` section in `index.html`. The note includes the buffet and couple arrival time, clothing guidance, and color swatches.
- **Guest links:** Add a URL-encoded name as a query parameter, for example `yoursite.com/?guest=Name%20Here`. The name appears in the welcome and RSVP message.
- **Calendar duration:** The calendar links currently use 7:00 pm–10:00 pm Dhaka time. Adjust `eventEnd` in the script and the `dates` value in the Google Calendar link if needed.

## Publish

**Netlify:** Drag the folder into Netlify Drop, or connect its Git repository and use the repository root as the publish directory. No build command is needed.

**GitHub Pages:** Push the files to a repository, then choose **Settings → Pages**, select the branch and repository root, and save. The site will be served as a static page.

Keep the `images/` and `audio/` paths at the site root when adding your final assets. Google Fonts, Maps, and Calendar links require an internet connection.
