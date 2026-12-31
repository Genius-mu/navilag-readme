<img src="./assets/hero.svg" width="100%" alt="NaviLag — All of UNILAG. One app. Find any place, pass your tests, never miss a class." />

<p align="center">
  <a href="https://navilag.vercel.app"><img src="https://img.shields.io/badge/Open_NaviLag-f2ff49?style=for-the-badge&logo=googlemaps&logoColor=171712&labelColor=f2ff49" alt="Open NaviLag" /></a>
  <img src="https://img.shields.io/badge/Free-121210?style=for-the-badge" alt="Free" />
  <img src="https://img.shields.io/badge/No_ads-121210?style=for-the-badge" alt="No ads" />
  <img src="https://img.shields.io/badge/150%2B_students-121210?style=for-the-badge" alt="150+ students" />
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=nextjs" width="34" title="Next.js 16" alt="Next.js" />
  <img src="https://skillicons.dev/icons?i=react" width="34" title="React 19" alt="React" />
  <img src="https://skillicons.dev/icons?i=ts" width="34" title="TypeScript" alt="TypeScript" />
  <img src="https://skillicons.dev/icons?i=tailwind" width="34" title="Tailwind CSS v4" alt="Tailwind CSS" />
  <img src="https://skillicons.dev/icons?i=supabase" width="34" title="Supabase" alt="Supabase" />
  <img src="https://skillicons.dev/icons?i=postgres" width="34" title="PostgreSQL" alt="PostgreSQL" />
  <img src="https://skillicons.dev/icons?i=vercel" width="34" title="Vercel" alt="Vercel" />
</p>

<img src="./assets/screenshots/home.jpg" width="100%" alt="NaviLag home page" />

## Why NaviLag

Every year, thousands of freshers arrive at UNILAG and hit the same three problems:

1. **They get lost.** Faculties, halls and lecture venues are spread across a big campus, and directions from strangers don't always agree.
2. **They can't find past questions.** PDFs are scattered across WhatsApp groups, often blurry, mislabelled or paid for.
3. **They miss classes.** Timetables change, venues are unfamiliar, and nothing reminds you.

NaviLag puts the answer to all three in one place.

<img src="./assets/divider.svg" width="100%" alt="" />

## Features

| | |
|---|---|
| 📍 **Campus map** | A 3D map of UNILAG with walking directions to halls, faculties, lecture venues, banks and food spots. |
| 📄 **Past questions** | Real tests and exams, organised by faculty, course and session, plus lecture notes from course reps. |
| 🗓️ **Timetable** | A countdown to your next class, directions to the venue, and a calendar feed for Google or Apple Calendar. |
| 🧭 **Freshers guide** | Everything for week one: the first places to find, a screening checklist and tips from older students. |
| 🏅 **Campus Explorer** | Check in at places, earn XP, keep a streak and unlock badges. |
| 💬 **Feedback** | An in-app assistant, powered by [SAIM](https://sales-agent-jet.vercel.app), for questions and bug reports. |

<table>
  <tr>
    <td width="50%"><img src="./assets/screenshots/past-questions.jpg" alt="Past questions" /></td>
    <td width="50%"><img src="./assets/screenshots/timetable.jpg" alt="Timetable" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/screenshots/course.jpg" alt="A course page with papers by session" /></td>
    <td width="50%"><img src="./assets/screenshots/freshers.jpg" alt="Freshers guide" /></td>
  </tr>
</table>

<img src="./assets/divider.svg" width="100%" alt="" />

## How it's built

```mermaid
flowchart LR
  U([Student]) --> A[Next.js 16 App Router<br/>React 19 · TypeScript]
  A --> M[MapLibre GL<br/>OpenFreeMap tiles]
  A --> R[FOSSGIS pedestrian routing]
  A --> S[(Supabase<br/>Postgres · Auth · Storage)]
  A --> C[iCalendar feed<br/>/api/timetable/:token]
  C --> G[Google / Apple Calendar]
```

- **Map:** MapLibre GL with free OpenFreeMap vector tiles, pedestrian routing with road and straight-line fallbacks, and Fuse.js fuzzy search for places.
- **Data and auth:** Supabase Postgres with row-level security, Google and email sign-in, and Storage for past-question PDFs.
- **Admin tools:** a review queue for uploaded papers, bulk uploads, and a pin-calibration mode where students can report misplaced map pins.
- **Calendar sync:** each user gets a private iCalendar feed with a reminder 30 minutes before class.

📓 Read the full **[engineering notes](./navilag-workthrough.md)**, including how we tracked down a Node.js DNS and IPv6 issue that broke database connections.

<img src="./assets/divider.svg" width="100%" alt="" />

## Roadmap

- [x] 3D campus map with walking directions
- [x] Past questions by faculty, course and session
- [x] Timetable with calendar sync
- [x] Freshers guide and lecture notes
- [ ] Uploader accounts for students who run tutorials
- [ ] Private tutorial rooms with shared PDFs and notes
- [ ] Past questions for every faculty

## Credits

Built by **[Mustapha Adegbite](https://github.com/Genius-mu)**, Physics student at UNILAG.<br/>
Backend and DNS debugging with **[Adekola Manasseh](https://github.com/mannietech15)**.

> The NaviLag source code is private. This repo is a public showcase.<br/>
> Spotted a wrong pin or a missing paper? Use the **Feedback** button in the app.

<p align="center"><a href="https://navilag.vercel.app"><b>navilag.vercel.app →</b></a></p>
