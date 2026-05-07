# 💼 NextRole - Full Stack Job Portal

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Clerk](https://img.shields.io/badge/Clerk-6C47FF?style=for-the-badge&logo=clerk&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

## ✨ Project Overview

NextRole is a professional, modern job portal built to streamline the hiring process. This platform provides a tailored experience for both **Candidates** searching for careers and **Recruiters** managing talent acquisition and seeking the perfect candidate.

---

## 🚀 Features

### 🔐 Secure Authentication & Role Management
* **Clerk Auth:** Secure login via Google or custom Email/Password.
* **Onboarding:** Dynamic role selection (Candidate or Recruiter) that reconfigures the UI and permissions.

### 👤 For Candidates
* **Job Discovery:** Browse and filter jobs by location, company, or job title.
* **Wishlist:** Save favorite job postings to a dedicated "Saved Jobs" section.
* **Easy Apply:** Submit applications with PDF/Word resumes hosted on Supabase Storage.
* **Status Tracking:** Real-time tracking of application progress.

### 🏢 For Recruiters
* **Job Posting:** Create openings with rich text Markdown support for requirements.
* **Company Management:** Dynamically add companies and upload logos.
* **Applicant Management:** Update candidate statuses (Applied, Interviewing, Hired, or Rejected).
* **Hiring Control:** Toggle job status between "Open" and "Closed."

---

## 📸 Screenshots

| Homepage | Application Flow |
|---|---|
| ![Homepage](./assets/screenshots/homepage.png) | ![Apply](./assets/screenshots/applyjob.png) |

| Post a Job | My Jobs Dashboard |
|---|---|
| ![Post Job](./assets/screenshots/postjob.png) | ![My Jobs](./assets/screenshots/myjobs.png) |

---

## 💻 Tech Stack

* **Frontend:** React.js (Vite)
* **Styling:** Tailwind CSS & Shadcn UI (Drawers, Accordions, Carousels)
* **Authentication:** Clerk
* **Database & Storage:** Supabase (PostgreSQL)
* **Forms:** React Hook Form & Zod
* **Editor:** UIW React MD Editor

---

## 🛠️ Local Development Setup

Follow these steps to set up the project locally:

### 1. Clone the repository
```bash
git clone https://github.com/myself-Rahul/NextRole.git
cd NextRole
```
### 2. Install Dependencies
```bash
npm install
```
### 3. Environment Variables
Create a `.env` file in the root directory and add your keys:
```ini
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
```
### 4. Run the App
```bash
npm run dev
```
The application will run at `http://localhost:5173`.

---

## Database & Auth Configuration

To connect Clerk and Supabase securely:

* **Supabase JWT:** You must configure a Supabase JWT template inside your Clerk Dashboard.
* **Storage Buckets:** Create two public buckets in Supabase named resumes and company-logos.
* **Policies:** Enable RLS (Row Level Security) on your Supabase tables to ensure only authorized users can modify data.

---

## 📤 Deployment & GitHub

To push your project to GitHub:
```bash
git init
git add .
git commit -m "Initial commit - NextRole Job Portal deployed"
git remote add origin <YOUR_GITHUB_REPO_URL>
git branch -M main
git push -u origin main
```

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---