<p align="center">
  <img width="100%" src="assets/header.svg" alt="Cong Tuan, Full Stack Developer and AI agent harness builder" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Press+Start+2P&size=14&duration=2600&pause=1200&color=7B61FF&center=true&vCenter=true&width=720&height=40&lines=Turning+manual+workflows+into+real+products;Building+AI+agent+harnesses;React+%C2%B7+TypeScript+%C2%B7+Supabase+%C2%B7+Cloudflare" alt="Turning manual workflows into real products" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/c%C3%B4ng-tu%E1%BA%A5n-l%C3%AA-040a52380/"><img src="https://img.shields.io/badge/LinkedIn-7B61FF?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:lecongtuan03012004@gmail.com"><img src="https://img.shields.io/badge/Email-7B61FF?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<p align="center"><img width="100%" src="assets/divider.svg" alt="" /></p>

<p><img src="assets/h-about.svg" height="40" alt="About Me" /></p>

I'm a full stack developer. I like starting from a workflow people already have, like a sales team answering quote requests by hand or a teacher running a quiz on paper, and turning it into software they'll actually keep using.

<table>
<tr>
<td width="50%" valign="top">

**What I do**

- Build across the stack: **React · TypeScript · Node · PostgreSQL (Supabase)** on **Cloudflare Workers**, plus **WordPress / WooCommerce** for business sites
- Keep the important rules on the server: grading, pricing and access live in the database behind row-level security, not in client code
- Work on the data side too: **reporting, BI and process optimization**

</td>
<td width="50%" valign="top">

**What I'm building now**

- An **AI agent harness** on top of Claude Code / OpenCode: shared `AGENTS.md` rules, reusable skills, subagents, long-term memory and guardrails, so coding agents follow the same conventions in every repo
- Going deeper into **system design** and **data modelling**

</td>
</tr>
</table>

**Ask me about** keeping a classroom of cheap laptops in sync with one server clock, or making AI coding agents follow your project's rules.

<p align="center"><img width="100%" src="assets/divider.svg" alt="" /></p>

<p><img src="assets/h-projects.svg" height="40" alt="Featured Projects" /></p>

<sub>All three are live in production. The source code is private, so each title card links to the running site.</sub>

<a href="https://flexiiform.vn/"><img width="100%" src="assets/p-flexiiform.svg" alt="Flexiiform - client project, live, flexiiform.vn" /></a>

Company website and product catalogue for a tensile-membrane canopy manufacturer. It runs in **five languages (VI / EN / KO / TH / ZH)** for customers across Asia, and every domain points to one main site so SEO isn't split across copies.

`WordPress` `WooCommerce` `PHP` `i18n (5 languages)`

<a href="https://glampingtent.vn/"><img width="100%" src="assets/p-wild-duck.svg" alt="Wild Duck Glamping Tent - client project, live, glampingtent.vn" /></a>

E-commerce catalogue for modular glamping tents sold to resorts and homestays, with five product categories and a full VI/EN storefront. Tents cost 160M–1.15B VND, too much for a normal cart checkout, so customers **request a quote** instead.

`WordPress` `WooCommerce` `PHP` `i18n (VI/EN)`

<a href="https://lophocbibo.cv/"><img width="100%" src="assets/p-lop-hoc-bi-bo.svg" alt="Lớp học Bi Bo - personal project, live, lophocbibo.cv" /></a>

A free web app that gives primary-school teachers more than one way to run a lesson. A teacher writes **one question set and plays it as five different mini-games**, either on each child's device or on a single classroom projector when there aren't enough devices. Children join with a PIN and their name, so they don't need accounts.

`React` `Vite` `Supabase (Postgres · Realtime · RLS)` `Cloudflare Workers` `Framer Motion`

<details>
<summary><b>How Lớp học Bi Bo stays in sync</b></summary>
<br>

- **The server decides everything.** Postgres functions grade the answers, and game phases follow server time, so a slow school laptop can't fall out of sync.
- **Only the teacher moves the game forward.** Children's devices never advance a phase on their own, even when the timer runs out.
- **Data stays small and short-lived.** Row-level security keeps each room's data to that room, and student records expire two hours after the room closes.

</details>

**Hackathon** · [Buy or Wait?](https://github.com/city314/hackerrank-orchestrate-september26-challenges-buy-or-wait): **Top 12% (352 / 3,062)** at [HackerRank Orchestrate](https://www.hackerrank.com/hackerrank-orchestrate-september26), a 24-hour AI engineering hackathon. An affordability agent where a deterministic simulator does the arithmetic and the LLM only reads untrusted messages and payslip photos.

`Python` `LLM agents` `Deterministic simulation`

<p align="center"><img width="100%" src="assets/divider.svg" alt="" /></p>

<p><img src="assets/h-stack.svg" height="40" alt="Tech Stack" /></p>

<table>
<tr><td><b>Frontend</b></td><td><img src="https://skillicons.dev/icons?i=react,ts,js,vite,bootstrap" height="36" alt="React, TypeScript, JavaScript, Vite, Bootstrap" /></td></tr>
<tr><td><b>Backend</b></td><td><img src="https://skillicons.dev/icons?i=nodejs,express,php,wordpress" height="36" alt="Node.js, Express, PHP, WordPress" /></td></tr>
<tr><td><b>Data</b></td><td><img src="https://skillicons.dev/icons?i=postgres,supabase,mongodb" height="36" alt="PostgreSQL, Supabase, MongoDB" /></td></tr>
<tr><td><b>Cloud & DevOps</b></td><td><img src="https://skillicons.dev/icons?i=cloudflare,vercel,aws,docker,githubactions" height="36" alt="Cloudflare, Vercel, AWS, Docker, GitHub Actions" /></td></tr>
<tr><td><b>Tools</b></td><td><img src="https://skillicons.dev/icons?i=git,postman" height="36" alt="Git, Postman" /></td></tr>
<tr><td><b>AI & Agents</b></td><td>
<img src="https://img.shields.io/badge/Claude_Code-7B61FF?style=flat-square&logo=claude&logoColor=white" alt="Claude Code" />
<img src="https://img.shields.io/badge/OpenCode-7B61FF?style=flat-square" alt="OpenCode" />
<img src="https://img.shields.io/badge/MCP-7B61FF?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP" />
<img src="https://img.shields.io/badge/Skills_%26_Subagents-7B61FF?style=flat-square" alt="Skills & Subagents" />
</td></tr>
</table>

<sub>Also: microservices & API gateways · Railway · Render · Cloudinary · DBeaver</sub>

<p align="center"><img width="100%" src="assets/divider.svg" alt="" /></p>

<p><img src="assets/h-stats.svg" height="40" alt="GitHub Stats" /></p>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=city314&theme=github_dark" /><img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=city314&theme=github" alt="GitHub profile summary" /></picture>
</p>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=city314&theme=github_dark" /><img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=city314&theme=github" alt="Repos per language" /></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=city314&theme=github_dark" /><img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=city314&theme=github" alt="Most commit language" /></picture>
</p>

<p align="center">
  <img width="100%" src="assets/footer.svg" alt="Thanks for stopping by! Press start to collaborate. Open to full stack, data engineering and AI tooling opportunities." />
</p>
