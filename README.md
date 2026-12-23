# Vue

**A private link where every choice changes the client's yard in 3D.** Landscape designers send Vue to a household. They try the options in place, vote and leave notes, and the designer gets a report on where everyone agrees and where they don't.

**[vue.alexandertarica.com](https://vue.alexandertarica.com)** · [case study](https://alexandertarica.com/projects/vue) · senior project at Cal Poly, July 2026 to present · with Natalie Elliott-Cisneros

> This is a project overview. Vue is a live prototype with demo data, and the source is private.

## The problem

People sign off on a yard they can't picture. They see a plan and a few renders, then the household goes home and tries to agree on stone, planting and lighting without the designer there.

## How it works

1. The designer uploads the 3D model they already have and marks what the client can change.
2. The household opens a private link and flips the options in place.
3. Everyone votes and drops pins. One person signs off.
4. The designer gets a report on where they agree and where they clash.

## What changed our minds

Vue started as a projector room: a landscape design on the walls around the client, changed live.

![Two early Vue prototypes: a tabletop version using a laptop and iPad, and a wall-scale projected version](images/prototypes.jpg)

*The early prototypes. Each change took about 90 seconds, and it needed a venue.*

We ran 14 interviews with homeowners, designers and design-build firms. I ran 10 of them, 6 on my own. Households told us they decide later, at home. So we dropped the room and built a link. The first version went live December 2, 2026.

## How it's built

- **Web app:** Next.js, React and React Three Fiber, with a Postgres database on Supabase
- **Feedback summaries:** Claude writes each designer's summary, with guardrails so it never invents votes or comments
- **AI renders:** a photo-style view of the live 3D scene, about 30¢ and 20 seconds each. I compared 4 image models across 3 gardens to find the approach that kept the design accurate.
- **Cost control:** AI spend capped at $3 a day, with per-visitor and per-project limits
- **Testing:** 14 automated test suites, 15 screenshot scripts across desktop and mobile, and a 19-item usability audit

AI agents wrote the code. I gave them written briefs with a "done when" test and had separate agents review the work.

## What we still need to prove

1. **Will firms pay for it?** Only 3 of our 14 interviews were with firms, so that's still open.
2. **Will designers who are set in their process use it twice?** Trying it once isn't the test.

## Who did what

- **Alexander Tarica**, Product & Technical Lead: product direction, the prototypes, brand voice
- **Natalie Elliott-Cisneros**: organization, outreach and data
- **Both of us:** interviews, decisions and presenting

---
© 2026 Alexander Tarica and Natalie Elliott-Cisneros. All rights reserved.
