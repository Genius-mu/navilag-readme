# NaviLag: Technical Implementation & Debugging Overview

This document provides a detailed breakdown of the architecture, backend development, database integrations, and the DNS diagnostics performed during debugging for the NaviLag platform.

---

## 🏗️ 1. Overall System Architecture

NaviLag is built as a full-stack campus navigation and student utility platform using modern web technologies:

*   **Framework & Frontend:** Next.js (App Router), React 19, TypeScript, Tailwind CSS, Framer Motion.
*   **Backend Runtime:** Node.js server environment utilizing Next.js API Route Handlers.
*   **Database & Authentication:** Supabase (PostgreSQL engine) managed via `@supabase/ssr` and custom Node API endpoints.
*   **Map & Spatial System:** Leaflet / OpenStreetMap / CARTO tile services with real-time GPS tracking hooks (`useRouteTracking`, `routeGeometry`).

---

## 🛠️ 2. Summary of Implementations

### A. Authentication & User Management
*   Built complete authentication flows: Sign In, Sign Up, Password Reset, and Google OAuth using custom components (`GoogleButton.tsx`).
*   Implemented cookie-based SSR authentication sync using `@supabase/ssr` (`server.ts` & `client.ts`).
*   Standardized the OAuth callback handler at `/app/auth/callback/route.ts`.

### B. Timetable & Calendar Integration
*   Created dynamic timetable generator hooks (`useTimetable.ts`) and UI views (`WeekView.tsx`).
*   Developed a standard iCalendar/ICS export endpoint at `/app/api/timetable/[token]/route.ts` to allow synchronization with external apps (Apple Calendar, Google Calendar).

### C. Past Year Questions (PYQ) & Admin Portal
*   Developed a robust PYQ indexing system organized by Faculty, Department, and Course Code.
*   Built an admin management system (`CourseManager.tsx`) featuring queue moderation, bulk uploads, and preview modal handling.

### D. Campus Navigation & Tracking HUD
*   Integrated interactive campus mapping with custom tile layers.
*   Added live route calculation, route geometry utilities (`routeGeometry.ts`), and HUD position tracking.

---

## 🌐 3. Deep-Dive: DNS & Database Connection Debugging

During database and backend connection troubleshooting (particularly with Supabase and local instances), DNS resolution issues frequently occur. Here is a breakdown of why this happens and how it was resolved.

### ❓ The Problem: DNS Resolution & Network Latency
When a Node.js backend attempts to connect to a database host, it uses the OS's DNS resolution API via the native `dns` module.
*   **Errors:** `ENOTFOUND` or `ECONNREFUSED` occur when Node cannot map a domain string to a valid IP address or tries to connect to an unreachable network address family.
*   **The IPv6 vs. IPv4 Issue:** Modern Node.js versions (v17+) attempt IPv6 (`AAAA` records) resolution before IPv4 (`A` records). If the local environment or DB driver only listens on IPv4 (`127.0.0.1`), Node's initial IPv6 lookup (`::1`) times out before failing over, leading to connection latency or timeout errors.

### 🔍 How DNS Tools Were Used to Resolve This

#### 1. Diagnosing Host Resolution
We used Node's built-in `dns` module to verify host resolution explicitly:

```typescript
import dns from 'node:dns';

// Check default result order
console.log('DNS Lookup Order:', dns.getDefaultResultOrder());

// Perform explicit IPv4 lookup verification
dns.lookup('ebbflbnnozabqxuqocie.supabase.co', { family: 4 }, (err, address, family) => {
  if (err) {
    console.error('DNS Resolution Failed:', err.code);
  } else {
    console.log(`Resolved IPv4 Address: ${address} (Family: IPv${family})`);
  }
});
