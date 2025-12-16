# Alpha Flooring – Conversion Landing Page

## Overview
A premium, conversion-focused landing page for a flooring services business. The site features a video hero, a responsive reviews carousel, clear value propositions, a detailed process walkthrough, and a lead capture form that submits directly to Google Sheets via Google Apps Script. It supports light/dark themes with user preference persistence and includes a rich thank-you experience with animated confetti.

## Key Features
- **Video hero with smart autoplay**
- **Lead capture form** with client-side validation and UX feedback (loading state, toasts)
- **Google Sheets integration** via Google Apps Script (no backend server required)
- **Responsive reviews carousel** (1/2/3 cards per viewport, swipe + arrow nav)
- **Theme toggle** (light/dark) with localStorage persistence
- **Problem-solution and process sections** emphasizing value and trust
- **Thank-you page** with animated confetti and clear next steps
- **Performance touches** (lazy loading fallback, intersection-driven animations)
- **Analytics-ready** with Google Tag Manager snippet

## Tech Stack
- HTML5, CSS3 (custom, responsive)
- Vanilla JavaScript (no frameworks)
- Google Apps Script (form handler -> Google Sheets)
- Google Tag Manager, Font Awesome, Google Fonts

## Project Structure
- `index.html` – Main landing page (hero, form, features, process, reviews, FAQ)
- `styles.css` – Core styling, responsive layout, theme variables
- `problem-solution-styles.css` – Additional styles for the problem/solution block
- `script.js` – UI behavior: theme, form validation + submit, carousel, animations
- `translations.js` – i18n scaffolding (EN/AR content mapping and DOM updates)
- `thank-you.html` – Post-submit confirmation page with confetti animation
- `google-apps-script.js` – Google Apps Script endpoint to append form data to Sheet
- `image/` – Project assets (hero thumbnails, review images, icons)

## How Form Submission Works
1. User completes the form on `index.html`.
2. `script.js` validates required fields, shows a loading state, and sends a JSON POST to your published Google Apps Script Web App URL.
3. `google-apps-script.js` parses the JSON and appends a new row to the active sheet with timestamp and date.
4. On success, the user is redirected to `thank-you.html`.

Update this constant in `script.js` with your deployed Apps Script Web App URL:
```js
const googleSheetsURL = 'https://script.google.com/macros/s/REPLACE_WITH_YOUR_DEPLOYED_URL/exec';
```

Apps Script expected payload example:
```json
{
  "firstName": "Jane",
  "lastName": "Doe",
  "fullName": "Jane Doe",
  "phone": "+1 555 123 4567",
  "email": "jane@example.com",
  "city": "Orlando",
  "areaToCover": "450",
  "propertyType": "residential",
  "flooringType": "vinyl",
  "whenToBegin": "nextMonth",
  "budgetRange": "under5000",
  "message": ""
}
```

## Local Setup
- Open `index.html` in a browser (no build step required).
- Ensure internet access for external CDNs (Fonts, Font Awesome, GTM).
- Update phone numbers, copy, and images under the `image/` folder as needed.

## Deploying the Google Apps Script
1. In Google Drive, create a new Apps Script project and paste `google-apps-script.js` contents.
2. Link it to a Google Sheet or open while a Sheet is active to use `getActiveSpreadsheet()`.
3. Deploy as Web App:
   - Select “Anyone with the link” can access (or appropriate domain access).
   - Copy the deployment URL and set it in `script.js` as `googleSheetsURL`.
4. Submit a test form and confirm a new row is appended.

## Customization Tips
- **Branding**: Update colors in `:root` variables inside `styles.css`.
- **Hero video**: Replace source at `#heroVideo` and `image/thumbnail.png` poster.
- **Copy**: All section copy is in `index.html`; dynamic labels/texts are mirrored in `translations.js`.
- **Carousel**: Cards are defined in `index.html` under `.reviews-track`.

## SEO & Analytics
- Descriptive `<title>` and `<meta name="description">` in each HTML page.
- GTM snippet included; configure tags/triggers in Google Tag Manager.

## Accessibility
- Color contrast mindful themes, focus states, and clear labels.
- Semantic structure and alt text on imagery.

## License
Internal/portfolio project. License as needed.
