# The Second Income Project – website (design handoff)

This repo holds the **final approved design** of the website as plain HTML files. They are the reference for rebuilding the site in **Next.js**. Each page should look and behave exactly like its HTML file, on desktop and on mobile.

Open any `.html` file in a browser to see the page. No build step is needed.

---

## Pages

| File | Page | Route in Next.js (suggested) |
|---|---|---|
| `index.html` | Home | `/` |
| `programmes.html` | All programmes | `/programmes` |
| `linkedin-marathon.html` | LinkedIn Marathon | `/linkedin-marathon` |
| `personal-branding-cohort.html` | Personal Branding Cohort | `/personal-branding-cohort` |
| `reputation-tribe.html` | Reputation Tribe | `/reputation-tribe` |
| `about.html` | About us | `/about` |

Every page has the same header, the **Programmes ▾** dropdown (desktop), the mobile drawer menu and the same footer. Build these once as shared components.

## Folder structure

```
index.html, programmes.html, linkedin-marathon.html, personal-branding-cohort.html, reputation-tribe.html, about.html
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
  - Personal Branding Cohort: FAQ accordions
  - LinkedIn Marathon: session accordions (`#happens`, native `<details>`) and FAQ accordions
  - Reputation Tribe: the city map form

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
| Home | Results (`#results`, `.rt--video`) | Mohammed's story | 1:24 |
| Home | Results (`#results`, `.rt--video`) | Rohith's story | 1:05 |
| Home | Results (`#results`, `.rt--video`) | Saranya's story | 1:38 |
| Programmes | Stories (`#stories`, `.vid`) | Mohammed's story | 1:24 |
| Programmes | Stories (`#stories`, `.vid`) | Saranya's story | 1:38 |
| Programmes | Stories (`#stories`, `.vid`) | Rohith's story | 1:05 |
| Reputation Tribe | What members say (`#voices`, `.tw-vid`, centre of the top row) | Aryan Pokhriyal's video testimonial | – |

When a real video is added, remove the "Video placeholder" label (`.rt-ph` / `.lbl`) and use a real thumbnail frame from the video.

### 2. Links that still go to `#`

| Page | Link | Needs |
|---|---|---|
| All pages | Footer: Contact, Terms, Privacy, Refunds | Real pages or URLs |
| Home | "AtliQ Technologies" | AtliQ website URL |
| Personal Branding Cohort, LinkedIn Marathon | "Take the Reputation Test" | Reputation Test link (marked `TODO` in the HTML) |
| LinkedIn Marathon | "Register now" (`#apply`) | Registration link for the January edition (it points to the December edition on KonfHub now, marked `TODO`) |
| LinkedIn Marathon | Sessions (`#happens`), Session 6 | Date of the concluding session (shows "Date to be announced") |

On the Programmes page, the Two-day workshop, Retreat and Micro-Entrepreneurship Cohort cards show "Coming soon" (`.go--soon`) instead of a link. Swap in a real link when each page is ready.

### 3. Forms (front-end only right now)

The form only checks the fields and then shows a thank-you message. **Nothing is sent or saved.**

| Page | Form | Fields | Needs |
|---|---|---|---|
| Reputation Tribe | City chapters form (`#city-form`) | name, email, phone, city (dropdown), message (optional) | Backend or API route |

The Personal Branding Cohort page has no application form yet. The "Applications open on 7 December 2026" card in `#apply` is where the form (or a link to it) should go when applications open.

### 4. LinkedIn Marathon seats and names (`linkedin-marathon.html`)

- [ ] **Seats taken:** change `data-taken` on `#seats-live` (now 20 of 50). The hero seat map and the price counter both follow it. Wire it to the registration backend when you can.
- [ ] **Who has booked:** add people to the `JOINED` list in the seats script, newest first: `{name, role, city}`. Only add people who agreed to be named. The faces line under the hero buttons appears from 3 names, the moving "Seats booked" row from 10.

### 5. Before going live

- [ ] Add SEO meta: description, Open Graph image, favicon (use `assets/tsi-mark.svg`)
- [ ] Use `next/image` for the photos (the faces are PNGs; convert them to WebP/AVIF)
- [ ] Check every page at 375px, 768px and 1280px against these HTML files
- [ ] Check keyboard use and focus states for the dropdown, drawer, accordions and video modal
