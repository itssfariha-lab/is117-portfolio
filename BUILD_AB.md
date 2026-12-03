# Review 3 — Build A/B — Portfolio
**Course:** IS117 · **Checkpoint:** December 3, 2026  
**Student:** Tasnim Fariha  
**Build status:** Both versions committed to `main`; both Pages layouts load according to my manual test, and classmate review is recorded in issue #8.

## Both layouts (source paths and live GitHub Pages URLs)
- **Layout A:** [index.html](index.html) — live GitHub Pages URL: https://itssfariha-lab.github.io/is117-portfolio/
- **Layout B:** [layout-b.html](layout-b.html) — live GitHub Pages URL: https://itssfariha-lab.github.io/is117-portfolio/layout-b.html
- **Responsive stylesheet:** [styles.css](styles.css)
- **Accessible résumé:** [resume.html](resume.html) · [source résumé](RESUME.md)
- **T-shirt project:** [VOID repository](https://github.com/itssfariha-lab/is117-brand-studio)
- **Group project:** [Morrow Beauty Studio website](https://cf344.github.io/is117-group-business/) · [group repository](https://github.com/cf344/is117-group-business)
- **Portfolio repository:** https://github.com/itssfariha-lab/is117-portfolio
- **Professional profiles:** [GitHub](https://github.com/itssfariha-lab) · [LinkedIn](https://www.linkedin.com/in/tasnim-fariha-238b56391/)

**How to publish:** GitHub repository → Settings → Pages → Build and deployment → Deploy from a branch → `main` / `/(root)` → Save. I confirmed both URLs load on December 3. Keep both versions deployed.

## Layouts and decision
**A — Intro-first:** Light navy/blue design, intro statement, project-card grid, About, résumé and profile navigation. Good for a friendly first impression, but project details appear after the hero.

**B — Project-first (preferred):** Dark portfolio with an immediate quick-link menu and a simple vertical list spelling out each role. This puts code and individual contribution details near the top, and seems faster to scan. My classmate also preferred B for its quick links; no timing was recorded. Both versions are built with static HTML and responsive CSS, consistent with the prior plan.

## Individual contribution and honest AI disclosure
I supplied the career direction, prior project history, role descriptions, and review criteria, and decided to use a simpler, readable HTML/CSS portfolio. ChatGPT assisted in drafting and implementing both layouts, semantic structure, styling, and this record. I personally tested the published pages and links as recorded below. Do not claim I independently hand-coded every element.

My T-shirt project is VOID Brand Studio, an artistic storefront concept. For Morrow Beauty Studio, the team README credits me (Member 3) with booking-flow research and documentation, the confirmation screen, request IDs and browser-based storage. Other teammates created the homepage/services and booking form. The group site's final peer checks may still be ongoing.

## Issue feedback: decision → change → remaining check
| Peer issue | Decision | Build response | Remaining evidence |
| --- | --- | --- | --- |
| [#1](https://github.com/itssfariha-lab/is117-portfolio/issues/1) | Accept | README rewritten for build stage | Reviewer retry |
| [#2](https://github.com/itssfariha-lab/is117-portfolio/issues/2) | Accept | Add planned Pages links and setup instructions | Passed — student test |
| [#3](https://github.com/itssfariha-lab/is117-portfolio/issues/3) | Partially accept | Add HTML résumé plus Print → Save as PDF option | Separately hosted PDF deferred |
| [#4](https://github.com/itssfariha-lab/is117-portfolio/issues/4) | Accept | Responsive widths, visible focus styles and reduced-motion CSS | Passed — student test; reviewer retry pending |
| [#5](https://github.com/itssfariha-lab/is117-portfolio/issues/5) | Accept | VOID's deliberate large typography and contrast influence A/B visual hierarchy | Ask reader whether hierarchy helps |
| [#6](https://github.com/itssfariha-lab/is117-portfolio/issues/6) | Accept | Each case states problem, my role, skills, source; status visible | Reader checks every card |
| [#7](https://github.com/itssfariha-lab/is117-portfolio/issues/7) | Accept | Clear HTML résumé destination and print option | Phone text readability passed; reviewer retry pending |

Issues remain open until their reviewers actually retry. Commits for initial build reference relevant issues; documentation and README commits reference #1 and #2.

## Check record — never confuse source inspection with usability tests
| Check | A | B | Status / method |
| --- | --- | --- | --- |
| Links to both projects | Included in HTML | Included in HTML | Student confirmed project repository links work |
| Identifies *my* group work | Card describes Member 3 | Entry says my part | Source inspection |
| Résumé access | Links to resume.html | Links to resume.html | Source inspection |
| GitHub + LinkedIn | Visible in intro | Visible in quick links | Student confirmed both profile links open |
| Mobile CSS | Grid stacks under 800px | Columns stack under 800px | Student phone test passed: readable text, no horizontal scrolling |
| Keyboard focus | :focus-visible styles | :focus-visible styles | Student laptop test passed: Tab moves between links, Enter opens selected link |
| GitHub Pages deployed | Passed | Passed | Student confirmed both websites load |
| Independent classmate task | Reviewed | Reviewed | Issue #8: projects, roles, résumé and repositories easy to locate; B preferred |

### Classmate test instructions (do not coach)
Ask one classmate to use Layout A, then Layout B, and independently locate: **(1)** VOID project, **(2)** Morrow Beauty Studio, **(3)** what Tas personally built for the group, **(4)** résumé, **(5)** real LinkedIn and GitHub profiles, **(6)** the T-shirt/group/portfolio code repositories. Request they open each link. Have them try both on phone, keyboard if available, and record any failures. Do not say the reviewer completed these tasks until they do.

**Fill in after actual review:**
- Reviewer name / date: [Issue #8](https://github.com/itssfariha-lab/is117-portfolio/issues/8), Dec 3, 2026; reviewer name not recorded here.
- Layout A time / difficulties: No timing reported; projects, roles, résumé and repositories easy to locate.
- Layout B time / difficulties: No timing reported; reviewer preferred quick links.
- Phone / keyboard results: student passed; classmate device-specific results not supplied
- Issue links and specific fixes: #8; direct profile navigation added to A
- Reviewer retry outcome: **Pending**

**Class participation:** Request a reviewer retry on any fixes and, if no response before deadline, document the request and contact Professor Williams.

## Private Canvas career reflection
Keep a personal reflection in Canvas, not this public repo. Suggested topics: what business analyst work appeals to you, skills from the two projects, one area to improve, and why you chose B. Write it in your own words.

## Rubric self-check (do not claim full marks)
- **Complete:** Both coded and live URLs confirmed by student.
- **Thoughtful:** Contrasting layouts and documented choice.
- **Checked:** Classmate review and student manual tests recorded; reviewer retry pending.
- **Understood:** Decision, ownership and AI assistance explained here.

## Independent peer review — December 3
[Issue #8](https://github.com/itssfariha-lab/is117-portfolio/issues/8) reports both layouts reviewed, résumé, GitHub, repositories and group website opened successfully; LinkedIn destination not independently verified. Reviewer preferred B for quick links. No timing or device-specific results supplied. Accept clearer profile placement in A (add navigation links); LinkedIn subsequently opened successfully in student test; defer live T-shirt link until verified and hosted PDF until ready (HTML print option exists). Request retry before closing. B remains preferred, now supported by reviewer feedback.

## Student manual test — December 3, 2026
Student-reported results for the published portfolio: all nine checks passed: both websites load; résumé opens; LinkedIn opens my profile; GitHub profile opens; project repository links work; phone text readable; no horizontal scrolling on phone; laptop Tab moves between links; Enter opens selected link. These are student-reported manual results, not independently repeated by AI. Reviewer retry remains pending.
