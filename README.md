# Creating a Website - HTML5 Event Development & Web Design

Welcome to the **Group Website Project** for HTML5 event development and modern web design. This repository is a small, hands-on learning hub: working browser-event demos, the patterns behind them, and links to the real projects those patterns now power.

It serves as a foundational resource for the [Family Media Network](https://orris0.vercel.app/) initiative. The main site code lives in [orris0/orris0](https://github.com/orris0/orris0); this repo is where the HTML5, CSS, and event-handling practice is kept simple enough to read in one sitting.

**Project hub:** open `index.html` — on GitHub Pages, or straight from a clone. There is no build step.

---

## 🌐 Community & Collaboration

### Join Our Facebook Community

- **[HTML5 Event Development & web design](https://facebook.com/groups/749574875706084/)** — the related public group for HTML5, web design, and app-development collaboration. A refreshed name, description, tags, rules, and cover are prepared, but they have **not** been verified as applied by a group admin yet.
- **[Family-media-network & community hub](https://www.facebook.com/familymedianetwork)** — the public Facebook Page for the shelter-advocacy work. Its website link, action button, and About text are still being finished.

> Earlier versions of this README linked to guessed Facebook group URLs. Those were wrong and have been replaced with the verified links above. There is no published private membership group link: the planned Exclusive Members group has not been verified as created.

---

## 🚀 Getting Started

No Node.js, no `npm install`, no dependencies — earlier instructions said otherwise, but this repo has never had a `package.json`. It is plain HTML, CSS, and JavaScript in one file.

1. **Clone the repository**

   ```bash
   git clone https://github.com/orris0/Creating-a-website.git
   cd Creating-a-website
   ```

2. **Open the page**

   Open `index.html` in any modern browser, or serve the folder if you prefer:

   ```bash
   python3 -m http.server 8000
   # then visit http://localhost:8000
   ```

3. **Edit it**

   Everything — markup, styles, and script — is in `index.html`, so it also opens cleanly in a phone editor such as Acode.

---

## 📂 Actual Project Structure

```text
Creating-a-website/
├── index.html                          # Project hub: feed, Event Lab, learning path
├── lessons/
│   └── event-delegation.html           # Lesson 1: one listener, many buttons
├── .nojekyll                           # Serve the static page as-is on GitHub Pages
├── .github/
│   └── workflows/
│       └── notify-site.yml             # On push, dispatch a rebuild notice to orris0/orris0
└── README.md                           # This file
```

Plus Lesson 1, [Event Delegation](lessons/event-delegation.html). That is the whole repository. Earlier versions of this README described `css/`, `js/`, `assets/`, `package.json`, and a LICENSE file that do not exist here; the structure above is the real one. No license file is present, so no license is claimed.

---

## 🎨 What's in the hub

### HTML5 Event Lab (working, page-only demos)

1. **Click** — `addEventListener('click', …)` with `aria-live` feedback
2. **Input** — live preview and character count as you type
3. **Keyboard** — `keydown` reporting `event.key` and `event.code`
4. **Form** — validation with `preventDefault()`; the form submits nowhere
5. **Drag & touch** — Pointer Events (`pointerdown` / `pointermove` / `pointerup`) unifying mouse and touch
6. **Delegation** — one listener handling every Like button in the feed

Nothing typed, tapped, or dragged in the demos is sent, saved, or published.

### Feed, search, and filters

The deep-purple glass, Facebook-style theme from the Family Media Network dashboard, adapted for learning: top bar, cover and profile header, section tabs, All Feeds / Learn / Projects / Community filters, live search, an item counter, and a light/dark toggle. Every card links to an actual file in this repo or a live Family Media Network project — no invented lessons, members, or statistics.

### Modern web design practice

- **Semantic HTML5:** header, nav, main sections, articles, footer
- **Responsive:** mobile-first CSS Grid and Flexbox
- **Accessible:** labels, focus outlines, `aria-pressed`, `aria-live`, keyboard-operable demos
- **No dependencies:** system fonts, inline CSS/JS, fast on a phone

---

## 📚 Learning Path

1. **Semantic HTML5** — read `index.html` top to bottom.
2. **Responsive CSS** — glass panels, gradients, and Grid, in the spirit of *CSS Secrets*.
3. **Events** — work through the Event Lab, then find the same patterns in the live dashboard and the StretchTek visual guide.
4. **jQuery ideas, modern JavaScript** — selection, delegation, and interaction concepts from *jQuery: Novice to Ninja*, written here without a library.
5. **Ship it** — GitHub Pages for static pages like this one; Vercel for the Family Media Network itself.

Foundational reading: *Creating a Website: The Missing Manual*, *Practical HTML5 Projects*, *CSS Secrets*, and *jQuery: Novice to Ninja*.

```javascript
// Event delegation: one listener, many buttons
cards.addEventListener('click', (event) => {
  const button = event.target.closest('.like');
  if (!button) return;
  button.textContent = '♥ Liked';
});
```

---

## 🔗 Integration with Family Media Network

| Surface | What it is | Status |
| --- | --- | --- |
| [orris0.vercel.app](https://orris0.vercel.app/) | Free public hub: resources, rights, reports, letters, helplines | Live |
| [Home dashboard](https://orris0.vercel.app/#dashboard) | v3.5 glass dashboard: toggle, filters, live search | Live |
| [Shelter Oversight](https://orris0.vercel.app/oversight/) | Records, dossiers, letters, helplines | Live; forms are browser-only |
| [Membership Hub](https://orris0.vercel.app/membership/) | Main Free, Exclusive, Family & Advocates tiers | Live; **checkout disabled** |
| [StretchTek Bermuda visual guide](https://orris0.vercel.app/stretchtek-bermuda/#visual-guide) | Featured project, published with permission | Live |
| [Facebook Page](https://www.facebook.com/familymedianetwork) | Family-media-network & community hub | Essentials still being finished |
| [HTML5 group](https://facebook.com/groups/749574875706084/) | Related public developer group | Fix pack not verified as applied |

**Membership, accurately:** Exclusive is planned as a **one-time donation of $10 or more for lifetime access** when checkout opens — no monthly subscription. Checkout, sign-in, and family-code verification are disabled until Stripe, Supabase, the private group, and launch tests are confirmed. Emergency help, helplines, rights information, public reports, and public letters stay free. The Family Media Network does not provide legal advice, confidential intake, or emergency assistance; accounts published there are allegations with a standing right of reply.

### Related repositories

- [orris0/orris0](https://github.com/orris0/orris0) — Family Media Network (main project)
- [orris0/academicpages.github.io](https://github.com/orris0/academicpages.github.io) — professional profile, portfolio, and teaching site

Earlier links to `css-secrets` and `jquery-novice-to-ninja` repositories were removed: those repos do not exist under this account. The books remain in the reading list above.

---

## 🤝 Contributing

1. Fork this repository and create a focused branch.
2. Make one clear change with descriptive commits.
3. Test on a phone and with a keyboard; keep demos page-only unless a real backend exists.
4. Open a pull request explaining what a learner gets from the change.

Group rules we build by: stay on topic, explain your post, no spam or unsafe contact solicitations, be constructive, credit sources, and mark solved questions.

**Safety:** never commit secrets, tokens, member lists, personal or survivor records, or private media. Do not invent members, statistics, lessons, prices, or completion claims — if a surface is planned or disabled, say so.

## 🐛 Reporting Issues

Open an [Issue](https://github.com/orris0/Creating-a-website/issues) with a clear title, steps to reproduce, expected vs. actual behavior, and your browser and device.

---

*Last updated: December 11, 2026 — hub added, links verified, structure and setup corrected to match the actual repository.*
