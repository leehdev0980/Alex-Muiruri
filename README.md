# Hi, I'm Alex Muiruri 👋

📍 Nairobi, Kenya · 🎓 Software Engineering, Multimedia University of Kenya (expected Nov 2026)
🔗 [GitHub](https://github.com/leehdev0980) · [LinkedIn](https://www.linkedin.com/in/alex-muiruri-7757a1248) · 📧 leehxander098@gmail.com

I'm a Software Engineering student who learns best by building. Most of what's in this profile came out of internships, coursework, and one project I've put real weight behind — a real-time AI captioning platform I built as my final year project. I care about writing code that actually works under pressure, which is probably why testing and debugging show up as much in my background as building features does.

## What I'm working on

**[CaptionLive](https://github.com/leehdev0980/CaptionLive)** *(also known as LiveCaption_Hub — my final year project)*

A real-time, AI-powered captioning platform that generates live captions for meetings, lectures, and presentations, with speech translation and sentiment analysis layered on top to improve accessibility.

I built it as three services working together:
- **Frontend** — React, Vite, TanStack Router/Query, Tailwind CSS, Radix UI, streaming updates over SignalR
- **Backend** — ASP.NET Core 8, handling session management, audience join codes, team invitations, and persistence through Entity Framework Core
- **Speech-to-text microservice** — Python/Flask, using `faster-whisper` (whisper.cpp) and FFmpeg to transcribe browser audio in near real time, with OpenAI API integration for translation and sentiment analysis

Along the way I dealt with real engineering problems, not just feature-building — audio chunk synchronization issues that were breaking caption accuracy, low-latency delivery to multiple connected users through SignalR, and designing REST APIs for auth, sessions, and transcripts. I tested this thoroughly too: manual UI testing, API validation through Postman, and checking SignalR communication and error-handling paths, not just the happy path.

I've documented it honestly, including what's still incomplete — endpoint authorization isn't fully enforced yet, and audience code generation needs to be more cryptographically secure. I'd rather flag that than pretend it's finished.

## Earlier projects

- **[MovieHub](https://github.com/leehdev0980/MovieHub)** — a JavaScript app for browsing latest, upcoming, and trending films
- **[news.now](https://github.com/leehdev0980/news.now)** — a lightweight vanilla JS/HTML/CSS news app
- **[landing-page-design](https://github.com/leehdev0980/landing-page-design)** — front-end layout practice

## Experience

**Intern, Software Engineer — Savannah Informatics Limited** *(Jun–Aug 2024)*
I built responsive UI components in Angular and Bootstrap, worked inside an Agile Scrum team through full sprint cycles, wrote unit and integration tests, and validated REST API endpoints with Postman. I also went through the code review loop regularly — submitting work, taking feedback from senior engineers, and applying it.

**Intern, Technical Support — Security Systems International Limited** *(Apr–Jul 2023)*
I installed and configured integrated security systems (CCTV, biometric access, automated gates, vehicle tracking, fire alarms), diagnosed hardware/software/network issues for clients, and trained users on the systems after deployment. This is where I first learned that understanding a problem properly, before jumping to fix it, saves everyone time.

## Skills

- **Languages:** Python, C#, JavaScript (ES6), PHP
- **Front-end:** React, Angular, HTML5, CSS3, Bootstrap, Tailwind CSS
- **Back-end:** ASP.NET Core, Node.js, Flask, Laravel
- **Databases:** PostgreSQL, MySQL, MongoDB
- **Testing & QA:** Manual testing, unit/integration testing, UAT, debugging, test documentation
- **Practices & tools:** Agile Scrum, RESTful APIs, Git/GitHub, Jira, Postman, VS Code, code reviews

## Certifications

- IBM SkillsBuild: Cloud Computing Fundamentals *(June 2026)*

## Get in touch

I'm always open to talking about collaborating on something interesting — especially anything touching real-time systems or AI-powered tools. Reach me at **leehxander098@gmail.com** or on [LinkedIn](https://www.linkedin.com/in/alex-muiruri-7757a1248).
