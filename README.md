# TutorHub – Villanueva Campus

A React Native mobile application built with Expo and TypeScript that helps Villanueva Campus students discover peer tutoring sessions, reserve seats, manage bookings, avoid schedule conflicts, and verify attendance through GPS-based check-in.

## Problem Being Solved

Students often miss tutoring opportunities or accidentally double-book sessions because schedules, room assignments, and seat reservations are scattered across bulletin boards and chat groups.

TutorHub provides a centralized platform for discovering tutoring sessions, checking availability, making reservations, receiving reminders, and managing tutoring schedules.

## Target Users

- **Students:** Discover and book peer tutoring sessions in Computing, Mathematics, Science, Communications, and Business.
- **Tutors:** Organize tutoring schedules and manage student reservations.
- **Campus Coordinators:** Monitor tutoring activities and support organized session management.

## Features (F1–F22)

### 1. Authentication and Account Management
- Supabase email/password registration and login.
- Logout functionality.
- Input validation and friendly error messages.
- Automatic authentication session restoration.
- Protected application navigation.

### 2. Session Discovery and Filtering
- Display tutoring sessions using React Native FlatList.
- Search by subject or tutor.
- Filter sessions by category.
- Clear search and category filters.
- Pull-to-refresh functionality.
- Nearest First sorting using the device's GPS location.
- Memoized SessionCard components.

### 3. Booking Management
- Book available tutoring sessions.
- Student ID validation requiring exactly 10 digits.
- Topic validation requiring at least 5 characters.
- Duplicate booking protection.
- Booking confirmation.
- View personal reservations.
- Cancel existing bookings.

### 4. Schedule Conflict Detection
- Detect overlapping tutoring schedules.
- Display conflict warnings before booking.
- Identify conflicting sessions.
- Allow students to proceed using the Book Anyway option.
- Treat sessions with touching start and end times as non-conflicting.

Conflict detection uses:

```ts
candidateStart < bookedEnd &&
candidateEnd > bookedStart
```

Two sessions conflict only when they occur on the same day and their time intervals overlap.

### 5. GPS Room Check-In
- Request foreground location permission.
- Calculate the distance between the student and tutoring room.
- Use the Haversine distance calculation.
- Allow check-in only within 200 meters of the tutoring room.
- Save check-in status in Supabase.

### 6. Local Notifications and Reminders
- Schedule local tutoring session reminders.
- Cancel previously scheduled reminders.
- Use a 5-second delay for demonstration and testing purposes.

**Note:** Remote push notifications require a development build and are not fully supported in Expo Go on Android.

### 7. Profile Management
- Select profile photos from the device gallery.
- Capture profile photos using the camera.
- Handle camera and gallery permissions.
- Persist profile photo information using AsyncStorage.
- Display profile information and booking statistics.

### 8. Application Architecture and Security
- Strict TypeScript configuration.
- Screen → Hook → Service → Supabase architecture.
- Zustand for client-side state management.
- TanStack Query for server-side data management.
- Supabase authentication and PostgreSQL database.
- Row Level Security (RLS) policies.
- ErrorBoundary for application error handling.
- Optimized rendering using React.memo, useCallback, and useMemo.

### 9. Automated Testing
- Unit tests for session filtering.
- Unit tests for distance calculations.
- Unit tests for schedule conflict detection.
- Component tests for SessionCard.
- Screen tests using React Native Testing Library.

## Technology Stack

| Technology | Purpose |
|---|---|
| Expo SDK 58 | Mobile application development |
| React Native | Cross-platform mobile interface |
| TypeScript | Static typing and code reliability |
| React Navigation 7 | Application navigation |
| Zustand | Client-side state management |
| AsyncStorage | Persistent local storage |
| TanStack Query | Server data fetching and caching |
| Supabase | Authentication and PostgreSQL database |
| Expo Image Picker | Camera and gallery integration |
| Expo Location | GPS location and distance calculations |
| Expo Notifications | Local notifications |
| Jest | Automated testing |
| React Native Testing Library | Component and screen testing |
| EAS Build | Android application builds |

## Project Folder Structure

```text
TutorHub/
├── App.tsx
├── app.json
├── eas.json
├── tsconfig.json
├── package.json
├── .env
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

## Navigation Flow

### Authentication Flow

When the application starts, RootNavigator checks the authentication session and persisted application state.

- SplashScreen: Displays while authentication and persisted state are restored.
- Login: Allows existing users to sign in.
- Register: Allows new users to create an account.

### Main Application Navigation

After successful authentication, users can access three main tabs:

1. **Sessions:** Browse, search, filter, and discover tutoring sessions.
2. **My Bookings:** View and manage personal tutoring reservations.
3. **Profile:** Manage profile information, profile photo, and account settings.

### Additional Screens

- **SessionDetails:** Displays complete tutoring session information.
- **BookSession:** Opens the booking form for the selected session.

Navigation uses typed parameters. SessionDetails and BookSession receive the session ID rather than passing entire session objects.

## State Management

### Authentication State
AuthContext manages:
- Current Supabase authentication session.
- Authentication loading state.
- Configuration status.
- Authentication state changes.

### Client-Side State

Zustand and AsyncStorage manage persistent application state.

- `tutorhub-filters-v1`: Stores search query, selected category, and sorting preferences.
- `tutorhub-profile-v1`: Stores profile photo URI and reminder information.

### Server-Side State

TanStack Query manages data retrieved from Supabase.

- `['sessions']`: Tutoring session records.
- `['sessions', sessionId]`: Individual tutoring session details.
- `['bookings']`: Authenticated user's bookings.

Queries are invalidated after relevant booking, cancellation, and check-in operations.

## Supabase Database and Security

TutorHub uses Supabase PostgreSQL for storing tutoring sessions and student bookings.

### Database Tables

**sessions**
- Stores tutoring subjects and session information.
- Includes tutor, category, description, schedule, room, location, and available seats.

**bookings**
- Stores student tutoring reservations.
- Associates each booking with a user and tutoring session.
- Stores booking and check-in information.

### Row Level Security

Row Level Security protects student booking information.

The application uses policies based on:

```sql
auth.uid() = user_id
```

This ensures authenticated users can only access and manage their own booking records.

### Required Database Permissions

In addition to RLS policies, PostgreSQL table privileges must be granted to the authenticated role.

The following SQL statements are required:

```sql
GRANT USAGE ON SCHEMA public TO authenticated;

GRANT SELECT
ON TABLE public.sessions
TO authenticated;

GRANT SELECT, INSERT, UPDATE, DELETE
ON TABLE public.bookings
TO authenticated;

GRANT USAGE, SELECT
ON SEQUENCE public.bookings_id_seq
TO authenticated;
```

These permissions allow authenticated users to perform the required database operations while keeping RLS enforcement enabled.

**Important:** Grant privileges do not replace RLS policies. Both must be configured correctly.

## Supabase Setup and Environment Configuration

1. Create a Supabase project at https://supabase.com.
2. Open the project's SQL Editor.
3. Execute the complete `supabase/schema.sql` file.
4. Execute the required database GRANT statements above if they are not already included in the schema.
5. Open Project Settings → API.
6. Copy the Project URL and anon public key (or the appropriate publishable key).
7. Create a `.env` file in the project root.
8. Configure the environment variables:

```env
EXPO_PUBLIC_SUPABASE_URL=https://your-project-ref.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-public-anon-key
```

9. Save the file and restart Expo.

```powershell
npx expo start -c
```

**Security reminders:**
- Never upload `.env` to GitHub.
- Never expose the Supabase service role key.
- Keep `.env.example` as a template without real credentials.
- Keep RLS enabled on protected database tables.

## Installation and Running Locally

Make sure Node.js and npm are installed.

Open the project folder in VS Code and run:

```powershell
npm install
```

Start the Expo development server:

```powershell
npx expo start
```

To clear the development cache:

```powershell
npx expo start -c
```

Open Expo Go on an Android device and scan the QR code.

## Running TypeScript Checks and Tests

Run the TypeScript compiler:

```powershell
npx tsc --noEmit
```

Run the automated test suite:

```powershell
npm test -- --watchAll=false
```

The previously reported verification results were:

- TypeScript: 0 errors.
- Jest: 5 test suites passed.
- Automated tests: 13 passed.

Run the commands again after making further code changes.

## Testing the Application

The following functions should be tested before submission:

1. Register a new student account.
2. Log in using the registered account.
3. Browse tutoring sessions.
4. Search for a subject or tutor.
5. Filter sessions by category.
6. View tutoring session details.
7. Book a tutoring session.
8. View the reservation in My Bookings.
9. Test schedule conflict detection.
10. Cancel an existing booking.
11. Upload a profile photo.
12. Test camera permissions.
13. Test GPS room check-in.
14. Schedule and cancel local reminders.
15. Log out and log back in.

### Testing RLS with Two Accounts

1. Register Account A.
2. Book a tutoring session.
3. Sign out.
4. Register Account B.
5. Open My Bookings.
6. Verify that Account B cannot see Account A's booking.
7. Book another session using Account B.
8. Verify that both accounts have separate booking records in Supabase.

## Android APK Build Using EAS

Before building, replace the placeholder Android package name in `app.json`.

Example:

```json
"android": {
  "package": "com.yourlastname.tutorhub"
}
```

Use a unique package identifier and keep it consistent for future builds.

Install EAS CLI:

```powershell
npm install -g eas-cli
```

Log in to your Expo account:

```powershell
eas login
```

Configure EAS Build:

```powershell
eas build:configure
```

Generate the Android APK using the preview profile:

```powershell
eas build --platform android --profile preview
```

After the build completes, download the APK from the EAS build page and install it on an Android device.

**Build Status:** An APK still needs to be generated and verified before submission.

## Demo Account Setup

Create demonstration accounts through the Register screen.

Suggested test accounts:

| Account | Email | Password |
|---|---|---|
| Account A | student.a@tutorhub.test | Password123! |
| Account B | student.b@tutorhub.test | Password123! |

These are example credentials. Register the accounts yourself before using them during the demonstration.

For faster classroom demonstrations, email confirmation can be configured through Supabase Authentication → Providers → Email, subject to your project's security requirements.

## Screenshots

Add actual screenshots captured from the running application.

Recommended structure:

```text
docs/
└── screenshots/
    ├── login.png
    ├── register.png
    ├── sessions.png
    ├── session-details.png
    ├── booking.png
    ├── my-bookings.png
    └── profile.png
```

Recommended screenshots:

| Screen | What to Capture |
|---|---|
| Login | Application login screen |
| Register | Student registration form |
| Sessions | Tutoring sessions and category filters |
| Session Details | Complete session information |
| Booking | Booking form and validation |
| My Bookings | Student reservations |
| Profile | Profile photo and account information |

Replace this section with the actual screenshots before submission.

## Debugging Story

### Issue: Sessions and My Bookings Failed to Load

**Problem:**

The application successfully authenticated users, but the Sessions screen displayed:

`Could not load tutoring sessions. Please try again.`

**Investigation:**

The Supabase project URL and public API key were correctly configured. The database tables existed, and the application could successfully authenticate users.

Further investigation revealed that the PostgreSQL table-level privileges required by the authenticated role were missing.

Although RLS policies existed, the database still needed explicit GRANT permissions before authenticated queries could access the tables.

**Solution:**

The following privileges were granted:

- USAGE on the public schema.
- SELECT on the sessions table.
- SELECT, INSERT, UPDATE, and DELETE on the bookings table.
- USAGE and SELECT on the booking ID sequence.

RLS remained enabled to protect student booking records.

**Verification:**

After applying the SQL changes and restarting the application, the Sessions and My Bookings screens loaded successfully. Booking creation, conflict detection, and cancellation were also tested successfully.

## Known Limitations

- Developers must configure their own Supabase project credentials before running the application.
- GPS accuracy depends on the device's location hardware and environmental conditions.
- Indoor GPS readings may vary.
- Local reminders use a 5-second demonstration delay rather than automatically scheduling notifications based on the next actual tutoring session.
- Remote push notifications require a development build.
- An Android APK must be generated using EAS before the application can be distributed as an installable APK.

## Project Information

**Project Name:** TutorHub – Villanueva Campus

**Course:** IT313 – Mobile Application Development

**Platform:** Android / Expo React Native

**Backend:** Supabase

**Development Language:** TypeScript

**Project Type:** Academic Final Mobile Application Project

**Developer:** Jhon Gil P. Bacus

**Institution:** USTP Villanueva Campus

### Android APK Build Status

**Status: Successfully Built, Installed, and Tested**

TutorHub has been successfully built as an Android APK using Expo Application Services (EAS Build).

- **Platform:** Android
- **Build Profile:** Preview
- **Build Type:** APK
- **Installation:** Successfully installed on an Android device.
- **Application Status:** Running successfully.
- **Backend:** Successfully connected to Supabase.

The installed application was tested to verify that it launches correctly, authenticates users, retrieves tutoring sessions, and supports the main application features.

**EAS Build Link:** https://expo.dev/accounts/bonikbacus/projects/tutorhub/builds/3882101e-a4af-4e6f-92e9-c64562f124a0

---