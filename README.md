<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?size=28&duration=3000&color=FF00FF&center=true&vCenter=true&width=600&lines=Hi+I'm+Dana+Dandashli;Software+Engineer;Machine+Learning+Enthusiast;Backend+Developer" />
</p>

# 👋 Hi, I'm Dana Dandashli

### 🎓 Software Engineer | Information Systems Specialist  
💡 Passionate about building intelligent systems, scalable applications, and impactful solutions  

---

<p align="center">
  <img src="https://media.giphy.com/media/juua9i2c2fA0AIp2iq/giphy.gif" width="450"/>
</p>

## 🧠 About Me

I’m a developer with a strong academic and practical background in **Information Systems and Software Engineering**, combining web development, mobile applications, and machine learning.

- 🎓 Master’s Degree in Technology and Science of Information Systems  
- 🏅 Bachelor’s Degree in Business Computer (With Distinction)  
- 🔬 Focused on: **Machine Learning, Multi-View Clustering & Backend Systems**  
- 🔭 Currently working on: Web development projects (Django, Supabase, APIs)
- 🌱 Learning: Advanced backend architecture & automation (n8n)
- 💡 Interested in: Full-stack development & system design 
- 🎯 Goal: Build impactful and efficient digital solutions
---

## 👨‍💻 Recent Projects
### 🎓 Marhaly - Grade Tracker & Study Planner for Students in Lebanon

📌 Designed, built and deployed a full-stack platform that helps students from Grade 7 to university track their grades, see the score they need to reach a goal, and plan their study time.

- Built **two academic modes**: school terms with coefficients, and university semesters with credits
- Developed a **grade calculation engine** with custom grading groups, weighted averages and support for missing scores
- Created **goals** and a **"What if I get..." simulator** that show the score needed on the next test
- Designed **analytics, a test calendar, a Kanban study planner and in-app reminders**
- Added an **installable app (PWA)** with an offline page, light and dark mode, and an animated logo
- Implemented **privacy-first accounts**: no email needed, hashed recovery codes, sign-in limits, Excel export and account deletion
- Built a **private help inbox**, where students write from inside the app and get their answer there
- Covered the platform with **486 automated tests**
- Deployed on **Render** with a Blueprint (web service, PostgreSQL and a nightly cleanup job)
- **Live Demo:** [Marhaly](https://marhaly.onrender.com)

🔧 Tech Stack:

![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)

---

### 🛍️ Yousef للقطنيات - Bilingual Clothing Showcase & Reservation Platform

📌 Designed, built and deployed a full-stack e-commerce showcase for a Lebanon-based clothing shop, letting customers browse men's, women's and kids' collections in English or Arabic and reserve items through WhatsApp, with a mobile-first admin panel for the shop staff.

- Built a **bilingual EN/AR storefront** with full **RTL support** using Django `i18n_patterns` and `.po`/`.mo` translations
- Modeled a rich catalog: **products, categories, brands, sizes, colors and fabrics**, with up to 5 images per product, sale pricing, stock and seasonal tags
- Designed a **WhatsApp reservation flow** (no checkout or payment) that sends a prefilled request to the shop
- Developed a **custom staff admin panel**, separate from Django admin, so the owner can manage products, categories and inventory from a phone
- Added **installable home-screen apps (PWA-style)** for both the customer site and the admin panel, with a shared static assets folder
- Stored product photos in a **private Backblaze B2 bucket** served through a custom **media proxy view** with client-side caching, keeping storage on a free tier
- Migrated the database to **Neon (serverless PostgreSQL)**
- Deployed on **Render** with a scripted build (`collectstatic`, `migrate`, `compilemessages`, idempotent admin bootstrap)

🔧 Tech Stack:

![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Neon_PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)
![Backblaze](https://img.shields.io/badge/Backblaze_B2-E21E29?style=for-the-badge&logo=backblaze&logoColor=white)

---

### 🤖 EVA Academy – AI-Powered Python Learning Platform
📌 Designed and developed a full-stack edtech platform delivering personalized Python education to children, teens, and adults through an AI tutor and mastery-based learning system.

- Built **3 age-segmented tracks** (Kids 7–12, Teen 13–17, Adult 18+) with tailored UX, content tone, and difficulty
- Developed **EVA**, an AI tutor powered by Gemini 2.5 Flash Lite using the **Socratic method** — guides without giving answers
- Implemented a **4-node learning path** per lesson: Introduction → Application → Competition → Test
- Enforced **mastery-based progression** with 100% pass rate required to advance
- Built **1v1 Compete Arena** with a professional ELO rating system (dynamic K-factor, capped at 3000)
- Integrated **in-browser Python execution** using Skulpt — zero server load for code running
- Generated **PDF certificates** and **mini project portfolios** using ReportLab
- Designed **XP system, leaderboard, challenges, quests, and badges** for engagement
- Deployed with **auto-deploy on GitHub push** via Render + Supabase PostgreSQL
- **Live Demo:** [EVA Academy](https://evaacademy.onrender.com)

🔧 Tech Stack:

![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Gemini AI](https://img.shields.io/badge/Gemini_AI-4285F4?style=for-the-badge&logo=google&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)

---

### 🎓 LearnGateway – Smart E-Learning Platform

📌 Designed and developed a scalable e-learning system enabling structured digital education and user interaction.

- Built a **multi-role architecture** (Admin / Instructor / Student)
- Implemented **dynamic course management system**
- Developed **secure authentication and authorization workflows**
- Designed **interactive student experience** (enrollment, progress tracking)
- Integrated **review and rating system** to enhance course quality
- Structured database and backend logic for scalability and performance
- **Live Demo:** [LearnGateway](https://learngateway-production.up.railway.app/)

🔧 Tech Stack:

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Blade](https://img.shields.io/badge/Blade-FF2D20?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
---

## 🔬 Research Experience

### 🧩 Modified Consensus Graph Learning (CGL)

An advanced research project focused on improving **multi-view clustering performance**.

- Enhanced traditional CGL using **advanced similarity metrics**
- Improved robustness against **noise and redundant data**
- Worked with **multi-modal datasets** (text, images, structural data)
- Designed flexible architecture supporting **multiple similarity strategies**
- Conducted experiments on benchmark datasets to validate performance
- Applied concepts from:
  - Spectral Clustering  
  - Graph-Based Learning  
  - Multi-View Data Processing  

---

## 📱 Featured Project

### 🍽️ Food Surplus Distribution Mobile App

A real-world impact project aimed at reducing food waste.

- 📲 Developed Android application using XML layouts
- 🎨 Designed a clean, user-friendly UI focused on usability
- 🔐 Implemented secure authentication (Donors & NGOs)
- ✅ Built strong input validation (forms, password rules, etc.)
- ⏱️ Enabled scheduling system for food pickup
- 🤝 Collaborated with NGOs for distribution logistics

---

## 🛠️ Tech Stack

### 👨‍💻 Programming Languages
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)

---

### 🌐 Web & Frameworks
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![ASP.NET](https://img.shields.io/badge/ASP.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

---

### 🧠 Data & Machine Learning
- Multi-View Clustering  
- Spectral Clustering  
- Graph-Based Learning  
- Data Processing & Analysis  
- AI Integration & Prompt Engineering  
- Gemini AI (OpenRouter API)  
- In-Browser Python Execution (Skulpt)

---

### 🗄️ Databases
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![PL/SQL](https://img.shields.io/badge/PLSQL-336791?style=for-the-badge&logo=oracle&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)

---

### ⚙️ Concepts & Tools
- Object-Oriented Design & Design Patterns  
- Agile (Scrum, Kanban)  
- Networking (TCP/IP) & Security  
- Algorithms (Graph, Sorting, Searching)  
- RESTful API Design  
- AI-Powered Content Generation

---

## 🌟 Strengths

- 🧠 Analytical Thinking & Problem Solving  
- 📝 Technical Writing & Research  
- 🤝 Team Collaboration & Cross-functional Work  
- ⚡ Adaptability & Continuous Learning  

---
## ✨ Continuous Growth

> “Striving to improve every day, becoming more creative with each tomorrow.”

---

## 📫 Connect With Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](http://www.linkedin.com/in/dana-dandashli-77592125a)

---

## ✨ Motto

> *"Transforming complex ideas into efficient, real-world solutions."*

---

<p align="center">
  🚀 Always learning, always building
</p>
