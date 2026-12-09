# Habit Tracker — Build Habits, Keep Streaks (Client)

Create daily habits, mark them done, keep your streak alive, and see your progress in charts. Share habits publicly so others can browse them for ideas.

**Live:** [habit-tracker-54432.web.app](https://habit-tracker-54432.web.app) · **Backend:** [habit-trackter-server](https://github.com/masumislambadsha/habit-trackter-server)

| Home | Public habits |
| --- | --- |
| ![Habit Tracker home page](docs/screenshots/home.jpg) | ![Browse public habits with search, category filter and sorting](docs/screenshots/browse.jpg) |

## The problem

Most people drop a new habit within a few weeks because nothing shows them their progress. Habit Tracker makes the daily check-in one click, turns it into a visible streak and charts, and lets people learn from habits others have shared.

## Features

- **Habits:** create, edit and delete habits with a title, description, image, category and reminder time
- **Daily check-in:** mark a habit complete once per day, with a completion animation
- **Streaks:** current and best streak, tracked on the analytics page
- **Analytics:** line, bar, area and pie charts of completions, streaks and categories
- **Public habits:** make a habit public, then browse everyone's public habits with search, category filter and sorting
- **Categories:** Morning, Fitness, Study, Work, Evening, Health, Mindfulness, Creative
- **Accounts:** Firebase Authentication with email/password and Google
- **Dark and light mode**

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | React 19 + TypeScript, Vite |
| Routing | React Router 7 |
| Styling | Tailwind CSS + DaisyUI |
| Data | Axios (with a token-attaching instance) |
| Auth | Firebase Authentication |
| Charts | Recharts |
| Animation | Lottie, Swiper |
| Feedback | React Hot Toast, SweetAlert2 |
| Dates | date-fns |
| Hosting | Firebase Hosting |

## Getting started

```bash
git clone https://github.com/masumislambadsha/habit-trackter-client.git
cd habit-trackter-client
npm install
# create a .env file with the variables below
npm run dev   # http://localhost:5173
```

### Environment variables

| Variable | Purpose |
| --- | --- |
| `VITE_API_URL` | API base URL (defaults to `https://habit-tracker-server-liart.vercel.app`) |
| `VITE_APIKEY`, `VITE_AUTHDOMAIN`, `VITE_PROJECTID`, `VITE_STORAGEBUCKET`, `VITE_MESSAGINGSENDERID`, `VITE_APPID` | Firebase web app config |

## Routes

| Area | Routes |
| --- | --- |
| Public | `/`, `/browse`, `/habit/:id`, `/about-us`, `/blogs`, `/contact`, `/helps`, `/privacy-policy`, `/terms-and-conditions`, `/login`, `/register` |
| Dashboard (signed in) | `/dashboard`, `/dashboard/add-habit`, `/dashboard/my-habits`, `/dashboard/analytics`, `/dashboard/profile`, `/dashboard/update-habit/:id` |

## Project structure

```
src/
├── components/   # Navbar, Footer, HeroBanner, HabitCard, FeaturedHabits, DashboardLayout, ...
├── config/       # Firebase init (reads VITE_ env vars)
├── context/      # Auth and theme providers
├── layout/
├── pages/        # Home, Explore, HabitDetails, AddHabit, UpdateHabit, MyHabits, Analytics, Profile, ...
├── routes/       # Routes + private route guard
├── types/
└── utils/        # Axios instances
```

## Contact

- GitHub: [masumislambadsha](https://github.com/masumislambadsha)
- LinkedIn: [Masum Islam Badsha](https://www.linkedin.com/in/masum-islam-badsha/)
- Email: [mohammadbadsha468@gmail.com](mailto:mohammadbadsha468@gmail.com)
