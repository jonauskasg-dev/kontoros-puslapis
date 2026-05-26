# Antstolio Landing Page Design

## Goal

Build a modern, calm, official one-page representative website for "Antstolio Giedriaus Jonausko kontora" in Klaipėda. The site must help visitors quickly understand what the office is, what services it provides, how to contact it, how to submit documents, where to find auctions, and how to arrive at the office.

## Technology

The project will be a plain static site ready for upload by FTP to an ISPConfig `web` directory. It will not use Node.js, a backend API, a database, CMS, server-side rendering, analytics, third-party tracking scripts, Google Maps iframe, YouTube iframe, reCAPTCHA, or non-essential cookies.

Planned file structure:

```text
index.html
privatumo-politika.html
slapuku-politika.html
assets/
  css/
    style.css
  js/
    main.js
  images/
    hero.jpg
    documents.webp
    office.webp
    klaipeda.webp
```

External actions will use normal links only:

- `tel:` for phone calls.
- `mailto:` for email.
- A regular Google Maps link for directions.
- `https://www.antstoliai.lt` for the Antstoliai information system.
- `https://www.evarzytynes.lt` for electronic auctions.

## Visual Direction

Use the approved "Klaipėda Legal — Warm Editorial" direction. The first impression should be dignified, stable, and readable: a dark navy hero over a local photographic background, warm cream page surfaces, paper-like cards, restrained gold accents, and a subtle legal-process line motif across the hero, service hover states, and process section. The design should feel official and modern without becoming aggressive, promotional, intimidating, or overly sales-oriented.

The palette will use:

- Navy: `#0B1220`.
- Graphite: `#111827`.
- Cream: `#F7F2EA`.
- Paper: `#FFFDF8`.
- Text: `#1F2937`.
- Muted text: `#6B7280`.
- Gold accent: `#C8A45D`.
- Dark gold: `#A77C2F`.
- Institutional blue: `#1E3A8A`.
- Light blue: `#EFF6FF`.
- Border: `#E6DED2`.
- Error: `#B91C1C`.

Headings will use an elegant serif fallback stack. Body text will use a clear sans-serif system stack to avoid external font tracking.

## Imagery

The site will use local optimized images in `assets/images/`. The hero image will use a Taravos Anikė / Klaipėdos dramos teatras old town view. Supporting images may use `.webp`. Photos must avoid recognizable faces as the focal subject, logos, aggressive debt-collection imagery, handcuffs, gavels, and legal clichés.

If downloaded source photos are used, they will be saved locally so the published page does not depend on remote image hosts.

## Page Structure

### Header

The header will be sticky and include the office name, navigation links, and a "Susisiekti" call-to-action. The mobile header will use a keyboard-accessible hamburger menu.

Navigation links:

- Paslaugos
- Kaip kreiptis
- Varžytynės
- DUK
- Kontaktai

### Hero

The hero will include the required single H1:

"Antstolio Giedriaus Jonausko kontora Klaipėdoje"

It will include the provided subtitle about vykdomieji dokumentai, faktinių aplinkybių konstatavimas, dokumentų įteikimas, and other statutory functions. Primary actions:

- Susisiekti su kontora
- Kaip mus rasti
- Elektroninės varžytynės

The hero may use a subtle Ken Burns-style image motion, disabled when `prefers-reduced-motion` is enabled.

### Quick Choice

A "Pasirinkite, kokiu klausimu kreipiatės" section will present five cards:

- Turiu vykdomąjį dokumentą
- Gavau antstolio dokumentą
- Reikia įteikti dokumentus
- Reikia konstatuoti faktines aplinkybes
- Domina varžytynės / realizuojamas turtas

Each card will include a simple icon, a short description, and a restrained hover state.

### Services

The services section will include six cards:

- Vykdomųjų dokumentų vykdymas
- Faktinių aplinkybių konstatavimas
- Dokumentų perdavimas ir įteikimas
- Turto administravimas vykdymo procese
- Turto realizavimas ir varžytynės
- Kitos antstolio teikiamos paslaugos

Text will remain short, official, and legally cautious.

### How To Contact The Office

This section will use a clear four-step timeline or card sequence:

- Pasirinkite situaciją
- Susisiekite su kontora
- Pateikite reikalingą informaciją
- Gaukite tolesnius nurodymus

The timeline will support the subtle gold process-line visual motif.

### Electronic Document Submission

This section will explain that electronic documents can be submitted through the Antstolių informacinė sistema at `www.antstoliai.lt`, using the free-form document submission function.

CTA: "Atidaryti Antstolių informacinę sistemą"

### Auctions

This section will explain that information about electronic auctions and realized property is published in the official electronic auction system.

CTA: "Eiti į elektronines varžytynes"

Additional text will recommend contacting the office with auction or enforcement case details for specific property inspection or information.

### FAQ

The FAQ will be an accordion with short, careful answers:

- Kokius dokumentus reikia pateikti kreipiantis į antstolį?
- Kaip pateikti dokumentus elektroniniu būdu?
- Gavau antstolio dokumentą. Ką turėčiau daryti?
- Kur vyksta elektroninės varžytynės?
- Ar galima informaciją gauti telefonu?
- Ar galima siųsti dokumentus el. paštu?

### Contacts

The contact section will include:

- Antstolio Giedriaus Jonausko kontora
- Tiltų g. 24, LT-91246 Klaipėda
- `+370 46 312705`
- `G.Jonauskas@antstoliai.lt`
- I–IV 8:00–17:00, V 8:00–15:45

The code will include a comment noting that contact details and working hours must be confirmed before launch.

Buttons:

- Skambinti
- Rašyti el. paštu
- Atidaryti žemėlapyje

### Footer

The footer will include the office name, contact details, links to privacy policy, cookie policy, Antstolių informacinė sistema, `evarzytynes.lt`, and the copyright text.

## Mobile Design

Mobile layout will prioritize readability and thumb-friendly actions. Cards will stack vertically. Tap targets will be at least 44px. A sticky bottom contact bar will include:

- Skambinti
- El. paštas
- Žemėlapis

## Interaction And Motion

The site may include:

- Smooth scrolling.
- Scroll reveal.
- Card lift on hover.
- Gold border highlight on hover.
- Subtle hero background movement.
- Accordion animation.
- Soft shadows.
- A thin animated gold process line.

All decorative or non-essential motion will respect `prefers-reduced-motion`.

## Privacy And Cookies

The site will not use non-essential cookies. Cookie policy text will state that visitors are not tracked for marketing or analytics purposes. The privacy policy and cookie policy pages will be simple static pages with clear official language.

## SEO And Structured Data

The home page will include:

- Meta title: "Antstolis Giedrius Jonauskas Klaipėdoje | Antstolio kontora"
- Meta description: "Antstolio Giedriaus Jonausko kontora Klaipėdoje: vykdomųjų dokumentų vykdymas, faktinių aplinkybių konstatavimas, dokumentų įteikimas, varžytynės ir kontaktai."
- Exactly one H1.
- Required H2 section structure.
- JSON-LD markup as `LegalService` or `LocalBusiness`.

## Accessibility

The site will use semantic HTML, clear heading levels, sufficient color contrast, visible focus states, keyboard-accessible navigation and accordion controls, descriptive image alt text, readable font sizes, and mobile tap targets of at least 44px.

## Testing

Before delivery, verify:

- The site opens from local static files.
- Navigation anchors work.
- Mobile menu works by mouse and keyboard.
- FAQ accordion works by mouse and keyboard.
- `tel:`, `mailto:`, map, `antstoliai.lt`, and `evarzytynes.lt` links are present.
- No third-party scripts, analytics, iframes, or external fonts are included.
- Reduced-motion support is present.
- The layout is usable on mobile and desktop.
