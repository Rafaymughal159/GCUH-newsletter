# GCUH Newsletter — Project Summary & Architecture

## Overview
The **GCUH Newsletter** is a responsive, web-based digital publication designed for the **Faculty of Social Sciences at Government College University Hyderabad (GCUH)**. It translates traditional print newsletter layouts into a modern, accessible, and visually striking digital format.

---

## Key Features & Structure
The newsletter is structured into distinct thematic sections corresponding to printed edition standards:
1. **Masthead & Branding**: Features official branding tokens, university affiliation, and faculty title (`Faculty of Social Sciences`).
2. **Leadership Strip & Profiles**: Highlights key university leadership, including the Vice Chancellor, Dean, and departmental heads, complete with professional photography and messages.
3. **Vision & Mission**: Dedicated statement blocks outlining the faculty's academic goals and core values.
4. **Section 01 — Dean's Message & Leadership**: Editorial insights and profiles from faculty leadership.
5. **Section 02 — Campus News**: Highlights recent academic events, seminars, workshops, and student achievements (e.g., M.Phil seminars, convocation coverage, art competitions).
6. **Section 03 — Meet Our Faculty & Faculty Gallery**: Showcases faculty members with structured cards and a responsive photo gallery grid highlighting educators and campus life.

---

## Technical Stack & Styling Architecture
- **HTML5**: Semantic markup structuring the publication layout into clear articles, grids, and sections.
- **Vanilla CSS (`:root` Brand Tokens)**:
  - `--maroon` (`#7A1927`): Primary brand color matching GCUH identity.
  - `--maroon-dark` (`#5C1420`): Deep panels and footer accents.
  - `--gold` (`#C8A951`): Accent color for borders, section numbers, and highlights.
  - `--cream` (`#FBF8F2`) & `--cream-deep` (`#F3E9D2`): Card and container backgrounds.
  - `--blush` (`#F7ECF0`): Faculty card and quote block fills.
- **Responsive Grid & Flexbox**: Fluid layouts utilizing CSS Grid (`grid-template-columns`) and media queries to adapt seamlessly across desktop, tablet, and mobile viewports.
- **Typography**: Editorial pairing of Georgia/Times New Roman (display headers) with Segoe UI/system sans-serif (readable body text).

---

## Asset Management
- **`assets/`**: Contains official logos (`gcuh-logo.png`), hero images, convocation photos, position holders, and seminar banners.
- **`images of faculty/`**: Houses individual faculty portraits and event photographs organized for gallery display.

---

## How It Was Built
1. **Design System Setup**: Defined color, font, and layout tokens in CSS `:root` to establish consistent visual branding.
2. **Layout Architecture**: Built a central `.sheet` container emulating physical newsletter pages with drop shadows and margin constraints, ensuring optimal readability on wide and narrow screens alike.
3. **Content Integration**: Embedded editorial content, news highlights, and leadership messages directly into semantic HTML sections.
4. **Media & Gallery Grids**: Integrated responsive CSS Grid layouts to display faculty headshots and event photographs cleanly across all device resolutions.
