# Ecoverse Academy - Codebase Analysis

## 1. Project Overview
- **What does this app do?**
Ecoverse Academy (also branded as EcoQuest in the code) is a gamified environmental education platform. It allows users to complete real-world sustainability missions (like planting trees or recycling), learn through interactive lessons/quizzes, and compete on leaderboards while growing a virtual ecosystem.
- **Target User:**
The primary users are students (learning and completing missions) and teachers/admins (reviewing proof submissions and managing content). It is designed to be used in schools.
- **Overall Architecture:**
It is a single-page application (SPA) built with React and Vite. It was originally built with a Supabase backend via Lovable, but has been modified to use a local storage mock database (`localStore.ts`) to function without a live backend, though remnants of Supabase remain in the codebase.

## 2. Tech Stack
- **Framework & Build Tool:** React (v18.3.1) with Vite (v5.4.19). It uses the `@vitejs/plugin-react-swc` plugin.
- **Language:** TypeScript
- **UI & Styling:** Tailwind CSS, shadcn-ui, Radix UI primitives, Lucide React (icons), and Framer Motion (animations).
- **Routing:** React Router DOM (v6.30.1)
- **Data Fetching:** TanStack React Query (v5.83.0)
- **Forms & Validation:** React Hook Form and Zod
- **Database/Backend:**
The app relies heavily on a localStorage mock database (`src/lib/localStore.ts` and `src/lib/mock-data.ts`) for storing users, missions, and progress. There are still imports and some logic related to Supabase (`@supabase/supabase-js` v2.98.0 in `package.json` and client initialization in `src/integrations/supabase/client.ts`), but the core data flow defaults to the local mock.

## 3. Folder Structure
- **`src/`**: Main source code directory.
  - **`components/`**: Reusable React components.
    - **`game/`**: Game-specific components like `EcosystemViewer.tsx`.
    - **`layout/`**: Layout wrappers like `AppLayout.tsx` and `TeacherLayout.tsx`.
    - **`ui/`**: Shadcn UI components (buttons, dialogs, inputs, etc.).
  - **`hooks/`**: Custom React hooks (`useAuth.tsx`, `useDashboardData.ts`, `useTheme.ts`, etc.).
  - **`integrations/`**: Contains the `supabase/` folder with the Supabase client setup.
  - **`lib/`**: Core utilities and mock data.
    - `localStore.ts`: The mock database implementation using `localStorage`.
    - `mock-data.ts`: Initial seed data for users, missions, and lessons.
    - `progression.ts`: Logic for awarding points and levels.
    - `types.ts`: TypeScript interfaces and types.
    - `utils.ts`: General utility functions (like `cn` for Tailwind class merging).
  - **`pages/`**: Page components for each route (e.g., `DashboardPage.tsx`, `LandingPage.tsx`).
    - **`teacher/`**: Teacher-specific pages (`TeacherOverview.tsx`, `TeacherSubmissions.tsx`, etc.).
- **`public/`**: Static assets.
- **Config Files:**
  - `vite.config.ts`: Vite configuration (sets port to 8080 and alias for `@/`).
  - `tailwind.config.ts`: Tailwind configuration with custom colors, animations, and shadcn-ui integration.
  - `tsconfig.json` / `tsconfig.app.json` / `tsconfig.node.json`: TypeScript configuration.
  - `package.json`: Dependencies and scripts.

## 4. Pages & Routing
Routing is handled by `react-router-dom` in `App.tsx`.
- **Public Routes:**
  - `/` -> `LandingPage`: The marketing and landing page.
  - `/role-selection` -> `RoleSelectionPage`: Choose to sign in as student, teacher, or admin.
  - `/login-student`, `/login-teacher`, `/login-admin` -> Role-specific login pages.
  - `/signup`, `/:role/signup` -> Signup pages.
- **Protected Routes (Students):**
  - `/onboarding` -> `OnboardingPage`: Initial setup for new users.
  - `/student-dashboard` -> `DashboardPage`: Main student dashboard showing stats, missions, and ecosystem.
  - `/missions` -> `MissionsPage`: List of available missions to complete.
  - `/learn` -> `LearnHub`: Educational content hub.
  - `/learn/:topic` -> `TopicLessons`: Lessons for a specific topic.
  - `/learn/:topic/quiz` -> `QuizExperience`: Interactive quizzes.
  - `/learn/:topic/:lessonId` -> `LessonReader`: Reading view for a lesson.
  - `/leaderboard` -> `LeaderboardPage`: Global or school-wide rankings.
  - `/profile` -> `ProfilePage`: User profile and settings.
- **Teacher Routes (Protected by `TeacherRoute`):**
  - `/teacher-dashboard` -> `TeacherOverview`: Overview of class performance.
  - `/teacher/submissions` -> `TeacherSubmissions`: Review student mission proofs.
  - `/teacher/students` -> `TeacherStudents`: Manage students.
  - `/teacher/missions` -> `TeacherMissions`: Manage and create missions.
  - `/teacher/content` -> `TeacherContent`: Manage educational content.
  - `/teacher/leaderboard` -> `TeacherLeaderboard`: View class rankings.
- **Admin Routes:**
  - `/admin-dashboard` -> `AdminDashboardPage`: System administration.
- **Utility Routes:**
  - `/dashboard` -> `RoleRedirectRoute`: Redirects user to their appropriate dashboard based on role.
  - `*` -> `NotFound`: 404 error page.

## 5. Components
- **UI Components (`src/components/ui/`)**: Standard shadcn-ui components (Button, Input, Card, Dialog, Toast, etc.).
- **Layout Components (`src/components/layout/`)**:
  - `AppLayout`: Wrapper for student pages, providing navigation and sidebar.
  - `TeacherLayout`: Wrapper for teacher pages with teacher-specific navigation.
- **Feature Components**:
  - `game/EcosystemViewer.tsx`: Renders the visual representation of the user's ecosystem progress based on points.
  - `ProofSubmissionSheet.tsx`: A slide-out sheet for users to upload photos/proof for completing missions.
  - `ProtectedRoute.tsx`, `TeacherRoute.tsx`, `RoleDashboardRoute.tsx`, `RoleRedirectRoute.tsx`: Route guards for handling authentication and role-based access.

## 6. Data Layer
- **Local Database (`src/lib/localStore.ts`)**: The app uses `localStorage` to simulate a database. It stores tables like `profiles`, `missions`, `mission_submissions`, `daily_points`, `notifications`, `lessons`, etc.
- **Data Fetching (`src/hooks/useDashboardData.ts` & others)**: React Query is used to fetch and cache data from the `localStore`.
- **Mock Data (`src/lib/mock-data.ts`)**: Provides initial seed data for schools, missions, lessons, and bots/dummy users for the leaderboard.
- **Supabase Remnants**: There is a Supabase client initialized, and functions like `useDashboardData.ts` check `canUseSupabaseForUser` before falling back to `localStore`. However, the app is primarily structured to work fully offline/locally via the mock store.
- **State Management**: React Query handles remote state (from `localStore`), while local component state (useState) and Context API (`AuthContext`) handle global app state like user sessions.

## 7. Authentication
- The app uses a custom `AuthContext` (`src/hooks/useAuth.tsx`) that implements a fully local authentication system.
- It hashes passwords locally using `SHA-256` and stores user credentials in `localStorage` under `ecoquest_users`.
- Sessions are managed with a randomly generated token stored in `ecoquest_auth` in `localStorage`.
- There are three roles: `student`, `teacher`, and `admin`.
- It automatically seeds a default admin account (`admin1@gmail.com` / `password`).
- The original Supabase authentication has been completely bypassed in favor of this local implementation.

## 8. Key Features
- **Gamified Dashboard**: Displays user's level, streak, and a visual `EcosystemViewer` that grows as the user earns `eco_points`.
- **Missions System**: Users can view sustainability tasks (e.g., "Plant a Seedling"), accept them, and submit proof (photos/notes). Some missions are auto-approved, while others require teacher review.
- **Learn Hub & Quizzes**: Educational articles and interactive quizzes that reward users with points upon completion.
- **Leaderboards**: Ranks users based on their `eco_points`. Includes seeded "bot" users to make the environment feel active.
- **Teacher Portal**: Allows teachers to view class progress and approve/reject student mission submissions.
- **Progression System**: Users earn badges, increase their level, and maintain daily activity streaks.

## 9. What Was Changed from the Original Lovable Build
- **Supabase Removal/Bypass**: The most significant change is the shift from a live Supabase backend to a local storage mock. `useAuth.tsx` is completely custom-built for local storage. Data fetching hooks like `useDashboardData.ts` have been modified to query `localStore` instead of Supabase, though they still contain conditional checks for Supabase.
- **Local Store Implementation**: The introduction of `src/lib/localStore.ts` to manage a JSON-based relational database within `localStorage`.
- **Mock Data**: Heavy reliance on `src/lib/mock-data.ts` to populate the app with content since it doesn't connect to a live database.

## 10. Known Issues or Incomplete Areas
- **Hybrid Data Logic**: Functions like `acceptMission` in `useDashboardData.ts` try to use Supabase if `canUseSupabaseForUser` is true, then fall back to `localStore`. This dual-logic is fragile and indicates an incomplete migration away from Supabase.
- **Placeholder Components**: The `Index.tsx` page is just a generic fallback "Welcome to Your Blank App" page, though routing points to `LandingPage.tsx` for the root path.
- **Security**: Local authentication (hashing passwords in the browser and storing them in `localStorage`) is entirely insecure and only suitable for prototyping or offline demos.
- **Image Uploads**: Since there is no backend storage (like Supabase Storage), photo uploads for mission proofs likely rely on dummy URLs or base64 strings, which can quickly exceed `localStorage` quota limits.

## 11. UI & Styling
- **CSS Framework:** Tailwind CSS.
- **UI Component Library:** shadcn-ui (built on Radix UI) is used extensively.
- **Design Language:** The app uses a custom "eco-friendly" theme configured in `tailwind.config.ts`.
- **Color Scheme:** Features custom colors like `jungle-deep`, `jungle-bright`, `jungle-pale`, `sun-gold`, `sky-blue`, `coral`, and `lavender`. It supports light, dark, and a custom "eco" theme, managed by `next-themes` and a custom `useTheme` hook.
- **Animations:** Heavy use of `framer-motion` for page transitions, stagger effects, and interactive component animations (like the growing bar charts and floating icons on the dashboard).