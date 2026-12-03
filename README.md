# The Second Income Project – website (design handoff)

This repo holds the **final approved design** of the website as plain HTML files. They are the reference for rebuilding the site in **Next.js**. Each page should look and behave exactly like its HTML file, on desktop and on mobile.

Open any `.html` file in a browser to see the page. No build step is needed.

---

## Pages

| File | Page | Route in Next.js (suggested) |
|---|---|---|
| `index.html` | Home | `/` |
| `programmes.html` | All programmes | `/programmes` |
| `personal-branding-cohort.html` | Personal Branding Cohort | `/personal-branding-cohort` |
| `reputation-tribe.html` | Reputation Tribe | `/reputation-tribe` |
| `about.html` | About us | `/about` |

Every page has the same header, the **Programmes ▾** dropdown (desktop), the mobile drawer menu and the same footer. Build these once as shared components.

## Folder structure

```
index.html, programmes.html, personal-branding-cohort.html, reputation-tribe.html, about.html
assets/
  faces/      member and testimonial photos
  slides/     programme slider images (home page)
  tribe/      Reputation Tribe screenshots
  bhawin.png, host-*.png, tsi-mark.svg (logo mark)
```

Only the assets these pages use are included. Put them in `public/assets/` in Next.js so the paths stay the same.

## How the files are built

- Each page is **self-contained**. The CSS is in a `<style>` block at the top and the JS is in small `<script>` blocks at the bottom. There are no frameworks or libraries.
- **Fonts:** Poppins (headings) and Inter (body) from Google Fonts. Use `next/font/google` in Next.js.
- **Design tokens** are CSS variables in `:root` at the top of each page (`--ink`, `--accent`, `--paper`, `--rule`, and so on). Move them into one global stylesheet or a Tailwind theme.
- **Scroll reveal** (Home): elements with the `.reveal` class fade in when an IntersectionObserver script adds the `.seen` class.
- **Interactive parts written in vanilla JS** need to become React components:
  - Programmes dropdown and mobile drawer (all pages)
  - Home: programme slider, results section, voices marquee
  - Programmes: the "Where should I start?" picker (`#choose`) and the filter tabs on the programme cards
  - Personal Branding Cohort: FAQ accordions and the application form
  - Reputation Tribe: the city map form
- `index.html` has no `<meta name="viewport">` tag. Next.js adds one by default, so nothing breaks, but check the home page on mobile after porting.

## Design rules (please keep these)

- Buttons are **flat**: yellow fill and ink border, **no box-shadow**. On hover, only the background colour changes slightly. The button does not lift.
- Cards and callouts **never** use a thick coloured left border. Use an even border, a background tint or an icon.
- Desktop headlines sit on **2 lines**.
- On mobile, icons and their text sit **side by side**, not stacked.
- Keep pages short. Don't add new sections or extra spacing.
- Don't invent testimonials, income claims or impression numbers.

---

## To do before launch

### 1. Videos (need to be added)

All video tiles are design placeholders right now. Each one shows a play button, a duration and a "Video placeholder" label, and its link goes to `#`. The video files are **not** in this repo.

**Suggested approach:** host the videos on YouTube (unlisted), Vimeo or Cloudinary, then open them in a lightbox/modal player when a tile is clicked. Don't commit large `.mp4` files to the repo.

| Page | Section | Video | Length |
|---|---|---|---|
| Home | Level 1 section (`#level-1`, `a.video`) | Bhawin's intro video ("90 second video from Bhawin") | ~1:30 |
| Home | Results (`#results`, `.rt--video`) | Mohammed's story | 1:24 |
| Home | Results (`#results`, `.rt--video`) | Rohith's story | 1:05 |
| Home | Results (`#results`, `.rt--video`) | Saranya's story | 1:38 |
| Programmes | Stories (`#stories`, `.vid`) | Mohammed's story | 1:24 |
| Programmes | Stories (`#stories`, `.vid`) | Saranya's story | 1:38 |
| Programmes | Stories (`#stories`, `.vid`) | Rohith's story | 1:05 |

When a real video is added, remove the "Video placeholder" label (`.rt-ph` / `.lbl`) and use a real thumbnail frame from the video.

### 2. Placeholder text (content needed from the team)

| Page | Where | What's missing |
|---|---|---|
| Home | Voices marquee (`#voices`) | Real quotes for **Dhruvi, Koushik and Vijay**. Their cards still show a "Placeholder quote" tag. Remove the tag (`.tq-ph`) and add the `tq--real` class once the quote is in. |
| Programmes | Stories (`#stories`) | Saranya's pull-quote still reads `[The one sentence from the video worth pulling out.]` |
| Programmes | LinkedIn Marathon card (`#all`) | `[Dates]` |
| Programmes | "Where should I start?" picker (script data) | LinkedIn Marathon price `[Price]` and two-day workshop price `₹[price]` |
| Programmes | FAQ "What if I can't attend a Saturday?" | `[Recordings are available for [how long]…]` (needs the real policy) |
| Personal Branding Cohort | Calendar (`#happens`) | 8 × `[Session topic]`, one for each Saturday session |

### 3. Links that still go to `#`

| Page | Link | Needs |
|---|---|---|
| All pages | Footer: Contact, Terms, Privacy, Refunds | Real pages or URLs |
| Home | "AtliQ Technologies" | AtliQ website URL |
| Programmes | LinkedIn Marathon: "Read more" | Page or URL |
| Programmes | Two-day workshop: "Read more" | Page or URL |
| Programmes | Retreat: "Register interest" | Form or URL |
| Programmes | Micro-Entrepreneurship Cohort: "Read more" | Page or URL |
| Personal Branding Cohort | "Take the Reputation Test" | Reputation Test link (marked `TODO` in the HTML) |

### 4. Forms (front-end only right now)

Both forms only check the fields and then show a thank-you message. **Nothing is sent or saved.**

| Page | Form | Fields | Needs |
|---|---|---|---|
| Personal Branding Cohort | Application form (`#apply-form`) | name, email, LinkedIn URL, stage, what you want to be known for | Backend or API route (Google Sheet, CRM, email) plus spam protection |
| Reputation Tribe | City map form (`#city-form`) | name, city, email | Backend or API route |

### 5. Before going live

- [ ] Add SEO meta: description, Open Graph image, favicon (use `assets/tsi-mark.svg`)
- [ ] Use `next/image` for the photos (the faces are PNGs; convert them to WebP/AVIF)
- [ ] Check every page at 375px, 768px and 1280px against these HTML files
- [ ] Check keyboard use and focus states for the dropdown, drawer, accordions and video modal
- [ ] Re-check facts against the latest decisions: applications open **7 Dec 2026**, the cohort starts **Sat 9 Jan 2027** (8 Saturdays + 2 reviews, 8–10 PM IST), fee **₹9,000 till 15 Dec, then ₹11,500**, **50 seats**
