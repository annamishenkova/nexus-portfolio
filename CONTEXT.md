# Nexus Portfolio — Project Context

## Mission
A sleek, modern, dark-themed professional portfolio for **Anna Mishenkova**, showcasing game design, development, and QA expertise with interactive project grids and live GitHub activity.

## Owner
- **GitHub:** [@annamishenkova](https://github.com/annamishenkova)
- **Location:** Finland
- **Role:** Game Technology student (Kajaani UAS), Unity developer, aspiring technical producer.

## Tech Stack
- **Frontend:** React + Tailwind CSS + Vite (single-page scroll layout, hash navigation).
- **Icons:** lucide-react.
- **Backend:** Base44 BaaS — entities, backend functions, OAuth connectors.
- **GitHub integration:** Shared OAuth connector (`public_repo`, `read:user`) feeding a backend function that returns the user profile, featured repositories, and recent public activity.

## Structure
```
index.html              # Vite entry / page metadata
src/
  App.jsx               # Router + auth scaffold
  pages/Home.jsx        # Composes all sections
  components/
    Layout.jsx          # Shell: Navbar + Outlet + Footer
    Navbar.jsx          # Sticky nav with hash links
    Footer.jsx
    sections/
      Hero.jsx          # Headline, CTAs, stats
      About.jsx         # Bio + 4 service pillars
      Projects.jsx      # Project grid (featured + standard)
      Experience.jsx    # Timeline (work / edu / hackathons / volunteering)
      GitHubActivity.jsx# Live GitHub profile, featured repos, activity feed
      Contact.jsx       # Contact info + inquiry form
base44/
  functions/
    githubActivity/entry.ts   # Fetches GitHub user, repos, events via connector
  connectors/github.jsonc
```

## Sections
1. **Hero** — status badge, gradient headline, intro, CTAs, stats (3+ years, 10+ projects, 4 events, FI).
2. **About** — narrative bio + four pillars: Game Design, Development, QA, Marketing.
3. **Projects** — selected work cards with tags and external links (StudySync featured).
4. **Experience** — timeline of work, education, hackathons, and volunteering.
5. **GitHub Activity** — live profile card, featured repositories (top by stars), recent public events. Refreshable.
6. **Contact** — email, LinkedIn, GitHub, location + inquiry form.

## Featured Projects
- StudySync — AI study planner (React, Tailwind, OpenAI, Node.js)
- RPG — turn-based strategy prototype (Unity, C#)
- DevDash — dev toolkit (React, Tailwind, Vite)
- Blahavn — pixel-art level editor (React, Canvas, TypeScript)
- QuestForge — dialogue/quest scripting tool (React, TypeScript, Zustand)
- TileStream — procedural tile-map generator (JavaScript, Canvas)
- Lumen UI Kit — game-style component library (React, Tailwind, Framer Motion)

## Notes
- The static `index.html` in this repo is a self-contained snapshot of the portfolio for GitHub Pages; the live app is a React SPA built on Base44.
- GitHub data is read-only and public; the connector uses the builder's shared account.
