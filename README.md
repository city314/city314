<h1 align="center">Hi there, I'm Cong Tuan 👋</h1>
<h3 align="center">Full Stack Developer · Building products around how people actually work</h3>

<p align="center">
  <a href="https://linkedin.com/in/công-tuấn-lê-040a52380/"><img src="https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:lecongtuan03012004@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=city314&style=for-the-badge&color=blue" alt="Profile views" />
</p>

---

## 💫 About Me

I'm a full stack developer. I like starting from a workflow people already have, like a sales team pricing by hand or a teacher running a quiz on paper, and turning it into software they'll actually keep using.

- 🔭 I work across the stack: **React · TypeScript · Node/Hono · PostgreSQL (Supabase)**, deployed to the edge on **Cloudflare Workers**
- 🔐 I keep the important rules on the server: grading, pricing and access live in the database behind row-level security, not in client code
- 📊 I also enjoy the data side: **reporting, business intelligence and process optimization**
- 🌱 Right now I'm going deeper into **system design** and **data modelling**, while rebuilding a product configurator as a typed monorepo
- 💬 Ask me about keeping a classroom of cheap laptops in sync with one server clock, or replacing a quoting spreadsheet with a real product
- 📫 Reach me at **lecongtuan03012004@gmail.com**

---

## 🚀 Featured Projects

Two are live in production and Flexiiform is in active development. All source code is private, so the links go to the running sites.

### 📐 Flexiiform · *product configurator & quoting, in active development*

A configurator and quoting app for modular shade and tensile structures. Users pick a product family (FlexiiSpan, FlexiiWave, FlexiiModule…), set dimensions and options, and get a 3D preview and a draft quote. The geometry engine is separate from the 3D layer, so updating the renderer never changes the numbers that drive the price. Pricing depends on the user's role, and access is enforced with Postgres row-level security. Usage tracking is consent-based, in line with Vietnam's 2025 data-protection law.

`TypeScript` `React` `Cloudflare Workers` `Hono` `Supabase (Postgres + RLS)` `three.js` `Zod` `Vitest`

### ⛺ [Wild Duck Glamping Tent](https://glampingtent.vn/) · *client project, build & delivery*

An e-commerce catalogue for modular glamping tents sold to resorts and homestays. It has five product categories and a full VI/EN storefront. Tents cost 160M–1.15B VND, too much for a normal cart checkout, so customers send a quote request instead.

`WordPress` `WooCommerce` `PHP` `i18n (VI/EN)`

### 🐝 [Lớp học Bi Bo](https://lophocbibo.cv/) · *personal project, free for teachers*

A free web app that gives primary-school teachers more than one way to run a lesson. A teacher writes **one question set and plays it as five different mini-games**, either on each child's device or on a single classroom projector when there aren't enough devices. Children join with a PIN and their name, so they don't need accounts.
The server decides everything: Postgres functions grade the answers, and game phases follow server time, so a slow school laptop can't fall out of sync. Row-level security keeps each room's data to that room, and student records expire two hours after the room closes.

`React` `Vite` `Supabase (Postgres · Realtime · RLS)` `Cloudflare Workers` `Framer Motion`

---

## 🛠️ Tech Stack

**Frontend**

<p align="left">
  <img src="https://img.shields.io/badge/React-%2361DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-%233178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-%23646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Three.js-%23000000?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/Bootstrap-%237952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap" />
</p>

**Backend & Architecture**

<p align="left">
  <img src="https://img.shields.io/badge/Node.js-%23339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express.js-%23000000?style=for-the-badge&logo=express&logoColor=white" alt="Express.js" />
  <img src="https://img.shields.io/badge/Hono-%23E36002?style=for-the-badge&logo=hono&logoColor=white" alt="Hono" />
  <img src="https://img.shields.io/badge/Microservices-%23007ACC?style=for-the-badge&logoColor=white" alt="Microservices" />
  <img src="https://img.shields.io/badge/API_Gateway-%236C757D?style=for-the-badge&logoColor=white" alt="API Gateway" />
  <img src="https://img.shields.io/badge/PHP-%23777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/WordPress-%2321759B?style=for-the-badge&logo=wordpress&logoColor=white" alt="WordPress" />
</p>

**Data**

<p align="left">
  <img src="https://img.shields.io/badge/PostgreSQL-%234169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Supabase-%233FCF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/MongoDB-%2347A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/DBeaver-%23382523?style=for-the-badge&logo=dbeaver&logoColor=white" alt="DBeaver" />
</p>

**DevOps & Cloud**

<p align="left">
  <img src="https://img.shields.io/badge/Docker-%232496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/GitHub_Actions-%232088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Cloudflare-%23F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare" />
  <img src="https://img.shields.io/badge/AWS_S3-%23569A31?style=for-the-badge&logo=amazons3&logoColor=white" alt="AWS S3" />
  <img src="https://img.shields.io/badge/Vercel-%23000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" />
  <img src="https://img.shields.io/badge/Railway-%230B0D0E?style=for-the-badge&logo=railway&logoColor=white" alt="Railway" />
  <img src="https://img.shields.io/badge/Render-%2346E3B7?style=for-the-badge&logo=render&logoColor=black" alt="Render" />
</p>

**Tools**

<p align="left">
  <img src="https://img.shields.io/badge/Git-%23F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/Postman-%23FF6C37?style=for-the-badge&logo=postman&logoColor=white" alt="Postman" />
  <img src="https://img.shields.io/badge/Cloudinary-%233448C5?style=for-the-badge&logo=cloudinary&logoColor=white" alt="Cloudinary" />
</p>

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=city314&theme=vue" alt="GitHub profile summary" />
</p>

<p align="center">
  <img height="180" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=city314&theme=vue" alt="Repos per language" />
  <img height="180" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=city314&theme=vue" alt="Most commit language" />
</p>

---

## ✍️ Random Dev Quote

<p align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=vue" alt="Random dev quote" />
</p>

---

<p align="center"><i>Open to full stack & data engineering opportunities. Feel free to reach out.</i></p>
