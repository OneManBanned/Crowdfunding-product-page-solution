# Crowdfunding Product Page

A responsive crowdfunding product page built as a solution to the [Frontend Mentor Crowdfunding Product Page challenge](https://www.frontendmentor.io/challenges/crowdfunding-product-page-7uvcZe7ZR).

**Live site:** [onemanbanned.github.io/Crowdfunding-product-page-solution](https://onemanbanned.github.io/Crowdfunding-product-page-solution/)

![Crowdfunding Product Page](./images/screenshot.png)

---

## Features

- **Pledge selection** — choose a reward tier and enter a pledge amount
- **Live progress updates** — the total raised and backer count update after confirming a pledge
- **Stock tracking** — reward tiers show remaining stock and disable when sold out
- **Bookmark toggle** — save the campaign for later
- **Modal pledge flow** — the pledge form opens in a modal with keyboard focus management
- **Responsive layout** — mobile-first, scaling to tablet and desktop breakpoints

---

## Tech Stack

- **HTML5** — semantic markup
- **CSS** — custom properties, Flexbox, CSS Grid, mobile-first workflow
- **Vanilla JavaScript** — pledge logic, modal handling and live updates
- **GitHub Pages** — static hosting

---

## What I Learned

- Managing interdependent state in vanilla JavaScript: the pledge total, backer count, remaining stock and progress bar all need to stay in sync after a single action
- Building a modal that traps focus and closes on Escape, rather than relying on a library
- Using CSS custom properties to keep the colour system consistent across the page and the modal
- Handling the "sold out" state so a reward tier becomes unavailable without breaking the rest of the page

---

## Author

**Brendan Lawless**
[brendanlawless.co.uk](https://brendanlawless.co.uk) · [GitHub](https://github.com/OneManBanned)
