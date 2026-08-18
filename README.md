# SMK — Freelance Video Editor & Motion Designer Portfolio + CMS

A cinematic, high-converting portfolio website, case study showcase, and lightweight freelancer CRM built for **SMK**.

---

## 🌟 Key Highlights & Features

1. **Cinematic Aesthetic & Visual Identity**:
   - Dark editorial surface (`#08080A` & `#111114`) with warm gold accenting (`#D8A338`).
   - Dynamic timeline scrubber animation (retained and enhanced from the original design).
   - High-contrast typography featuring `Fraunces` serif headings and `Inter` sans body.
   - Desktop-only contextual cursor (automatically transforms into `PLAY` and `VIEW` over media).

2. **Portfolio & Case Study Platform**:
   - Filterable work grid (`ALL`, `SHORT-FORM`, `PODCAST`, `MOTION`, `YOUTUBE`, `COMMERCIAL`, `SOCIAL`).
   - Video hover previews on project cards.
   - Individual case study pages (`/work/[slug]`) featuring:
     - Hero video player (YouTube/Vimeo/MP4 responsive embed).
     - Interactive **Before / After** comparison slider (raw log footage vs graded/captioned cut).
     - Challenge vs. Strategy breakdowns.
     - Verified retention metrics, deliverables checklist, and client testimonials.

3. **Multi-Format Video Showcase**:
   - Fullscreen **Showreel Lightbox Modal** with ESC-key exit and scroll locking.
   - Dedicated **9:16 Vertical Reels Feed** (`/videos`) for TikTok, Instagram Reels, and YouTube Shorts.

4. **Conversion Engine & Lead Capture**:
   - Multi-field project inquiry form with Zod schema validation & honeypot anti-spam.
   - Instant **WhatsApp deep-link generator** (formats form brief directly into a pre-filled WhatsApp message).
   - Direct Instagram DM and copy-email actions.
   - Mobile-first sticky bottom conversion action bar.

5. **Freelancer CRM & Admin Control Room (`/admin`)**:
   - PIN/Passcode protected (`1234`).
   - Inbound lead tracker with status workflow: `NEW` ➔ `CONTACTED` ➔ `IN DISCUSSION` ➔ `WON` ➔ `LOST`.
   - Internal lead notes and one-click WhatsApp/Email triggers.
   - Project CMS: create, edit, delete, feature, and publish projects.
   - Centralized site settings: bio, contact info, SLAs, and software proficiency suite.
   - Dual-Engine architecture (runs out-of-the-box locally with `localStorage` persistence, ready for Supabase).

---

## 🚀 Quick Start (Local Development)

```bash
# 1. Navigate to the project directory
cd "C:\Users\afree\.gemini\antigravity-ide\scratch\smk-portfolio"

# 2. Install dependencies
npm install

# 3. Start local development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

Admin Portal is available at [http://localhost:3000/admin](http://localhost:3000/admin) (Default PIN: `1234`).

---

## 📁 Project Architecture

```
smk-portfolio/
├── app/
│   ├── layout.tsx                # Root layout, Google Fonts, JSON-LD Schema, SEO
│   ├── page.tsx                  # Cinematic Homepage with all core sections
│   ├── work/
│   │   ├── page.tsx              # Portfolio archive with category filters
│   │   └── [slug]/
│   │       └── page.tsx          # Deep-dive Case Study page with Before/After slider
│   ├── services/
│   │   └── page.tsx              # 6 In-depth video editing packages & deliverables
│   ├── videos/
│   │   └── page.tsx              # Vertical Reels & Widescreen showcase feed
│   ├── about/
│   │   └── page.tsx              # About SMK, editing philosophy & toolkit
│   ├── contact/
│   │   └── page.tsx              # Direct inquiry & WhatsApp conversion page
│   ├── admin/
│   │   └── page.tsx              # Control Room: CMS, CRM Leads Manager, Settings
│   ├── api/
│   │   ├── inquiries/route.ts    # Lead submission API
│   │   └── projects/route.ts     # Published projects API
│   ├── not-found.tsx             # Custom 404 "Missing Frame" page
│   ├── robots.ts                 # Dynamic robots.txt
│   └── sitemap.ts                # Dynamic sitemap.xml
├── components/
│   ├── layout/                   # Navbar, Footer, MobileActionBar
│   ├── hero/                     # HeroSection with timeline scrubber & stats
│   ├── portfolio/                # ProjectCard, ProjectGrid, BeforeAfterSlider
│   ├── video/                    # VideoPlayer, ShowreelModal, VerticalReelFeed
│   ├── services/                 # ServicesSection
│   ├── sections/                 # ProcessSection, WhySmkSection, ToolkitSection, Testimonials, FaqSection
│   ├── forms/                    # ProjectInquiryForm
│   └── ui/                       # CustomCursor, Toast, Skeleton
├── lib/
│   ├── data/                     # siteConfig, initialProjects, initialServices, initialTestimonials
│   ├── storage/store.ts          # LocalStorage & reactive state store
│   ├── supabase/schema.sql       # PostgreSQL database schema with RLS policies
│   ├── analytics/events.ts       # Conversion and interaction event tracker
│   └── utils.ts                  # Styling & WhatsApp helpers
└── types/                        # TypeScript domain interfaces
```

---

## 🌐 How to Deploy

### Option 1: Deploy to Netlify
1. Push this repository to GitHub or GitLab.
2. Link your repository in the Netlify Dashboard.
3. Build command: `npm run build`
4. Publish directory: `.next`

### Option 2: Deploy to Vercel
1. Import the project into Vercel.
2. Framework Preset: Next.js.
3. Deploy with zero configuration.
