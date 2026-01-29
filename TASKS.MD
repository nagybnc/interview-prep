# Frontend Interview Prep App - Task List

## Project Overview
A Next.js web application for frontend interview preparation with tagged questions, progress tracking, and admin management.

### Tech Stack
- **Framework**: Next.js 16 (App Router) with React 19
- **Styling**: Tailwind CSS
- **Database**: Supabase (PostgreSQL)
- **Auth**: Supabase Auth with Google OAuth
- **File Storage**: Vercel Blob
- **Hosting**: Vercel

### Next.js 16 Features to Leverage
- `Form` component from `next/form` for progressive enhancement
- `cacheLife()` API with predefined profiles (seconds, minutes, hours, days, weeks, max)
- `cacheTag()` for granular cache invalidation
- `updateTag()` and `refresh()` for flexible cache management
- Enhanced Server Actions with `useFormState` and `useFormStatus`
- Synchronous request APIs (`cookies()`, `headers()`, `draftMode()`)

---

## Phase 1: Project Setup and Infrastructure

### 1.1 Initialize Project
- [ ] Create Next.js project with TypeScript, Tailwind, ESLint, App Router
  ```bash
  npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir
  ```
- [ ] Install core dependencies:
  - `@supabase/supabase-js` `@supabase/ssr` - Supabase client
  - `@vercel/blob` - File uploads
  - `react-markdown` `react-syntax-highlighter` - Markdown rendering
  - `@types/react-syntax-highlighter` - TypeScript types
  - `next-themes` - Theme management
  - `clsx` `tailwind-merge` - Utility functions
  - `zod` - Schema validation
  - `date-fns` - Date formatting

### 1.2 Supabase Setup
- [ ] Create Supabase project at supabase.com
- [ ] Enable Google OAuth in Supabase Dashboard (Authentication > Providers)
- [ ] Create database schema (see Database Schema section below)
- [ ] Set up Row Level Security (RLS) policies
- [ ] Create database triggers for auto-profile creation

### 1.3 Environment Configuration
- [ ] Create `.env.local` with:
  ```
  NEXT_PUBLIC_SUPABASE_URL=
  NEXT_PUBLIC_SUPABASE_ANON_KEY=
  SUPABASE_SERVICE_ROLE_KEY=
  NEXT_PUBLIC_APP_URL=http://localhost:3000
  BLOB_READ_WRITE_TOKEN=
  ```
- [ ] Create `.env.example` template
- [ ] Update `.gitignore` to exclude `.env.local`

### 1.4 Tailwind Configuration
- [ ] Configure custom color palette for light/dark themes
- [ ] Add custom fonts (optional)
- [ ] Set up dark mode class strategy

### 1.5 Base UI Components
- [ ] Create `/src/lib/utils/cn.ts` (class merge utility)
- [ ] Create base components in `/src/components/ui/`:
  - [ ] Button (variants: primary, secondary, ghost, destructive)
  - [ ] Card (with CardHeader, CardContent, CardFooter)
  - [ ] Input
  - [ ] Textarea
  - [ ] Select
  - [ ] Checkbox
  - [ ] Badge
  - [ ] Avatar
  - [ ] Skeleton
  - [ ] Dialog/Modal
  - [ ] Dropdown Menu
  - [ ] Tabs
  - [ ] Toast/Notification

---

## Phase 2: Authentication

### 2.1 Supabase Client Setup
- [ ] Create `/src/lib/supabase/client.ts` (browser client)
- [ ] Create `/src/lib/supabase/server.ts` (server client)
- [ ] Create `/src/lib/supabase/middleware.ts` (middleware client)

### 2.2 Auth Routes
- [ ] Create `/src/app/(auth)/login/page.tsx` - Login page with Google button
- [ ] Create `/src/app/(auth)/callback/route.ts` - OAuth callback handler
- [ ] Create `/src/app/(auth)/logout/route.ts` - Logout handler

### 2.3 Auth Server Actions
- [ ] Create `/src/actions/auth.ts`:
  - [ ] `signInWithGoogle()` - Initiate OAuth flow
  - [ ] `signOut()` - Clear session and redirect

### 2.4 Middleware
- [ ] Create `/middleware.ts` with:
  - [ ] Session refresh logic
  - [ ] Protected route checks (`/dashboard`, `/questions`, etc.)
  - [ ] Admin route checks (`/admin/*`)
  - [ ] Redirect unauthenticated users to `/login`

### 2.5 Auth Components
- [ ] Create `/src/components/auth/login-button.tsx`
- [ ] Create `/src/components/auth/logout-button.tsx`
- [ ] Create `/src/components/auth/user-menu.tsx` (avatar + dropdown)

### 2.6 Auth Provider
- [ ] Create `/src/components/providers/auth-provider.tsx`
- [ ] Create `/src/hooks/use-user.ts` hook

---

## Phase 3: Core Question Features

### 3.1 Question Types & Actions
- [ ] Create `/src/types/database.ts` (Supabase generated types)
- [ ] Create `/src/types/questions.ts` (Question, Category types)
- [ ] Create `/src/actions/questions.ts`:
  - [ ] `getQuestions(filters)` - List with filters
  - [ ] `getQuestionBySlug(slug)` - Single question
  - [ ] `getCategories()` - All categories

### 3.2 Question List Page
- [ ] Create `/src/app/(main)/layout.tsx` - Main layout with nav
- [ ] Create `/src/app/(main)/questions/page.tsx` - Questions list
- [ ] Create `/src/components/questions/question-list.tsx`
- [ ] Create `/src/components/questions/question-card.tsx`
- [ ] Create `/src/components/questions/question-filters.tsx`:
  - [ ] Search input with debounce
  - [ ] Category multi-select
  - [ ] Difficulty filter (Junior/Mid/Senior/Staff)
  - [ ] Status filter (All/Not Started/In Progress/Completed)
  - [ ] Sort options

### 3.3 Individual Question Page
- [ ] Create `/src/app/(main)/questions/[slug]/page.tsx`
- [ ] Create `/src/components/questions/question-detail.tsx`
- [ ] Create `/src/components/questions/answer-tabs.tsx` (Enough/Best toggle)
- [ ] Create `/src/components/questions/difficulty-badge.tsx`
- [ ] Create `/src/components/questions/category-tags.tsx`

### 3.4 Markdown Rendering
- [ ] Create `/src/components/markdown/markdown-renderer.tsx`
- [ ] Create `/src/components/markdown/code-block.tsx` with:
  - [ ] Syntax highlighting (Prism)
  - [ ] Language detection
  - [ ] Line numbers
  - [ ] Dark/light theme support
- [ ] Create `/src/components/markdown/copy-button.tsx`

### 3.5 Category Pages
- [ ] Create `/src/app/(main)/categories/page.tsx` - Categories overview
- [ ] Create `/src/app/(main)/categories/[slug]/page.tsx` - Questions by category

---

## Phase 4: Progress Tracking

### 4.1 Progress Actions
- [ ] Create `/src/actions/progress.ts`:
  - [ ] `updateProgress(questionId, status)` - Update status
  - [ ] `getUserProgress()` - Get all user progress
  - [ ] `getProgressStats()` - Get completion statistics

### 4.2 Progress Components
- [ ] Create `/src/components/progress/progress-button.tsx` (toggle status)
- [ ] Create `/src/components/progress/progress-stats.tsx`
- [ ] Create `/src/components/progress/progress-chart.tsx` (optional)

### 4.3 Dashboard Page
- [ ] Create `/src/app/(main)/dashboard/page.tsx` with:
  - [ ] Welcome message
  - [ ] Completion stats (total, by difficulty, by category)
  - [ ] Recent activity
  - [ ] Continue where you left off

### 4.4 Progress Page
- [ ] Create `/src/app/(main)/progress/page.tsx` with:
  - [ ] Detailed breakdown by category
  - [ ] Detailed breakdown by difficulty
  - [ ] Completed questions list

### 4.5 Integration
- [ ] Add progress indicators to question cards
- [ ] Add progress button to question detail page
- [ ] Use `/src/hooks/use-progress.ts` for client-side state

---

## Phase 5: Theme and UI Polish

### 5.1 Theme Setup
- [ ] Install and configure `next-themes`
- [ ] Create `/src/components/providers/theme-provider.tsx`
- [ ] Create `/src/components/layout/theme-toggle.tsx`
- [ ] Update root layout with ThemeProvider

### 5.2 Theme Persistence
- [ ] Store theme preference in `user_preferences` table
- [ ] Sync theme on login/load
- [ ] Add theme to settings page

### 5.3 Layout Components
- [ ] Create `/src/components/layout/header.tsx`
- [ ] Create `/src/components/layout/sidebar.tsx`
- [ ] Create `/src/components/layout/footer.tsx`
- [ ] Create `/src/components/layout/mobile-nav.tsx`

### 5.4 UI Polish
- [ ] Add loading skeletons to all pages
- [ ] Create toast notification system
- [ ] Add hover/focus states to all interactive elements
- [ ] Add transitions and micro-interactions
- [ ] Ensure responsive design (mobile-first)
- [ ] Accessibility audit (ARIA labels, focus management)

### 5.5 Settings Page
- [ ] Create `/src/app/(main)/settings/page.tsx` with:
  - [ ] Theme preference
  - [ ] Email notification toggle (future)
  - [ ] Account info display

---

## Phase 6: Admin Dashboard

### 6.1 Admin Layout
- [ ] Create `/src/app/(admin)/layout.tsx` - Admin layout
- [ ] Create admin sidebar navigation
- [ ] Create `/src/app/(admin)/admin/page.tsx` - Admin dashboard overview

### 6.2 Question Management
- [ ] Create `/src/app/(admin)/admin/questions/page.tsx` - Questions table
- [ ] Create `/src/app/(admin)/admin/questions/new/page.tsx` - Create form
- [ ] Create `/src/app/(admin)/admin/questions/[id]/edit/page.tsx` - Edit form
- [ ] Create `/src/components/admin/question-form.tsx` with:
  - [ ] Title input
  - [ ] Slug (auto-generated from title)
  - [ ] Difficulty selector
  - [ ] Categories multi-select
  - [ ] Markdown editor for "Enough Answer"
  - [ ] Markdown editor for "Best Answer"
  - [ ] Preview toggle
  - [ ] Publish/Draft toggle
- [ ] Create admin question actions in `/src/actions/questions.ts`:
  - [ ] `createQuestion(data)`
  - [ ] `updateQuestion(id, data)`
  - [ ] `deleteQuestion(id)`
  - [ ] `togglePublish(id)`

### 6.3 Image Upload
- [ ] Create `/src/app/api/upload/route.ts` - Vercel Blob upload
- [ ] Create `/src/components/admin/image-uploader.tsx`:
  - [ ] Drag and drop support
  - [ ] File type validation
  - [ ] Upload progress
  - [ ] Preview after upload
  - [ ] Copy URL button

### 6.4 Markdown Editor
- [ ] Create `/src/components/admin/markdown-editor.tsx` with:
  - [ ] Toolbar (bold, italic, code, link, image)
  - [ ] Tab for preview
  - [ ] Image insertion from uploader
  - [ ] Code block insertion

### 6.5 Category Management
- [ ] Create `/src/app/(admin)/admin/categories/page.tsx`
- [ ] Create `/src/components/admin/category-form.tsx`
- [ ] Create category actions in `/src/actions/categories.ts`:
  - [ ] `createCategory(data)`
  - [ ] `updateCategory(id, data)`
  - [ ] `deleteCategory(id)`

### 6.6 User Management
- [ ] Create `/src/app/(admin)/admin/users/page.tsx` - Users table
- [ ] Create `/src/components/admin/user-table.tsx`:
  - [ ] Search by email/name
  - [ ] View user details
  - [ ] Change role (user/admin)
- [ ] Create user actions in `/src/actions/users.ts`:
  - [ ] `getUsers(filters)`
  - [ ] `updateUserRole(userId, role)`

---

## Phase 7: Testing and Optimization

### 7.1 Error Handling
- [ ] Create `/src/app/error.tsx` - Global error boundary
- [ ] Create `/src/app/not-found.tsx` - 404 page
- [ ] Add try-catch to all server actions
- [ ] Add user-friendly error messages

### 7.2 SEO
- [ ] Add metadata to all pages
- [ ] Create `/src/app/api/og/route.tsx` - Dynamic OG images
- [ ] Add proper heading hierarchy
- [ ] Add sitemap.xml generation

### 7.3 Performance
- [ ] Optimize images with next/image
- [ ] Add proper caching headers
- [ ] Implement ISR for question pages
- [ ] Lazy load below-fold content
- [ ] Run Lighthouse audit and fix issues

### 7.4 Testing (Optional)
- [ ] Set up Vitest or Jest
- [ ] Write tests for utility functions
- [ ] Write tests for server actions
- [ ] Write E2E tests for critical paths

---

## Phase 8: Deployment

### 8.1 Vercel Setup
- [ ] Connect repository to Vercel
- [ ] Configure environment variables
- [ ] Set up Vercel Blob storage
- [ ] Configure custom domain (if applicable)

### 8.2 Supabase Production
- [ ] Create production Supabase project (or use same)
- [ ] Run migrations on production
- [ ] Update OAuth callback URLs for production domain
- [ ] Verify RLS policies

### 8.3 Launch Preparation
- [ ] Seed initial categories (React, JavaScript, TypeScript, CSS, HTML, Performance, Accessibility, Testing, System Design)
- [ ] Create first admin user (manually set role in database)
- [ ] Add initial set of questions
- [ ] Final testing on production
- [ ] Set up Vercel Analytics (optional)

---

## Database Schema

### profiles
```sql
CREATE TABLE public.profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  email TEXT NOT NULL,
  full_name TEXT,
  avatar_url TEXT,
  role TEXT DEFAULT 'user' CHECK (role IN ('user', 'admin')),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

### categories
```sql
CREATE TABLE public.categories (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL UNIQUE,
  slug TEXT NOT NULL UNIQUE,
  description TEXT,
  color TEXT DEFAULT '#6366f1',
  icon TEXT,
  display_order INT DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### questions
```sql
CREATE TABLE public.questions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,
  slug TEXT NOT NULL UNIQUE,
  difficulty TEXT NOT NULL CHECK (difficulty IN ('junior', 'mid', 'senior', 'staff')),
  enough_answer TEXT NOT NULL,
  best_answer TEXT NOT NULL,
  explanation TEXT,
  is_published BOOLEAN DEFAULT false,
  created_by UUID REFERENCES public.profiles(id),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

### question_categories
```sql
CREATE TABLE public.question_categories (
  question_id UUID REFERENCES public.questions(id) ON DELETE CASCADE,
  category_id UUID REFERENCES public.categories(id) ON DELETE CASCADE,
  PRIMARY KEY (question_id, category_id)
);
```

### question_images
```sql
CREATE TABLE public.question_images (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  question_id UUID REFERENCES public.questions(id) ON DELETE CASCADE,
  url TEXT NOT NULL,
  alt_text TEXT,
  caption TEXT,
  display_order INT DEFAULT 0,
  answer_type TEXT CHECK (answer_type IN ('enough', 'best', 'both')),
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### user_progress
```sql
CREATE TABLE public.user_progress (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES public.profiles(id) ON DELETE CASCADE,
  question_id UUID REFERENCES public.questions(id) ON DELETE CASCADE,
  status TEXT DEFAULT 'not_started' CHECK (status IN ('not_started', 'in_progress', 'completed')),
  notes TEXT,
  completed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id, question_id)
);
```

### user_preferences
```sql
CREATE TABLE public.user_preferences (
  user_id UUID PRIMARY KEY REFERENCES public.profiles(id) ON DELETE CASCADE,
  theme TEXT DEFAULT 'system' CHECK (theme IN ('light', 'dark', 'system')),
  email_notifications BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

---

## Dependencies

```json
{
  "dependencies": {
    "next": "^16.1.5",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "@supabase/supabase-js": "^2.58.0",
    "@supabase/ssr": "^0.5.0",
    "@vercel/blob": "^0.27.0",
    "react-markdown": "^9.0.3",
    "react-syntax-highlighter": "^15.6.1",
    "next-themes": "^0.4.4",
    "clsx": "^2.1.1",
    "tailwind-merge": "^2.6.0",
    "zod": "^3.24.2",
    "date-fns": "^4.1.0"
  },
  "devDependencies": {
    "@types/react": "^19.0.0",
    "@types/react-dom": "^19.0.0",
    "@types/react-syntax-highlighter": "^15.5.13",
    "typescript": "^5.8.3"
  }
}
```
