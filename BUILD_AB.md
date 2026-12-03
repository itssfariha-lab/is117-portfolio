# Review 3 — Build A/B — Portfolio
**Course:** IS117 · **Checkpoint:** December 3, 2026  
**Student:** Tasnim Fariha  
**Build status:** Both versions committed to `main`; GitHub Pages publication and real classmate usability test require confirmation.

## Both layouts (source paths and anticipated GitHub Pages URLs)
- **Layout A:** [index.html](index.html) — planned GitHub Pages URL: https://itssfariha-lab.github.io/is117-portfolio/
- **Layout B:** [layout-b.html](layout-b.html) — planned GitHub Pages URL: https://itssfariha-lab.github.io/is117-portfolio/layout-b.html
- **Responsive stylesheet:** [styles.css](styles.css)
- **Accessible résumé:** [resume.html](resume.html) · [source résumé](RESUME.md)
- **T-shirt project:** [VOID repository](https://github.com/itssfariha-lab/is117-brand-studio)
- **Group project:** [Morrow Beauty Studio website](https://cf344.github.io/is117-group-business/) · [group repository](https://github.com/cf344/is117-group-business)
- **Portfolio repository:** https://github.com/itssfariha-lab/is117-portfolio
- **Professional profiles:** [GitHub](https://github.com/itssfariha-lab) · [LinkedIn](https://www.linkedin.com/in/tasnim-fariha-238b56391/)

**How to publish:** GitHub repository → Settings → Pages → Build and deployment → Deploy from a branch → `main` / `/(root)` → Save. The above URLs should only be described as *live* after they open and display the expected pages. Keep both versions deployed.

## Layouts and decision
**A — Intro-first:** Light navy/blue design, intro statement, project-card grid, About, résumé and profile navigation. Good for a friendly first impression, but project details appear after the hero.

**B — Project-first (preferred):** Dark portfolio with an immediate quick-link menu and a simple vertical list spelling out each role. This puts code and individual contribution details near the top, and seems faster to scan. **This is a design-based prediction, not a measured usability finding.** Both versions are built with static HTML and responsive CSS, consistent with the prior plan.

## Individual contribution and honest AI disclosure
I supplied the career direction, prior project history, role descriptions, and review criteria, and decided to use a simpler, readable HTML/CSS portfolio. ChatGPT assisted in drafting and implementing both layouts, semantic structure, styling, and this record. I must personally inspect the resulting pages and verify the claims before submitting. Do not claim I independently hand-coded every element.

My T-shirt project is VOID Brand Studio, an artistic storefront concept. For Morrow Beauty Studio, the team README credits me (Member 3) with booking-flow research and documentation, the confirmation screen, request IDs and browser-based storage. Other teammates created the homepage/services and booking form. The group site's final peer checks may still be ongoing.

## Issue feedback: decision → change → remaining check
| Peer issue | Decision | Build response | Remaining evidence |
| --- | --- | --- | --- |
| [#1](https://github.com/itssfariha-lab/is117-portfolio/issues/1) | Accept | README rewritten for build stage | Reviewer retry |
| [#2](https://github.com/itssfariha-lab/is117-portfolio/issues/2) | Accept | Add planned Pages links and setup instructions | Confirm public deployment |
| [#3](https://github.com/itssfariha-lab/is117-portfolio/issues/3) | Partially accept | Add HTML résumé plus Print → Save as PDF option | Separately hosted PDF deferred |
| [#4](https://github.com/itssfariha-lab/is117-portfolio/issues/4) | Accept | Responsive widths, visible focus styles and reduced-motion CSS | Human mobile / keyboard check |
| [#5](https://github.com/itssfariha-lab/is117-portfolio/issues/5) | Accept | VOID's deliberate large typography and contrast influence A/B visual hierarchy | Ask reader whether hierarchy helps |
| [#6](https://github.com/itssfariha-lab/is117-portfolio/issues/6) | Accept | Each case states problem, my role, skills, source; status visible | Reader checks every card |
| [#7](https://github.com/itssfariha-lab/is117-portfolio/issues/7) | Accept | Clear HTML résumé destination and print option | Confirm mobile readability |

Issues remain open until their reviewers actually retry. Commits for initial build reference relevant issues; documentation and README commits reference #1 and #2.

## Check record — never confuse source inspection with usability tests
| Check | A | B | Status / method |
| --- | --- | --- | --- |
| Links to both projects | Included in HTML | Included in HTML | Source inspection; real opening needed |
| Identifies *my* group work | Card describes Member 3 | Entry says my part | Source inspection |
| Résumé access | Links to resume.html | Links to resume.html | Source inspection |
| GitHub + LinkedIn | Visible in intro | Visible in quick links | Source inspection; live navigation needed |
| Mobile CSS | Grid stacks under 800px | Columns stack under 800px | CSS inspection, *not device-tested* |
| Keyboard focus | :focus-visible styles | :focus-visible styles | CSS inspection, *not keyboard-tested* |
| GitHub Pages deployed | Not verified | Not verified | Visit both URLs after settings |
| Independent classmate task | Reviewed | Reviewed | Issue #8: projects, roles, résumé and repositories easy to locate; B preferred |

### Classmate test instructions (do not coach)
Ask one classmate to use Layout A, then Layout B, and independently locate: **(1)** VOID project, **(2)** Morrow Beauty Studio, **(3)** what Tas personally built for the group, **(4)** résumé, **(5)** real LinkedIn and GitHub profiles, **(6)** the T-shirt/group/portfolio code repositories. Request they open each link. Have them try both on phone, keyboard if available, and record any failures. Do not say the reviewer completed these tasks until they do.

**Fill in after actual review:**
- Reviewer name / date: [Issue #8](https://github.com/itssfariha-lab/is117-portfolio/issues/8), Dec 3, 2026; reviewer name not recorded here.
- Layout A time / difficulties: No timing reported; projects, roles, résumé and repositories easy to locate.
- Layout B time / difficulties: No timing reported; reviewer preferred quick links.
- Phone / keyboard results: **Pending**
- Issue links and specific fixes: **Pending**
- Reviewer retry outcome: **Pending**

**Class participation:** Request a reviewer retry on any fixes and, if no response before deadline, document the request and contact Professor Williams.

## Private Canvas career reflection
Keep a personal reflection in Canvas, not this public repo. Suggested topics: what business analyst work appeals to you, skills from the two projects, one area to improve, and why you chose B. Write it in your own words.

## Rubric self-check (do not claim full marks)
- **Complete:** Both coded; live publishing still requires confirmation.
- **Thoughtful:** Contrasting layouts and documented choice.
- **Checked:** Source-level checks recorded; independent user and device checks pending.
- **Understood:** Decision, ownership and AI assistance explained here.

## Independent peer review — December 3
[Issue #8](https://github.com/itssfariha-lab/is117-portfolio/issues/8) reports both layouts reviewed, résumé, GitHub, repositories and group website opened successfully; LinkedIn destination not independently verified. Reviewer preferred B for quick links. No timing or device-specific results supplied. Accept clearer profile placement in A (add navigation links); investigate LinkedIn separately; defer live T-shirt link until verified and hosted PDF until ready (HTML print option exists). Request retry before closing. B remains preferred, now supported by reviewer feedback.
