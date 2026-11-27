# Jayanth Reddy — Premium Personal Portfolio Website (2026 Edition)

A high-performance, modern, and interactive developer portfolio for **Avula Venkata Jayanth Reddy**, B.Tech Computer Science & Engineering (AI & ML) student at Vel Tech University (2024–2028).

Designed and engineered with a futuristic, clean 2026 developer/SaaS aesthetic, this portfolio is optimized for tech recruiters, software engineering internships, AI/ML roles, and collaborative opportunities.

---

## 🌟 Key Highlights & Architecture

- **Flagship Project**: **AI-Powered Crop Recommendation System**
  - Interactive Smart Agriculture dashboard mockup with simulated OpenWeather telemetry and soil N-P-K & pH gauges.
  - Built-in live interactive ML simulator with **Bilingual (English / Telugu — తెలుగు)** support.
  - Realistic agronomic inference rules based on standard ICAR data, fertilizer guidance (e.g. Urea, DAP, SSP), and exportable text summary reports.
- **Interactive Developer Terminal**: Embedded in the Hero section with live interactive command execution (`whoami`, `skills`, `projects`, `education`, `status`, `contact`, `clear`).
- **Interactive Project Modals**: Working interactive preview drawers for both the **AI Chatbot** (conversational NLP simulation) and the **E-Commerce Website** (product cards & live cart state).
- **Interactive Resume Modal**: Instant on-screen preview of Jayanth's resume with one-click print-to-PDF and downloadable text file.
- **Verified Technical Credentials**:
  - Transparent skill categorization ("Project Experience", "Working Knowledge", "Learning") with zero fake percentages.
  - Clean vertical education timeline (Vel Tech B.Tech CSE AI&ML, NRI Junior College, Nalanda High School).
  - Honest Learning & Development progression roadmap.
  - Real GitHub integration pointing to [`@avulavenkatajayanthreddy-droid`](https://github.com/avulavenkatajayanthreddy-droid).
  - Client-side validated contact form with direct mailto routing and clipboard email copy.

---

## 🛠️ Tech Stack

- **Framework**: [React 18](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/)
- **Build Tool**: [Vite 6](https://vitejs.dev/)
- **Styling**: [Tailwind CSS 3](https://tailwindcss.com/)
- **Icons**: [Lucide React](https://lucide.dev/)
- **Interactive Graphics**: Canvas particle constellation (respects `prefers-reduced-motion`)

---

## 🚀 Getting Started Locally

### Prerequisites
- Node.js (v18.0 or newer recommended, tested on v26.13)
- npm (v9.0 or newer)

### Installation

1. Clone or navigate to the project directory:
   ```bash
   cd c:\Users\avula\OneDrive\Desktop\protpolio
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start local development server:
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

4. Create production build:
   ```bash
   npm run build
   ```
   Outputs optimized, minified bundles into the `dist/` directory.

5. Preview production build locally:
   ```bash
   npm run preview
   ```

---

## 🌐 One-Click Deployment Instructions

### Deploying to Vercel (Recommended)
1. Push this repository to your GitHub account:
   ```bash
   git init
   git add .
   git commit -m "feat: initial 2026 developer portfolio"
   git branch -M main
   git remote add origin https://github.com/avulavenkatajayanthreddy-droid/portfolio.git
   git push -u origin main
   ```
2. Go to [vercel.com](https://vercel.com) and click **"Add New Project"**.
3. Import your GitHub repository.
4. Framework Preset: **Vite** (auto-detected).
5. Click **"Deploy"**. Your site will be live on a custom `.vercel.app` domain with free SSL.

### Deploying to Netlify
1. Go to [netlify.com](https://www.netlify.com/).
2. Select **"Import from Git"** and choose your repository.
3. Build command: `npm run build`
4. Publish directory: `dist`
5. Click **"Deploy site"**.

### Deploying to GitHub Pages
1. In `vite.config.ts`, set `base: '/<repo-name>/'`.
2. Run `npm run build`.
3. Use `gh-pages` or configure GitHub Actions to deploy the `dist` folder.

---

## 📁 File Structure

```
protpolio/
├── index.html                     # HTML5 entry with meta tags, OpenGraph & Google Fonts
├── package.json                   # Dependencies and scripts
├── tailwind.config.js             # Custom colors, fonts, animations, dark mode
├── tsconfig.json                  # Strict TypeScript configuration
├── vite.config.ts                 # Vite bundler configuration
├── src/
│   ├── main.tsx                   # React root entry point
│   ├── App.tsx                    # Main app layout, theme toggle, modals
│   ├── index.css                  # Tailwind styles, glassmorphism, scrollbars
│   ├── types/
│   │   └── index.ts               # TypeScript interfaces for projects, skills, education
│   ├── data/
│   │   └── portfolioData.ts       # Central data file (editable profile, links, projects)
│   └── components/
│       ├── Navbar.tsx             # Sticky responsive nav with mobile slide-down & theme toggle
│       ├── Hero.tsx               # Hero banner with terminal simulator & developer card
│       ├── ParticleBackground.tsx # High-FPS canvas particle constellation
│       ├── About.tsx              # About section with dual column layout & info cards
│       ├── Skills.tsx             # Interactive skill grid with filter tabs & status tags
│       ├── Projects.tsx           # Featured flagship project showcase & project cards
│       ├── ProjectCard.tsx        # Reusable project card component
│       ├── InteractiveCropDemo.tsx# Flagship bilingual crop prediction simulator
│       ├── ChatbotPreviewModal.tsx# AI Chatbot interactive dialogue preview
│       ├── EcommercePreviewModal.tsx# E-Commerce responsive store preview
│       ├── Education.tsx          # Vertical animated timeline
│       ├── LearningJourney.tsx    # Transparent learning roadmap
│       ├── Certifications.tsx     # Honest certifications placeholder
│       ├── GitHubSection.tsx      # Developer repository activity visual
│       ├── ResumeCTA.tsx          # Full-width resume call-to-action
│       ├── ResumeModal.tsx        # On-screen resume document viewer & text downloader
│       ├── Contact.tsx            # Contact cards & client-validated form
│       └── Footer.tsx             # Brand footer with back-to-top button
```

---

## ✏️ How to Customize

- **Update Profile Info or Links**: Edit `src/data/portfolioData.ts`. All personal links, paragraphs, project details, and education entries are centralized there.
- **Add a Real PDF Resume**: Place your PDF file in the `public/` directory (e.g. `public/Jayanth_Reddy_Resume.pdf`) and update `PERSONAL_INFO.resumeUrl` in `src/data/portfolioData.ts` to `"/Jayanth_Reddy_Resume.pdf"`.
- **Connect Contact Form to an Email Service**:
  In `src/components/Contact.tsx`, the `handleSubmit` function currently validates all inputs and opens the user's email client via `mailto:`. To send emails in the background without opening an email client, connect [EmailJS](https://www.emailjs.com/) or [Formspree](https://formspree.io/):
  ```ts
  // Example Formspree hook:
  fetch("https://formspree.io/f/YOUR_FORM_ID", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(formData),
  });
  ```

---

## 📄 License & Attribution

Designed and engineered for **Avula Venkata Jayanth Reddy**.  
© 2026 Jayanth Reddy. All rights reserved.
