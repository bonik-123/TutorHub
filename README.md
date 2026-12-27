# TutorHub – Villanueva Campus

A complete React Native + Expo mobile application that helps **Villanueva Campus** students discover peer tutoring sessions, avoid schedule conflicts, reserve seats, manage bookings, and check in via GPS when arriving at the tutoring room.

## Problem Being Solved

Students often miss tutoring opportunities or accidentally double-book sessions because schedules, room assignments, and seat reservations are scattered across bulletin boards and chat threads. TutorHub centralizes discovery, booking, schedule conflict warnings, reminders, and location-verified attendance in one mobile app.

## Target Users

- **Villanueva Campus students** looking for peer tutoring across Computing, Mathematics, Science, Communications, and Business.
- **Tutors and campus coordinators** who benefit from structured bookings and GPS-verified room check-ins.

## Features (F1–F22)

- **Authentication & Session Persistence (F8, F16):** Supabase Email/Password registration, login, logout, validation, friendly error messages, and session restoration before entering the app.
- **Session Discovery & Filtering (F2, F3, F4, F9, F22):** `FlatList` with pull-to-refresh, `React.memo` `SessionCard`, search by subject/tutor (case-insensitive), category chips, Clear button, and **Nearest First** GPS distance sorting.
- **Booking & Conflict Checking (F6, F11, F21):** Validated booking modal (10-digit Student ID, topic ≥ 5 chars), duplicate-booking protection, confirmation alerts, and overlap detection (`A.start < B.end && A.end > B.start`).
- **GPS Room Check-In (F14):** Haversine distance check (`distanceM`) enforcing check-in within **200 meters** of the tutoring room, persisted in Supabase (`checked_in`).
- **Local Reminders (F15):** `Remind Me` button using `expo-notifications` with a 5-second test delay; tapping again cancels the scheduled reminder.
- **Profile Photo Persistence (F12, F13):** Gallery and Camera photo picking with square cropping, permission handling (including Open Settings when blocked), and AsyncStorage persistence via Zustand.
- **Security & Architecture (F1, F7, F10, F17):** Strict TypeScript (`@/` path alias), `Screen → Hook → Service → Supabase` separation, TanStack Query caching/invalidation, and Supabase Row Level Security (`user_id = auth.uid()`).
- **Resilience & Tests (F18, F19):** `ErrorBoundary` with Try Again, memoized callbacks/lists, and automated Jest + React Native Testing Library tests.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Expo (SDK 58) & React Native | Cross-platform mobile runtime and native modules |
| TypeScript (strict mode) | Static type safety with zero `any` |
| React Navigation 7 | Root Native Stack, Auth Stack, and Bottom Tabs |
| Zustand + AsyncStorage | Persisted client state (filters, photo URI, reminder IDs) |
| TanStack Query | Server state caching, loading/error states, mutations, invalidation |
| Supabase | Authentication, Postgres database, and Row Level Security |
| Expo Image Picker | Profile photo selection from Gallery or Camera |
| Expo Location | Foreground GPS coordinates for check-in & Nearest First sort |
| Expo Notifications | Local tutoring session reminders |
| Jest & React Native Testing Library | Unit, component, and screen tests |
| EAS Build | Cloud Android APK generation |

## Folder Structure

```text
TutorHub/
├── App.tsx
├── app.json
├── eas.json
├── tsconfig.json
├── .env.example
├── .gitignore
├── assets/
│   ├── icon.png
│   ├── adaptive-icon.png
│   └── splash-icon.png
├── supabase/
│   └── schema.sql
└── src/
    ├── components/
    │   ├── SessionCard.tsx
    │   ├── FormField.tsx
    │   ├── StatusView.tsx
    │   └── ErrorBoundary.tsx
    ├── context/
    │   └── AuthContext.tsx
    ├── hooks/
    │   ├── useSessions.ts
    │   ├── useBookings.ts
    │   └── useBookSession.ts
    ├── navigation/
    │   ├── RootNavigator.tsx
    │   ├── AuthStack.tsx
    │   ├── AppTabs.tsx
    │   └── types.ts
    ├── screens/
    │   ├── SplashScreen.tsx
    │   ├── LoginScreen.tsx
    │   ├── RegisterScreen.tsx
    │   ├── SessionsScreen.tsx
    │   ├── SessionDetailsScreen.tsx
    │   ├── BookSessionScreen.tsx
    │   ├── MyBookingsScreen.tsx
    │   └── ProfileScreen.tsx
    ├── services/
    │   ├── supabase.ts
    │   ├── authApi.ts
    │   ├── sessionsApi.ts
    │   ├── bookingsApi.ts
    │   └── device.ts
    ├── store/
    │   ├── useFilterStore.ts
    │   └── useProfileStore.ts
    ├── types/
    │   └── tutoring.ts
    ├── utils/
    │   ├── distance.ts
    │   ├── filterSessions.ts
    │   ├── hasConflict.ts
    │   └── theme.ts
    └── __tests__/
        ├── unit/
        ├── components/
        └── screens/
```

## Navigation Flow & Typed Parameters

- **Restoring State:** `RootNavigator` displays `SplashScreen` until Supabase auth and both persisted Zustand stores finish hydrating.
- **Signed Out (`AuthStack`):** `Login` ↔ `Register`.
- **Signed In (`RootStack` → `MainTabs`):**
  - `Sessions` tab (browsing, filtering, Nearest First sorting)
  - `MyBookings` tab (badge shows booking count; hidden when count is `0`)
  - `Profile` tab (photo picker, stats, sign out)
- **Detail & Modal Screens:**
  - `SessionDetails` receives `{ sessionId: number }` and dynamically sets its header title to the session's `subject`.
  - `BookSession` (modal presentation) receives `{ sessionId: number }`.
  - Passing only `sessionId` keeps navigation params lightweight, serializable, and prevents stale objects from drifting out of sync with TanStack Query cache.

## State Management

- **Auth Context (`AuthContext.tsx`):** Tracks Supabase `session`, `loading`, and configuration status. `useAuth()` throws a clear error if used outside `AuthProvider`.
- **Client State (`Zustand` + `AsyncStorage`):**
  - `useFilterStore` (`tutorhub-filters-v1`): `searchQuery`, `selectedCategory`, `sortOrder`
  - `useProfileStore` (`tutorhub-profile-v1`): `photoUri`, scheduled notification `reminders`
  - Screens always subscribe via individual selectors to avoid unnecessary re-renders.
- **Server State (`TanStack Query`):**
  - `['sessions']` and `['sessions', sessionId]` (`staleTime: 5 min`)
  - `['bookings']` (`staleTime: 1 min`), automatically invalidated after booking, cancellation, or GPS check-in.

## Conflict-Checking Rule (F21)

Implemented in `src/utils/hasConflict.ts`:

```ts
candidateStart < bookedEnd && candidateEnd > bookedStart
```

Two sessions conflict **only** when they fall on the same day and their intervals overlap. Touching boundary times (e.g., `09:00–10:30` and `10:30–12:00`) do **not** conflict. Conflicting unbooked sessions show a **Conflict** badge on the Sessions list, display a warning naming the overlapping session, and switch the action button to **Book Anyway**.

## Original Enhancement: Nearest First Sorting (F22)

On the Sessions screen, tapping **Nearest First** requests foreground location permission, calculates each tutoring room's Haversine distance with `distanceM()`, sorts sessions from closest to farthest, and displays a distance pill (`146 m`, `1.25 km`, etc.) directly on every `SessionCard`. Tapping it again returns to the default order.

## Supabase Setup & Environment Configuration

1. Create a new project at https://supabase.com.
2. Open **SQL Editor** in your Supabase dashboard, paste the contents of `supabase/schema.sql`, and click **Run**.
   - This creates `public.sessions`, `public.bookings`, unique constraint `(user_id, session_id)`, indexes, Row Level Security (RLS) policies (`SELECT`, `INSERT`, `UPDATE`, `DELETE` all restricted to `user_id = auth.uid()`), and seeds the 8 starter tutoring sessions.
3. In Supabase **Project Settings → API**, copy your:
   - **Project URL**
   - **anon public key** (NEVER use the `service_role` key in the mobile app)
4. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
5. Fill in `.env`:
   ```env
   EXPO_PUBLIC_SUPABASE_URL=https://your-project-ref.supabase.co
   EXPO_PUBLIC_SUPABASE_ANON_KEY=your-public-anon-key
   ```

### Testing RLS With Two Separate Accounts

1. Register **Account A** (e.g., `student.a@tutorhub.test`) in the app and book *Data Structures*.
2. Sign out from Account A.
3. Register and sign in as **Account B** (e.g., `student.b@tutorhub.test`).
4. Open **My Bookings** — Account B will **not** see Account A's booking because Postgres RLS enforces `user_id = auth.uid()`.
5. Book *Calculus 1* as Account B and verify in Supabase SQL Editor (`SELECT * FROM public.bookings`) that both rows exist with different `user_id` values.

## Installation & Running Locally

```bash
npm install
npx expo start
```

- Press `a` for Android emulator or scan the QR code with **Expo Go** on your Android phone.
- Note: Native capabilities like remote push notifications or custom package names are best tested in a development build or preview APK.

## Running Checks & Tests

```bash
npx tsc --noEmit
npm test
```

## Android APK Build (EAS Build)

Before building, replace the placeholder package name in `app.json`:

```json
"android": {
  "package": "com.yourlastname.tutorhub"
}
```

Then run:

```bash
npm install -g eas-cli
eas login
eas build:configure
eas build --platform android --profile preview
```

Once the cloud build finishes, EAS provides a download link and QR code. Download the `.apk` on your Android device, allow installing from unknown sources if prompted, and install TutorHub.

> **Build Status:** No APK has been built yet because EAS credentials/account login have not been run in this environment.

## Demo Account Setup

Create two test accounts directly inside the Register screen once Supabase is connected (or disable *Confirm email* in Supabase **Authentication → Providers → Email** for faster classroom demos):

- `student.a@tutorhub.test` / `Password123!`
- `student.b@tutorhub.test` / `Password123!`

## Screenshots

Replace the placeholders below with real device captures after running the app:

| Screen | Placeholder | Instructions |
| --- | --- | --- |
| Login | `docs/screenshots/login.png` | Capture signed-out Login screen |
| Sessions List | `docs/screenshots/sessions.png` | Capture Sessions screen with filter chips & Nearest First |
| Session Details | `docs/screenshots/details.png` | Capture booked session with GPS Check-In & Remind Me |
| My Bookings / Profile | `docs/screenshots/profile.png` | Capture Profile screen with picked avatar & stats |

## Debugging Story Template

*(Template — replace with an actual issue you encounter during development or device testing.)*

1. **Reproduce:** Describe the exact steps, inputs, and screen that trigger the bug.
2. **Locate:** Identify the file, hook, or service function where the unexpected behavior originates.
3. **Explain:** Summarize the root cause clearly (e.g., stale cache key, missing permission guard, time boundary comparison).
4. **Fix:** Describe the change made and the test/verification run afterward.

## Known Limitations

- Supabase project credentials (`.env`) must be supplied by the developer before live authentication and bookings work.
- GPS check-in accuracy depends on real device GPS hardware (indoor rooms may drift by 10–30 m).
- Reminder notifications use a 5-second delay for easy demo testing rather than computing the next calendar occurrence of the session's weekday/time.
- Android package name in `app.json` uses the placeholder `com.yourlastname.tutorhub` and should be updated before running `eas build`.
