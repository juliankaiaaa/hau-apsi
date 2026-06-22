# Module 3 - How the projects are graded

These projects are open-ended: you choose your styling approach and UI library.
So your grade comes in two parts: **automated checks** that confirm the basics
work, and a **rubric** your instructor uses to judge the craft. The automated
part is the floor; the rubric is where a polished, thoughtful project pulls
ahead.

```mermaid
flowchart TD
    Sub["Your pushed repo"] --> Auto["Automated checks<br/>(objective baseline)"]
    Sub --> Rubric["Instructor rubric<br/>(design + code quality)"]
    Auto --> Score["Your grade"]
    Rubric --> Score
```

## Automated checks (the baseline)

Make sure all of these are true before you submit. You can check most of them
yourself by running `npm run build` and `npm test` locally.

| Check | What it means |
| --- | --- |
| **It builds** | `npm run build` finishes with no errors |
| **It runs** | the built app loads a page without crashing |
| **Real styling approach** | you used CSS Modules, Tailwind, styled-components, or a UI library, not just inline `style={{}}` everywhere |
| **Required behavior / structure** | the contract in your project brief works (Project 1: add / flip / delete flashcards; Project 2: the hero, About, Projects, and Contact landmarks exist) |
| **Responsive** | on a 375px-wide phone there is **no horizontal scrolling** |
| `student.json` | every field filled in |

Your repo also publishes **screenshots of your app at phone, tablet, and desktop
widths** on each push (linked from the Actions run). Use them to check your work
looks right at every size.

## The rubric (where the rest of the marks are)

Your instructor scores these from your running app, the screenshots, and your
code. This is what separates a project that merely passes from a great one.

| Dimension | What earns marks |
| --- | --- |
| **Visual design** | clear hierarchy, consistent spacing/color/type, whitespace, polish |
| **Responsiveness quality** | genuinely adapts across phone/tablet/desktop, not just "does not overflow" |
| **Consistency / design system** | one styling approach used well; reused components; a coherent look |
| **Accessibility** | semantic elements, labels, good contrast, keyboard-usable |
| **Code organization** | sensible components and folders ([`react-theory/07`](../react-theory/07-project-structure-and-organization.md)), no dead code |
| **Completeness / UX** | Project 1: the docs reader is usable and the flashcards are pleasant to study; Project 2: the portfolio feels finished |

## Roughly how it adds up

About **half** your grade is the automated baseline (it builds, runs, the
required behavior works, it is responsive, it uses a real styling approach) and
about **half** is the rubric (design, responsiveness quality, consistency,
accessibility, and code). Your instructor sets the exact weights.

> The automated checks guarantee a working app. The rubric rewards craft. Aim
> past the floor: build something you would be proud to link on a CV.
