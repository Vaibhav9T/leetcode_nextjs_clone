# LetsCode

**Practice. Solve. Level up.**

LetsCode is a full-stack coding practice platform inspired by LeetCode. It is designed to let developers solve algorithmic problems, track their progress and build problem-solving skills in a clean, modern interface.

> 🚧 **Status: In active development.** The foundation (authentication, database and project architecture) is being built first. The feature list below is a roadmap and will be updated as each part ships.

---

## ✨ Features

### Planned

- **🧩 Problem Library:** Browse coding problems with difficulty levels, tags and descriptions.
- **💻 In-Browser Code Editor:** Write and submit solutions directly in the browser.
- **✅ Submissions & Results:** Run solutions against test cases and view verdicts.
- **📊 Progress Dashboard:** Track solved problems, activity and statistics with charts.
- **🔐 Secure Authentication:** Sign-up, sign-in and session management powered by Clerk.
- **🔍 Search & Filters:** Find problems quickly by topic, difficulty and status.
- **🌓 Light / Dark Mode:** Responsive and accessible UI with theme switching.

### Roadmap

- [x] Project setup with Next.js, TypeScript and Tailwind CSS
- [x] PostgreSQL database with Prisma ORM, running in Docker
- [x] Authentication setup (Clerk)
- [ ] Problem listing and problem detail pages
- [ ] Code editor and submission flow
- [ ] Code execution and test-case judging
- [ ] User profile and progress dashboard
- [ ] Automated tests and CI pipeline
- [ ] Deployment

---

## 🛠️ Tech Stack

**Frontend**

- Next.js 16 (App Router)
- React 19
- TypeScript
- Tailwind CSS v4
- shadcn/ui (Radix UI and Base UI primitives)
- Recharts, cmdk, Sonner, Vaul, Embla Carousel, react-day-picker
- Phosphor Icons

**Backend & Database**

- Next.js server components and route handlers
- PostgreSQL 17
- Prisma ORM 7 with the `pg` driver adapter

**Authentication**

- Clerk

**Tooling & DevOps**

- Docker Compose (local PostgreSQL)
- ESLint 9
- Bun / npm

---

## 🚀 Quick Start

Follow these steps to run LetsCode locally.

### Prerequisites

- Node.js 20+ (or Bun)
- Docker and Docker Compose
- A [Clerk](https://clerk.com) account (free) for authentication keys

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/Vaibhav9T/letscode.git
   cd letscode
   ```

2. **Install dependencies**

   ```bash
   npm install
   # or
   bun install
   ```

3. **Configure environment variables**

   Create a `.env` file in the project root:

   ```env
   # Database (matches docker-compose.yml)
   DATABASE_URL="postgresql://postgres:<your_db_password>@localhost:5432/letscode"

   # Clerk authentication
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
   CLERK_SECRET_KEY=your_clerk_secret_key
   ```

   > Use the same database user and password that are set in `docker-compose.yml`. Never commit your `.env` file.

4. **Start the database**

   ```bash
   docker compose up -d
   ```

5. **Set up the database schema**

   ```bash
   npx prisma generate
   npx prisma migrate dev
   ```

6. **Run the development server**

   ```bash
   npm run dev
   ```

   The `dev` script also starts the Docker database automatically. Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available Scripts

| Command         | Description                                   |
| --------------- | --------------------------------------------- |
| `npm run dev`   | Start the database and the Next.js dev server |
| `npm run build` | Create a production build                     |
| `npm run start` | Run the production build                      |
| `npm run lint`  | Run ESLint                                    |

---

## 📂 Project Structure

```text
letscode/
├── app/                 # Next.js App Router pages, layouts and routes
├── components/ui/       # Reusable UI components (shadcn/ui)
├── hooks/               # Custom React hooks
├── lib/                 # Shared utilities and database client
├── prisma/              # Prisma schema and migrations
├── public/              # Static assets
├── proxy.ts             # Request proxy / route protection (Clerk)
├── prisma.config.ts     # Prisma configuration
├── docker-compose.yml   # Local PostgreSQL service
└── package.json
```

LetsCode uses a single Next.js codebase for both UI and server logic. Prisma handles all database access, and Clerk manages users and sessions.

---

## 🗺️ Contributing

This is a personal project in active development. Suggestions and issues are welcome. Feel free to open an issue to discuss an idea or report a bug.

---

## 📄 License

Copyright © 2026 Vaibhav Annaso Tembukade. All Rights Reserved.
