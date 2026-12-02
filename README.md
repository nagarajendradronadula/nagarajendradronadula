<div align="center">

# Hi there, I'm Naga Rajendra Dronadula 👋

### Junior Software Developer @ BREWCODE Technologies, Hyderabad

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&pause=1000&color=58A6FF&center=true&vCenter=true&width=435&lines=Full-Stack+Developer;MERN+Stack+%E2%80%A2+React+%E2%80%A2+Node.js;AI+Voice+Agents+%E2%80%A2+Cloud)](https://git.io/typing-svg)

Full-stack developer crafting web experiences across the MERN stack — React, Next.js, Node.js, TypeScript, MongoDB — plus Python, PostgreSQL and cloud (AWS, GCP).

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nagarajendradronadula)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://dnr-portfolio.vercel.app)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:nagarajendra432@gmail.com)

</div>

---

## 🌟 Featured Projects

### MeshVista — AI-Powered 3D Model Marketplace

[![MeshVista — Landing Page](https://img.shields.io/badge/MeshVista_Landing_Page-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Naga-Rajendra-Dronadula/LandingMeshVista)

**MeshVista** is an AI-powered 3D model marketplace that converts 2D images into downloadable 3D model assets. Built with React, Node.js, Express and GCP, with 3D generation powered by Microsoft Trellis.2.

- Built the complete frontend and backend of an AI-powered marketplace, integrating Microsoft's Trellis.2 model (deployed on GCP) to convert user-uploaded 2D images into downloadable 3D model assets.
- Developed user authentication, personalised dashboards, and profile management — giving creators a centralised hub to manage their generated models and marketplace listings.
- Implemented an interactive in-browser 3D model preview and marketplace search and filter functionality, enabling buyers to discover listings by category, price, and model type.
- Engineered a mandatory subscription gate, creator pricing controls, and a payment processing system enforcing a 30% platform commission on all marketplace transactions.
- Managed the full GCP deployment of the Trellis.2 model, handling cloud configuration, resource provisioning, and API integration between the hosted model and the Node.js backend.

### HuskerTennis — Tennis Club Management Platform

![HuskerTennis](https://img.shields.io/badge/HuskerTennis-16A34A?style=for-the-badge)

A tennis club management platform with player profiles, authentication, a dynamic leaderboard and automated match-schedule reminder emails. Built with React, Node.js, Express, MongoDB and Nodemailer.

- Built a complete player profile and user account system with secure registration, authentication, and profile management using Node.js and MongoDB.
- Developed a dynamic leaderboard and rankings feature, querying and aggregating player match data from MongoDB to render live standings on the React.js frontend.
- Engineered an automated match schedule reminder email system (Nodemailer), triggering personalised notifications to all registered players ahead of scheduled matches.
- Designed RESTful APIs with Express.js middleware covering request validation, error handling, and data persistence — deployed successfully to the client production environment.
- Delivered responsive React.js frontend components including player dashboards and leaderboard views, meeting all client design specifications across device sizes.

### Bikes and Bids — Frontend Debugging & UI Optimisation

![Bikes and Bids](https://img.shields.io/badge/Bikes_and_Bids-EA580C?style=for-the-badge)

Frontend debugging and UI optimisation work in React.js and CSS.

- Diagnosed and resolved UI layout, styling inconsistencies, and component behaviour bugs across multiple React pages, restoring visual consistency and correct application flow throughout the platform.
- Refactored React component architecture for improved readability, reusability, and separation of concerns — reducing technical debt and making the codebase easier to extend.
- Implemented consistent design updates across pages, improving overall UX coherence and aligning the interface with product expectations.
- Conducted thorough end-to-end UI flow testing across key user journeys, verifying all fixes and ensuring a smooth, consistent experience across all screen sizes.

### ProEmail AutoGTM — AI-Powered Cold Outreach Platform

![ProEmail AutoGTM](https://img.shields.io/badge/ProEmail_AutoGTM-2563EB?style=for-the-badge)

Built an AI-powered B2B cold-email platform (TypeScript, React, PostgreSQL, Claude API) that manages lead targeting, AI-written copy, deliverability and billing end to end.

- Built a multi-tenant SaaS that runs B2B outbound email end to end. It builds a profile of the customer's ideal buyer, picks matching leads, uses AI to write a personal email for each person, sends them, and sorts the replies.
- Designed a pnpm monorepo with 21 shared packages and three services: a public client API, an internal admin API and background workers. The two APIs run as separate processes with separate token secrets, so staff endpoints can never be exposed to the internet by mistake.
- Made the send path a single PostgreSQL transaction. It claims the message, runs every check (suppression list, region, spam-trap risk, daily mailbox limit, credits, kill switch), hands the email to SMTP, and records the send and the charge together. A message can't be billed without being sent, or sent twice.
- Automated how sending domains are managed: buying, aging, DNS setup (SPF, DKIM, DMARC, MX) through the Cloudflare API, mailboxes on a Stalwart mail server over JMAP, reputation tracking, and automatic pausing when bounce or complaint rates rise.
- Added Claude-based AI that reads a customer's website, writes personal email copy, sorts replies and drafts answers, with cost tracking and spend limits.
- Built the lead pipeline for a 5.1M-contact database, with deduplication, email verification through a self-hosted Reacher server, and a record of where each lead came from.
- Set up prepaid credit billing with Stripe, including auto-recharge and spend limits.
- Built the infrastructure with Ansible and Caddy on Hetzner. Nightly scripts check blocklists, DNS and which IP mail actually leaves from, and alert only on new problems.
- Built two React (Vite + Tailwind) apps, one for customers and one for staff, plus a Next.js app for bulk email verification. Tests are written in Vitest.

## 🔭 What I'm working on

- **Intelina** — an AI-powered voice agent built with NVIDIA PersonaPlex on GCP, with RAG, MCP tool orchestration and Twilio telephony. I also built the Python (FastAPI) webhook mediating real-time bidirectional audio between Twilio and PersonaPlex.
- **HuskerTennis** — tennis club management platform (React, Node.js, Express, MongoDB) with player profiles, authentication, a dynamic leaderboard and automated match-schedule reminder emails.

## 💼 Projects

| Project | What it is | Stack |
|---|---|---|
| **HuskerTennis** | Tennis club management platform | React · Node.js · Express · MongoDB · Nodemailer |
| **MeshVista** | AI-powered 3D model marketplace turning 2D images into downloadable 3D assets | React · Node.js · Express · GCP · Microsoft Trellis.2 |
| **Bikes and Bids** | React.js / CSS frontend debugging and UI optimisation | React · CSS |
| **ProEmail AutoGTM** | AI-powered B2B cold-email platform | TypeScript · Node.js · React · PostgreSQL · Claude API |

> MeshVista landing page: https://github.com/Naga-Rajendra-Dronadula/LandingMeshVista

## 🛠️ Tech Stack

### Frontend
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

### Backend & Data
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

### Cloud & Tools
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

## 📊 GitHub Stats

<div align="center">

![Naga's GitHub stats](https://github-profile-summary-cards.vercel.app/api/cards/stats?username=nagarajendradronadula&theme=tokyonight)
![Top Languages](https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=nagarajendradronadula&theme=tokyonight)

</div>

## 🎓 Education & Certifications

- 🎓 B.Tech, Computer Science & Engineering (2020–2024), DRKIST, Hyderabad
- 📜 Full Stack Web Developer Certification — Apna College
- 📜 Java Fundamentals Mastery — Scaler Academy · HackerRank Certified in Java (Basic)
- 💻 150-day LeetCode DSA challenge — 130+ problems solved

## 📫 Connect with me

- 🌐 Portfolio: https://dnr-portfolio.vercel.app
- 💼 LinkedIn: https://www.linkedin.com/in/nagarajendradronadula
- ✉️ Email: nagarajendra432@gmail.com
