<div align="center">
  <h1>My Portfolio</h1>
  <p><strong>Personal portfolio of Amartya Kushwaha — AI &amp; Full Stack Engineer</strong></p>
  <p><em>Building Intelligent Software. AI · Backend · Cybersecurity · Full Stack.</em></p>

  [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
  [![React](https://img.shields.io/badge/React-19.x-61dafb?logo=react&logoColor=black)](https://react.dev/)
  [![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
  [![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
  [![TanStack Start](https://img.shields.io/badge/TanStack-Start-orange)](https://tanstack.com/start)
</div>

<br />

| | |
|---|---|
| **Repository** | https://github.com/iamartya15/My-Portfolio |
| **Demo video** | [Watch the 42-second walkthrough (MP4)](https://drive.google.com/file/d/1m9SGPPTNkLkEnYOiOv1HzcET6cniJEgj/view) |
| **All README media** | [Screenshots, GIF and video (Google Drive folder)](https://drive.google.com/drive/folders/1ZVeWzOfsPF-SOEllf_ZZkggTM-xv1zWV) |

A single-page portfolio site for Amartya Kushwaha, a final-year B.Tech CSE (AI & ML) student. One long page with a sticky navbar and seven sections: a hero with a typewriter role line and a code-card, About with animated counters, Skills in seven groups, an Experience timeline (IBM × AKTU cybersecurity internship, CodSoft Python internship), five project cards, a Credentials section (certifications and achievements), and a Contact section whose form opens the visitor's own email client with the message pre-filled. There is no backend and no database; all content lives in one data file (`src/components/portfolio/data.ts`).

This README documents everything in the project with honest status, verified by building the project and running it locally on **7 December 2026**. Note: this repository is an earlier Lovable-built portfolio. The author's current live portfolio is a different project at [iamartya.vercel.app](https://iamartya.vercel.app); this README only describes the code in this repo.

**Status legend:** ✅ Working (verified) · ⚠️ Partial / with conditions · ❌ Not working / not available

---

## Table of contents

1. [Demo video and animated tour](#demo-video-and-animated-tour)
2. [Feature list A–Z](#feature-list-az)
3. [Screenshots](#screenshots)
4. [What works (verified)](#what-works-verified-7-dec-2026)
5. [What does NOT work / partial](#what-does-not-work--partial-honest-list)
6. [Pages and routes](#pages-and-routes)
7. [Tech stack](#tech-stack)
8. [Run it locally](#run-it-locally)

---

## Demo video and animated tour

**Walkthrough video (42 seconds, MP4):** hero → about → skills → experience → projects → credentials → contact → footer → full page.

▶️ **[Watch / download the walkthrough](https://drive.google.com/file/d/1m9SGPPTNkLkEnYOiOv1HzcET6cniJEgj/view)** · [Direct MP4 link](https://drive.google.com/uc?export=view&id=1m9SGPPTNkLkEnYOiOv1HzcET6cniJEgj)

### Animated page tour (GIF)

| |
|:---:|
| **Full page scroll tour** |
| <img src="https://drive.google.com/uc?export=view&id=1gQmgukfC7po1hbn8YfqMbqAihhroDoqw" alt="My Portfolio animated scroll tour" width="640" /> |

---

## Feature list A–Z

| Feature | What it does | Status |
|---|---|---|
| About section | Bio plus animated counters: 12+ projects shipped, 2 internships, 4+ certifications, 25+ technologies | ✅ |
| Contact cards | Email, phone and location cards, plus GitHub and LinkedIn buttons | ✅ |
| Contact form | Name, email and message form; on submit it opens the visitor's email client (`mailto:`) with subject and body pre-filled. No server receives the message | ⚠️ |
| Credentials section | 4 certifications and 5 achievements as cards | ✅ |
| Error boundary | Friendly error page with Try again / Go home if rendering fails | ✅ |
| Experience timeline | IBM × AKTU Cybersecurity Virtual Intern (June 2025) and CodSoft Python Programming Intern (Nov–Dec 2024) | ✅ |
| Footer | Social links and back-to-top | ✅ |
| Hero | Name, tagline, typewriter role line, availability badge, code-style profile card with skill levels | ✅ |
| Mobile menu | Hamburger menu with the same anchor links on small screens | ✅ |
| Navbar | Sticky glass navbar with anchor links (About, Skills, Experience, Projects, Contact) and a Resume button | ✅ |
| Not-found page | Custom 404 page with a Back home button | ✅ |
| Projects section | 5 project cards (Malware Analysis & Reverse Engineering, Bank Management System, Password Generator, To-Do List, Calculator) with tech tags and highlight lists | ✅ |
| Project Code / Demo buttons | Both buttons on every project card link to the author's GitHub profile, not to per-project repositories or demos | ⚠️ |
| Resume button | Links to the resume PDF hosted as a Lovable asset (`/__l5e/assets-v1/…` URL). The PDF is not stored in this repository | ⚠️ |
| Scroll progress bar | Gradient bar at the top that fills as the page scrolls | ✅ |
| SEO and social meta | Page title, description, Open Graph and Twitter meta, plus a schema.org Person JSON-LD block | ✅ |
| Skills section | 7 groups: Programming, Frontend, Backend, Databases, Core CS, Cybersecurity, Tools | ✅ |
| Social links | GitHub, LinkedIn and email icons in the hero, contact section and footer | ✅ |

**Count: 18 features — 15 ✅ · 3 ⚠️ · 0 ❌**

---

## Screenshots

*Captured from a local run of this repository's code on 7 Dec 2026 (desktop view, 1280 px). Click any screenshot to open the full-resolution file.*

#### Hero — top of page
Typewriter role line, code card, Hire Me / Resume / View Projects buttons. ✅

<a href="https://drive.google.com/file/d/11L-ijt7egundzv2xgPYG7uU6KUweomOs/view"><img src="https://drive.google.com/thumbnail?id=11L-ijt7egundzv2xgPYG7uU6KUweomOs&sz=w1280" alt="Hero section" width="880" /></a>

#### About
Bio and animated stat counters. ✅

<a href="https://drive.google.com/file/d/1vXN3YXHuPlMoCBnD5A6KWygHVhaqDwjU/view"><img src="https://drive.google.com/thumbnail?id=1vXN3YXHuPlMoCBnD5A6KWygHVhaqDwjU&sz=w1280" alt="About section" width="880" /></a>

#### Skills
Seven skill groups. ✅

<a href="https://drive.google.com/file/d/1QuwqhdXuZk21sWIY1xmSIC9GpJe34XEq/view"><img src="https://drive.google.com/thumbnail?id=1QuwqhdXuZk21sWIY1xmSIC9GpJe34XEq&sz=w1280" alt="Skills section" width="880" /></a>

#### Experience
Internship timeline. ✅

<a href="https://drive.google.com/file/d/1hBs-qfz9gNw_a9eEivtFpn3LTMSehdV3/view"><img src="https://drive.google.com/thumbnail?id=1hBs-qfz9gNw_a9eEivtFpn3LTMSehdV3&sz=w1280" alt="Experience section" width="880" /></a>

#### Projects
Five project cards with tech tags and highlights. ✅ (buttons link to the GitHub profile ⚠️)

<a href="https://drive.google.com/file/d/14QpueYYNW4RyEY2QtzeWAip-MEkhZk5-/view"><img src="https://drive.google.com/thumbnail?id=14QpueYYNW4RyEY2QtzeWAip-MEkhZk5-&sz=w1280" alt="Projects section" width="880" /></a>

#### Credentials
Certifications and achievements. ✅

<a href="https://drive.google.com/file/d/1OhsLWFJRyy-Qokwc9CNyCIBrKslp0AcH/view"><img src="https://drive.google.com/thumbnail?id=1OhsLWFJRyy-Qokwc9CNyCIBrKslp0AcH&sz=w1280" alt="Credentials section" width="880" /></a>

#### Contact
Direct contact cards and the mailto form. ⚠️ form needs the visitor's email client.

<a href="https://drive.google.com/file/d/1qElutZx4Cs-PqRbijFcqYgvQ_64-iFAP/view"><img src="https://drive.google.com/thumbnail?id=1qElutZx4Cs-PqRbijFcqYgvQ_64-iFAP&sz=w1280" alt="Contact section" width="880" /></a>

#### Full page
The whole one-page site in a single capture.

<a href="https://drive.google.com/file/d/1kH7ziJRSwz_7Rtlw75DF23I7WSpur3wI/view"><img src="https://drive.google.com/thumbnail?id=1kH7ziJRSwz_7Rtlw75DF23I7WSpur3wI&sz=w1280" alt="Full page" width="880" /></a>

---

## What works (verified, 7 Dec 2026)

| # | Feature | Evidence |
|---|---------|----------|
| 1 | Production build | `bun run build` completed successfully (Nitro output generated) |
| 2 | Page loads | Local dev server returned HTTP 200 with the full page server-rendered |
| 3 | All seven sections render | Hero, About, Skills, Experience, Projects, Credentials and Contact all captured in screenshots from the local run |
| 4 | Animations | Framer Motion entrance animations, typewriter role line and animated counters visible in the run and the GIF tour |
| 5 | Navigation | Navbar anchor links, mobile menu and scroll progress bar present and rendered |

## What does NOT work / partial (honest list)

| # | Item | Status | Detail |
|---|------|--------|--------|
| 1 | Contact form delivery | ⚠️ | The form does not send anything to a server. It builds a `mailto:` link, so the message only goes out if the visitor has an email client configured. |
| 2 | Resume PDF | ⚠️ | The Resume buttons link to a Lovable-hosted asset URL. The PDF file itself is not in this repository, so the link depends on Lovable hosting staying up. |
| 3 | Project Code / Demo buttons | ⚠️ | On all five project cards, both buttons point to the author's GitHub profile page. There are no per-project repository or live-demo links in the data file. |
| 4 | Backend / database | ❌ | None, by design. This is a static-content single-page site; all content is edited in `src/components/portfolio/data.ts`. |

---

## Pages and routes

| Route | Page | Status |
|-------|------|--------|
| `/` | The portfolio one-pager (sections: `#about`, `#skills`, `#experience`, `#projects`, `#credentials`, `#contact`) | ✅ |
| any other path | Custom 404 page | ✅ |

## Tech stack

- **Framework:** React 19 + TanStack Start (SSR) with TanStack Router, TypeScript
- **Build:** Vite 8, Nitro output, Bun or npm
- **Styling:** Tailwind CSS 4, Radix UI primitives (shadcn-style components in `src/components/ui`), Framer Motion animations, Lucide and react-icons icons
- **Forms:** React Hook Form is installed; the contact form itself is a plain form that builds a `mailto:` link
- **Content:** one data file, `src/components/portfolio/data.ts` (profile, skills, experience, projects, certifications, achievements, stats)

## Run it locally

```bash
git clone https://github.com/iamartya15/My-Portfolio.git
cd My-Portfolio
npm install     # or: bun install
npm run dev     # Vite dev server
npm run build   # production build
npm run lint    # ESLint
```

---

## Author

**Amartya Kushwaha** — B.Tech CSE (AI & ML), R.R. Institute of Modern Technology, Lucknow.
GitHub: [@iamartya15](https://github.com/iamartya15) · Current live portfolio: [iamartya.vercel.app](https://iamartya.vercel.app)

## License

MIT — see [LICENSE](LICENSE).

---

*Screenshots, the GIF tour and the walkthrough video in this README were captured from a local run of this repository on 7 December 2026 and are hosted in a [public Google Drive folder](https://drive.google.com/drive/folders/1ZVeWzOfsPF-SOEllf_ZZkggTM-xv1zWV). Feature status was verified against the code and the running site; anything not fully verified is marked ⚠️ or ❌ above instead of being claimed as working.*
