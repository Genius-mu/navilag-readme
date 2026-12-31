# NaviLag: Engineering Notes

How NaviLag is put together, plus the DNS issue we debugged along the way.
Written by Mustapha Adegbite, with backend and debugging work alongside [Adekola Manasseh](https://github.com/mannietech15).

← [Back to the overview](./README.md)

---

## 🏗️ 1. Architecture

NaviLag is a full-stack campus navigation and student utility platform.

- **Frontend:** Next.js (App Router), React 19, TypeScript, Tailwind CSS, Framer Motion.
- **Backend:** Next.js Route Handlers running on Node.js.
- **Database and auth:** Supabase (PostgreSQL), with cookie-based sessions via `@supabase/ssr`.
- **Maps:** map tiles with live GPS route tracking (`useRouteTracking`, `routeGeometry`).

---

## 🛠️ 2. What was built

### A. Authentication
- Sign in, sign up, password reset and Google OAuth (`GoogleButton.tsx`).
- Server-side rendering kept in sync with auth through `@supabase/ssr` clients (`server.ts`, `client.ts`).
- One OAuth callback handler at `/app/auth/callback/route.ts`.

### B. Timetable and calendar
- Timetable hooks (`useTimetable.ts`) and a week view (`WeekView.tsx`).
- An iCalendar (ICS) feed at `/app/api/timetable/[token]/route.ts` that syncs with Google and Apple Calendar.

### C. Past questions and admin
- Past questions organised by faculty, department and course code.
- An admin tool (`CourseManager.tsx`) with a moderation queue, bulk uploads and file previews.

### D. Campus navigation
- An interactive campus map with custom tile layers.
- Live route calculation and on-screen position tracking (`routeGeometry.ts`).

---

## 🌐 3. Debugging: DNS and database connections

### The problem
When Node.js connects to a database host, it resolves the hostname through the operating system using the built-in `dns` module.

- **Errors:** `ENOTFOUND` or `ECONNREFUSED` appear when Node can't turn the hostname into a usable address, or tries an address the network can't reach.
- **IPv6 before IPv4:** Node 17 and later can try IPv6 (`AAAA` records) before IPv4 (`A` records). On a network or driver that only works over IPv4, the IPv6 attempt hangs before falling back, which causes slow connections or timeouts.

### Diagnosing it
We checked the lookup order and forced an IPv4 lookup to confirm the host resolved:

```typescript
import dns from 'node:dns';

// Which address family does Node try first?
console.log('DNS lookup order:', dns.getDefaultResultOrder());

// Explicit IPv4 lookup
dns.lookup('<project-ref>.supabase.co', { family: 4 }, (err, address, family) => {
  if (err) {
    console.error('DNS resolution failed:', err.code);
  } else {
    console.log(`Resolved IPv4 address: ${address} (IPv${family})`);
  }
});
```

### The fix
Tell Node to prefer IPv4 when resolving hostnames, either in code before any connection is made:

```typescript
import dns from 'node:dns';
dns.setDefaultResultOrder('ipv4first');
```

or for the whole process:

```bash
NODE_OPTIONS=--dns-result-order=ipv4first npm run dev
```

### What we learned
- An error like `ECONNREFUSED` doesn't always mean the server is down. Check what address the hostname actually resolved to.
- Network setup varies, especially on mobile data, so don't assume IPv6 works everywhere.
