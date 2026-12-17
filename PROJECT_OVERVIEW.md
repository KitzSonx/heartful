# 📖 Heartful — School Diary App

This guide describes Heartful's architecture, code layout, data model, and workflows for students and school counselors.

---

## 1. 🎯 Project concept

**Heartful** is a school wellness diary and counselor dashboard.
- **Students:** Check in across physical, emotional, and social well-being, keep a daily streak, save positive moments in a gratitude jar, and request a private conversation with a counselor.
- **Counselors:** Review daily participation, classroom summaries, wellness trends, and follow-up flags for missed entries or counseling requests.

---

## 2. 🛠️ Tech Stack & Dependencies

| Layer | Technology | Details |
|---|---|---|
| **Framework** | Next.js 16.2.1 (App Router) | React Server & Client Components, Dynamic Routes, Route Handlers |
| **UI / Library** | React 19.2.4 + TypeScript 5 | React Hook Forms/State, Full Type-Safe interfaces |
| **Styling** | Tailwind CSS v4 and CSS | Warm pastel styling inspired by a paper diary |
| **Backend & DB** | Supabase (@supabase/ssr, @supabase/supabase-js) | PostgreSQL, Supabase Auth, Row Level Security (RLS) |
| **Sound** | Web Audio API (`lib/sound.ts`) | Synthesized clicks, pops, chimes, and fanfares |
| **Timezone** | Asia/Bangkok (`lib/date.ts`) | Determines the local date for diary submissions |

---

## 3. 📂 Project structure

```text
school-diary-app/
├── app/                              # Next.js App Router
│   ├── layout.tsx                    # Root Layout (Google Fonts Noto Sans Thai, Favicon, Metadata)
│   ├── page.tsx                      # Landing / Home Interactive Showcase
│   ├── globals.css                   # Global Tailwind CSS + Design Tokens
│   ├── login/
│   │   └── page.tsx                  # Sign-in and registration
│   ├── diary/
│   │   └── page.tsx                  # Student check-in wizard
│   ├── teacher/
│   │   └── page.tsx                  # Counselor dashboard and classroom summaries
│   └── api/
│       └── auth/
│           ├── teacher-login/route.ts   # Teacher login and session cookie
│           ├── teacher-logout/route.ts  # Clear the teacher session
│           └── teacher-me/route.ts      # Read the teacher session status
├── components/
│   ├── diary/                        # Student diary components
│   │   ├── CheckItem.tsx             # Animated check item
│   │   ├── MoodChecker.tsx           # Mood picker
│   │   ├── SectionHeader.tsx         # Wellness category heading
│   │   ├── SleepSlider.tsx           # Sleep duration slider
│   │   ├── StepsPicker.tsx           # Step-count picker
│   │   ├── VeggiePicker.tsx          # Fruit and vegetable picker
│   │   ├── SugarSlider.tsx           # Sugar intake slider
│   │   ├── WaterSlider.tsx           # Water intake slider
│   │   ├── MeditationSlider.tsx      # Meditation slider
│   │   ├── SocialSlider.tsx          # Social media use slider
│   │   └── StreakResult.tsx          # Streak celebration and seven-day chart
│   ├── moodpics/                     # SVG mood illustrations
│   └── ui/                           # Shared UI components
│       ├── Mascot.tsx                # State-aware mascot
│       └── HeartMeter.tsx            # Heart and energy meter
├── lib/
│   ├── supabase.ts                   # Supabase Browser Client
│   ├── supabase-diary.ts             # Diary, gratitude jar, and streak data access
│   ├── supabase-teacher.ts           # Counselor statistics and follow-up data access
│   ├── date.ts                       # Bangkok date helpers
│   ├── sound.ts                      # Web Audio API Sound Effects
│   ├── localStorage.ts               # Local storage fallback
│   └── schema.sql                    # Supabase SQL schema and migrations
├── middleware.ts                     # Authentication and route redirects
├── types/
│   └── database.ts                   # TypeScript database interfaces
├── scripts/                          # Database setup and seed scripts
└── PROJECT_OVERVIEW.md               # Project overview and architecture
```

---

## 4. 🔐 Authentication and route guards

### 4.1 Roles
1. **Student (`student`):**
   - Register or sign in with a student ID. Supabase Auth uses the corresponding application-generated email.
   - The `profiles` table stores the student's name, grade, classroom, number, streak, and points.
   - Student accounts access `/diary`.
2. **Teacher (`teacher`):**
   - Sign in through the teacher tab using the configured teacher credentials.
   - The server issues an HttpOnly teacher session cookie.
   - Repeated failed attempts trigger a temporary lockout.
   - Counselor accounts access `/teacher`.

### 4.2 Middleware Route Guard (`middleware.ts`)
- `/` redirects unauthenticated visitors to `/login` and signed-in users to their role's home page.
- `/diary/*` requires an authenticated session.
- `/teacher/*` requires the teacher role. Students are redirected to `/diary`.
- `/login` redirects signed-in users to the appropriate home page.

---

## 5. 🗄️ Database schema

### 5.1 Tables
1. **`profiles`**:
   - `id` (uuid, primary key, references auth.users)
   - `student_id` (text, unique)
   - `full_name`, `room` (classroom identifier), `student_number` (integer), and `role` (student or teacher).
   - `total_points`, `streak`, `last_diary_date`, `created_at`
2. **`diary_entries`**:
   - `id` (uuid, primary key), `user_id` (references profiles), `date` (YYYY-MM-DD)
   - **Body:** `mood`, `sleep_level`, `sleep_pts`, `steps_level`, `steps_pts`, `ate_vegetables`, `veggie_meals`, `reduced_sugar`, `sugar_level`, `sugar_pts`, `drank_water`, `water_glasses`, `water_pts`, `body_pts`
   - **Mind:** `concerns` (text array), `observed_emotions`, `limited_social_media`, `meditated`, `gratitude_text`, `mind_pts`
   - **Social:** `need_counselor` (boolean), `time_with_loved`, `helped_others`, `tidied_space`, `expressed_opinion`, `social_pts`
   - **Summary:** `total_pts` and `is_complete`.
3. **`jar_notes`**:
   - Stores gratitude entries and reflections with `id`, `user_id`, `content`, `mood`, and `created_at`.

### 5.2 Views & Helper Functions
- `is_teacher()`: A security-definer function for checking counselor permissions without recursive RLS evaluation.
- `at_risk_students`: A view for follow-up when students miss three or more consecutive diary days.
- `handle_new_user()`: Creates a profile when a user signs up through Supabase Auth.

---

## 6. 🚀 Main workflows

### Student diary (`/diary`)
```mermaid
flowchart LR
    A[Choose a mood] --> B[Physical wellness check-in]
    B --> C[Emotional wellness and gratitude]
    C --> D[Social check-in and counselor request]
    D --> E[Save the entry to Supabase]
    E --> F[Show streak and encouragement]
```

1. **Mood:** Choose one of 12 illustrated moods.
2. **Physical wellness:** Record sleep, food, hydration, and movement.
3. **Emotional wellness:** Reflect on feelings, screen breaks, and meditation, then add gratitude entries or concerns.
4. **Social wellness:** Record activities with others and optionally request a conversation with a counselor.
5. **Gratitude jar and history:**
   - **Jar notes:** Revisit saved positive moments and reflections.
   - **Check-in history:** Review daily entries across all three wellness areas.
6. **Streak:** View a progress animation and encouragement. The counselor dashboard shows scores separately.


---

### Counselor dashboard (`/teacher`)
- **Overview:** Total students, submissions today, completion, and follow-up flags.
- **Classrooms:** Check-in progress by classroom.
- **Follow-up:** Review missing entries and students who requested a conversation.
- **Wellness trends:** Review class-level patterns in sleep, water intake, diet, and screen breaks.

---

## 7. 🎨 Design System & UI Guidelines

- **Style:** Warm pastel colors and a paper-diary aesthetic.
- **Styling:** Tailwind CSS v4 and variables in `app/globals.css`.
- **Mood illustrations:** 12 SVGs in `components/moodpics/`.
- **Micro-Interactions:**
  - Click and card sounds use `lib/sound.ts`.
  - The streak result includes a campfire and animated stars and hearts.
  - Skeleton screens and spinners indicate loading.

---

## 8. 💡 Implementation notes

> [!IMPORTANT]
> 1. **Dates:** Use `getBangkokDateString()` in [`lib/date.ts`](./lib/date.ts). A UTC date can assign late-night Bangkok entries to the previous day.
> 2. **Client state:** The diary and dashboard use client components for interactive state and updates.
> 3. **Schema changes:** Keep [`lib/schema.sql`](./lib/schema.sql) and [`types/database.ts`](./types/database.ts) aligned.
> 4. **Counselor sessions:** [The login route](./app/api/auth/teacher-login/route.ts) creates the session, and [middleware](./middleware.ts) guards the routes. Configure development credentials in `.env.local`.
> 5. **Dashboard data:** `lib/supabase-teacher.ts` reads from `profiles` and `diary_entries`.

---

## 9. ⚙️ Development commands

```bash
# Install dependencies
npm install

# Start the development server on port 3000
npm run dev

# Run lint checks
npm run lint

# Build for production
npm run build
```
