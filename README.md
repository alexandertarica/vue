# Vue

**A live design session where homeowners build their yard with the designer.** Vue puts a landscape design on the walls around the client and lets them change it in the room. The goal is for the price to move as they decide.

**[vue-gardens.vercel.app](https://vue-gardens.vercel.app)** · [case study](https://alexandertarica.com/work/vue) · started as an entrepreneurship course project, 2026 · with Natalie Elliott-Cisneros

![Two Vue prototypes: a tabletop version using a laptop and iPad, and a wall-scale projected version](images/prototypes.jpg)

> This is a project overview. The source is private.

## The problem

Homeowners commit six figures to a yard they can't picture. They see a 2D plan and a few renders, and the cost of each change arrives later, so decisions stall and the result can disappoint.

## What we heard

We interviewed 9 homeowners and 4 residential landscape designers and architects about their last real projects, without pitching the idea, then grouped the findings with the K-J method.

- **7 of 9** homeowners hit a real gap between what they pictured and what got built
- **All 4** designers and architects recognized the problem
- **6 of 9** found their firm through someone they knew, so an unhappy client can cost a referral too
- **The top need was participation.** People want to see, compare and revise before they commit

That changed the goal. We set out to help firms close more jobs, and added client satisfaction.

## What works today

| | |
|---|---|
| **Built** | An Unreal Engine backyard, shown across two screens as one continuous view |
| **Built** | Changes made from a phone, by text or voice |
| **Built** | A tabletop version and a projected, wall-scale version |
| **Built** | A web app, live at vue-gardens.vercel.app: a designer shares private links, two decision-makers answer five design questions as a 3D yard changes, and a report shows where they agree and disagree |
| **Today** | About 90 seconds per change |
| **Target** | Under 10 seconds per change |
| **Next** | Wraparound at life scale, real supplier materials, and testing live pricing |

![Hand sketch of the planned Vue room, illustrative](images/concept.jpg)

*Room sketch, illustrative. The wraparound room isn't built yet.*

## How it's built

- **Web app:** Next.js, React and React Three Fiber, with a Postgres database on Supabase
- **Claude summaries:** Claude (Sonnet) writes each designer's client-feedback summary, with guardrails so it never invents votes or comments
- **AI renders:** FLUX Kontext on fal.ai renders an image view of the live 3D scene, about 10¢ and 33 seconds per image
- **Cost control:** AI spend capped at $3 a day, with per-visitor and per-project limits
- **Testing:** 14 automated test suites and 15 screenshot scripts across desktop and mobile
- **Unreal prototype:** Claude controls the live Unreal Engine editor through an MCP server

## What we still need to prove

1. Will designers who are set in their process run a session, then book a second?
2. How close can a live ballpark get to the firm's real quote? Our target is within 15%.
3. Will clients come to a separate space, or does Vue need to go to them?

## My role

Founder and project lead. I built the prototypes with a team of AI coding agents that plan, build and review the code. Natalie and I worked on the research and concept together.

---
© 2026 Alexander Tarica and Natalie Elliott-Cisneros. All rights reserved.
