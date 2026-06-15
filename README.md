# 🔥 HabitFlow — PWA + Supabase

Habit tracker with email/password login, cloud sync, streaks, analytics, and push reminders.

---

## 🚀 Setup in 5 minutes

### Step 1 — Create free Supabase account
1. Go to **supabase.com** → click **Start your project**
2. Sign in with GitHub (free)
3. Click **New project** → name it `habitflow` → set any database password → Create

### Step 2 — Create 2 tables (copy-paste into SQL editor)
In Supabase → left menu → **SQL Editor** → paste this and click **Run**:

```sql
-- Table 1: habits
create table habits (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users not null,
  name text not null,
  icon text default '🎯',
  color text default '#2DD4BF',
  reminder text default '08:00',
  reminder_on boolean default true,
  created_at timestamp with time zone default now()
);

-- Table 2: checkins
create table checkins (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users not null,
  habit_id uuid references habits on delete cascade not null,
  date date not null,
  unique(user_id, habit_id, date)
);

-- Security: users can only see their own data
alter table habits enable row level security;
alter table checkins enable row level security;

create policy "own habits" on habits for all using (auth.uid() = user_id);
create policy "own checkins" on checkins for all using (auth.uid() = user_id);
```

### Step 3 — Get your API keys
1. Supabase → left menu → **Project Settings** → **API**
2. Copy **Project URL** → paste into `index.html` as `SUPABASE_URL`
3. Copy **anon public** key → paste into `index.html` as `SUPABASE_KEY`

It looks like this in index.html:
```js
const SUPABASE_URL = 'https://xxxx.supabase.co';
const SUPABASE_KEY = 'eyJhbGc...long key...';
```

### Step 4 — Run on your laptop
```bash
cd habitflow
python3 -m http.server 8080
# Open: http://localhost:8080
```

### Step 5 — Create your account
- Open the app → click **Sign up** → enter email + password → done!
- Your data now syncs across every device you sign into.

---

## 📤 Upload to GitHub

```bash
git init
git add .
git commit -m "HabitFlow PWA with Supabase"
git remote add origin https://github.com/YOUR_USERNAME/habitflow.git
git push -u origin main
```

Enable GitHub Pages: Repo → Settings → Pages → Source: main → Save

---

## 📂 Files

| File | Purpose |
|---|---|
| `index.html` | Entire app — HTML, CSS, JavaScript |
| `sw.js` | Service Worker — offline caching |
| `manifest.json` | Makes it installable as a PWA |
| `icons/` | App icons for home screen |

---

## ✨ Features
- 🔐 Email/password sign in (no Google account needed)
- 🔄 Real-time sync across all devices
- 📴 Works offline (Service Worker)
- 🔥 Streak tracking
- 📊 14-day analytics charts
- 🔔 Push notification reminders
- 💾 Installable PWA

---

MIT License
