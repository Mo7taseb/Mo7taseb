<a id="top"></a>
<p align="center"><img src="assets/profile-hero.svg" alt="Momen Almohtaseb — full-stack software engineer. Selected builds: ACT ODR, VocTap, Lexxi, Manage Engine, Techno ERP, Leader Perfumes, Sanad, Sight" width="1100"></p>

<p align="center">
  <a href="https://solstudio.me"><img src="https://img.shields.io/badge/Portfolio-solstudio.me-111?style=for-the-badge" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/momenalmohtaseb"><img src="https://img.shields.io/badge/LinkedIn-momenalmohtaseb-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:mmuhtsb@gmail.com"><img src="https://img.shields.io/badge/Email-mmuhtsb%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

I build web products end to end: the interface people use, the API and database behind it, and the tests and deployment that keep it running. Most of my work is bilingual (Arabic RTL and English) and goes to real users. The eight projects below are in production, in a live demo, or built for a client or team. Their source code is private, so this page shows screenshots and explains what I built.

<table>
<tr>
<td width="33%" valign="top"><a href="#act"><img src="assets/projects/act/cover.jpg" alt="ACT ODR"></a><br><b>01 · ACT ODR</b><br><sub>Online dispute resolution, mediator training and a mediation-room simulator</sub></td>
<td width="33%" valign="top"><a href="#voctap"><img src="assets/projects/voctap/cover.jpg" alt="VocTap"></a><br><b>02 · VocTap</b><br><sub>Learn English from videos and web pages. I co-founded it</sub></td>
<td width="33%" valign="top"><a href="#lexxi"><img src="assets/projects/lexxi/cover.jpg" alt="Lexxi"></a><br><b>03 · Lexxi</b><br><sub>Turns a recorded consultation into an editable medical note, in Arabic or English</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="#manage-engine"><img src="assets/projects/manage-engine/cover.jpg" alt="Manage Engine"></a><br><b>04 · Manage Engine</b><br><sub>Endpoint and IT-operations management, built with a team</sub></td>
<td width="33%" valign="top"><a href="#techno-erp"><img src="assets/projects/techno-erp/cover.jpg" alt="Techno ERP"></a><br><b>05 · Techno ERP</b><br><sub>A live ERP for a workforce of 550+ employees</sub></td>
<td width="33%" valign="top"><a href="#perfumes"><img src="assets/projects/perfume-store/cover.jpg" alt="Leader Perfumes"></a><br><b>06 · Leader Perfumes</b><br><sub>An Arabic perfume storefront with an operations dashboard</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="#sanad"><img src="assets/projects/sanad/cover.jpg" alt="Sanad"></a><br><b>07 · Sanad</b><br><sub>Windows desktop software for gold and jewelry shops, in Arabic</sub></td>
<td width="33%" valign="top"><a href="#sight"><img src="assets/projects/sight/cover.jpg" alt="Sight"></a><br><b>08 · Sight</b><br><sub>A voice-first Android assistant for blind and low-vision people</sub></td>
<td width="33%" valign="top"><a href="#more-work"><img src="assets/more/cover.jpg" alt="More work: demo websites on desktop and mobile"></a><br><b>More work</b><br><sub>Eight Arabic-first demo websites and an AI team in a 3D office</sub></td>
</tr>
</table>

<a id="act"></a>

## ACT ODR — online dispute resolution and mediator training

Full-Stack Engineer · paid contract with ACT · Jun – Nov 2026 · live with real users · client source is private

<a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/cover.jpg"><img src="assets/projects/act/cover.jpg" alt="ACT ODR — online dispute resolution and mediator training cover"></a>

### 🎬 The 35-second film

<a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/act-film.mp4"><img src="assets/media/act-film.jpg" alt="Play the 35-second ACT ODR film" width="100%"></a>

### ⭐ The strongest part: the Mediation Room

<a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/act-mediation-room.mp4"><img src="assets/media/act-mediation-room.gif" alt="A live session from the &quot;apartment deposit&quot; training case: Sara (the tenant) and Abu Khaled (the landlord) react, the learner reads the room and picks what the mediator says next." width="100%"></a><br><sub>A live session from the "apartment deposit" training case: Sara (the tenant) and Abu Khaled (the landlord) react, the learner reads the room and picks what the mediator says next.</sub><br><sub><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/act-mediation-room.mp4"><b>▶ Watch it in full quality (MP4)</b></a></sub>

<table><tr><td width="50%" valign="top"><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/act-case-file.gif"><img src="assets/media/act-case-file.gif" alt="Before the session: the case file, with the lease, the move-in photos and the other evidence." width="100%"></a><br><sub>Before the session: the case file, with the lease, the move-in photos and the other evidence.</sub></td><td width="50%" valign="top"><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/act-course-builder.mp4"><img src="assets/media/act-course-builder.gif" alt="The course builder: a trainer creates a course, adds a unit and imports a Mediation Room scenario." width="100%"></a><br><sub>The course builder: a trainer creates a course, adds a unit and imports a Mediation Room scenario.</sub><br><sub><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/act-course-builder.mp4"><b>▶ Watch it in full quality (MP4)</b></a></sub></td></tr></table>

ODR by ACT is a bilingual (Arabic RTL / English) platform for ACT, a Palestinian non-governmental organisation in Beit Hanina, Jerusalem that works in mediation and arbitration. People can open a dispute and follow it, and trainees can take mediation and arbitration courses. The courses include quizzes, assignments and certificates, plus a **Mediation Room**: a simulated live session where the learner plays the mediator, reads how each party reacts, and picks what to say next. I wrote most of the code.

**What I built**

- **Learning platform:** course builder, lessons, quizzes, assignments, grading queue, attendance, calendar and meetings, PDF certificates and progress reports.
- **Mediation Room simulator:** illustrated parties whose mood changes as the session goes, a case file with evidence to review first, a tension meter, "read the room" body-language hints, timed choices, a coach who explains each choice, and a review afterwards.
- **Case management:** practice and real cases, case requests, mediator assignment, messaging, e-signed agreements and signed outcome documents.
- **Administration and security:** roles and invitations, an audit log, two-step sign-in for staff, antiforgery protection on every write, and HttpOnly cookie sessions.
- **Quality:** backend integration tests, an authorization matrix, and fuzz, load and browser suites that run against the full platform.

<img src="https://img.shields.io/badge/ASP.NET%20Core%2010-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="ASP.NET Core 10"> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white" alt="React"> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"> <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite"> <img src="https://img.shields.io/badge/GSAP-0AE448?style=flat-square&logo=greensock&logoColor=white" alt="GSAP"> <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright"> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">

<table>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/16b-mediation-room-parties.jpg"><img src="assets/projects/act/16b-mediation-room-parties.jpg" alt="Mediation room parties"></a><br><sub>Mediation room parties</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/16c-mediation-room-read-the-room.jpg"><img src="assets/projects/act/16c-mediation-room-read-the-room.jpg" alt="Mediation room read the room"></a><br><sub>Mediation room read the room</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/16d-mediation-room-coach.jpg"><img src="assets/projects/act/16d-mediation-room-coach.jpg" alt="Mediation room coach"></a><br><sub>Mediation room coach</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/15-mediation-room-case-file.jpg"><img src="assets/projects/act/15-mediation-room-case-file.jpg" alt="Mediation room case file"></a><br><sub>Mediation room case file</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/22b-course-builder-cover.jpg"><img src="assets/projects/act/22b-course-builder-cover.jpg" alt="Course builder cover"></a><br><sub>Course builder cover</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/01-landing-ar.jpg"><img src="assets/projects/act/01-landing-ar.jpg" alt="Landing (Arabic)"></a><br><sub>Landing (Arabic)</sub></td>
</tr>
</table>

<details>
<summary><b>More ACT ODR screens (24)</b></summary>
<br>

<table>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/02-landing-en.jpg"><img src="assets/projects/act/02-landing-en.jpg" alt="Landing (English)"></a><br><sub>Landing (English)</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/03-mediators.jpg"><img src="assets/projects/act/03-mediators.jpg" alt="Mediators"></a><br><sub>Mediators</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/04-start-a-dispute.jpg"><img src="assets/projects/act/04-start-a-dispute.jpg" alt="Start a dispute"></a><br><sub>Start a dispute</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/05-sign-in.jpg"><img src="assets/projects/act/05-sign-in.jpg" alt="Sign in"></a><br><sub>Sign in</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/06-learner-dashboard.jpg"><img src="assets/projects/act/06-learner-dashboard.jpg" alt="Learner dashboard"></a><br><sub>Learner dashboard</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/07-course-progress.jpg"><img src="assets/projects/act/07-course-progress.jpg" alt="Course progress"></a><br><sub>Course progress</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/08-certificates.jpg"><img src="assets/projects/act/08-certificates.jpg" alt="Certificates"></a><br><sub>Certificates</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/09-course-catalogue.jpg"><img src="assets/projects/act/09-course-catalogue.jpg" alt="Course catalogue"></a><br><sub>Course catalogue</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/10-training-cases.jpg"><img src="assets/projects/act/10-training-cases.jpg" alt="Training cases"></a><br><sub>Training cases</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/11-calendar.jpg"><img src="assets/projects/act/11-calendar.jpg" alt="Calendar"></a><br><sub>Calendar</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/12-learner-dashboard-en.jpg"><img src="assets/projects/act/12-learner-dashboard-en.jpg" alt="Learner dashboard (English)"></a><br><sub>Learner dashboard (English)</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/13-mediation-room-join.jpg"><img src="assets/projects/act/13-mediation-room-join.jpg" alt="Mediation room join"></a><br><sub>Mediation room join</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/14-mediation-room-intro.jpg"><img src="assets/projects/act/14-mediation-room-intro.jpg" alt="Mediation room intro"></a><br><sub>Mediation room intro</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/16-mediation-room-evidence.jpg"><img src="assets/projects/act/16-mediation-room-evidence.jpg" alt="Mediation room evidence"></a><br><sub>Mediation room evidence</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/17-admin-dashboard.jpg"><img src="assets/projects/act/17-admin-dashboard.jpg" alt="Admin dashboard"></a><br><sub>Admin dashboard</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/18-admin-people.jpg"><img src="assets/projects/act/18-admin-people.jpg" alt="Admin people"></a><br><sub>Admin people</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/19-admin-case-management.jpg"><img src="assets/projects/act/19-admin-case-management.jpg" alt="Admin case management"></a><br><sub>Admin case management</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/20-audit-log.jpg"><img src="assets/projects/act/20-audit-log.jpg" alt="Audit log"></a><br><sub>Audit log</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/21-security-settings.jpg"><img src="assets/projects/act/21-security-settings.jpg" alt="Security settings"></a><br><sub>Security settings</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/22-course-builder.jpg"><img src="assets/projects/act/22-course-builder.jpg" alt="Course builder"></a><br><sub>Course builder</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/22c-course-builder-content.jpg"><img src="assets/projects/act/22c-course-builder-content.jpg" alt="Course builder content"></a><br><sub>Course builder content</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/23-trainer-dashboard.jpg"><img src="assets/projects/act/23-trainer-dashboard.jpg" alt="Trainer dashboard"></a><br><sub>Trainer dashboard</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/24-grading.jpg"><img src="assets/projects/act/24-grading.jpg" alt="Grading"></a><br><sub>Grading</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/act/25-reports.jpg"><img src="assets/projects/act/25-reports.jpg" alt="Reports"></a><br><sub>Reports</sub></td>
</tr>
</table>

</details>

<sub>Screenshots come from a local copy with fictional test accounts and training cases. No real parties or cases are shown.</sub>

<p align="right"><a href="#top">↑ back to top</a></p>

<a id="voctap"></a>

## VocTap — learn English from what you watch

[voctap.com](https://www.voctap.com) · [watch the product demo](https://voctap.com/voctap-hero-demo.mp4) · co-founder · source is private

<a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/cover.jpg"><img src="assets/projects/voctap/cover.jpg" alt="VocTap — learn English from what you watch cover"></a>

### 🎬 The 58-second film

<a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/voctap-film.mp4"><img src="assets/media/voctap-film.jpg" alt="Play the 58-second VocTap film" width="100%"></a>

### ⭐ The strongest part: tap a word, get its meaning in this sentence

<a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/voctap-lookup.mp4"><img src="assets/media/voctap-lookup.gif" alt="VocTap on a TED talk about learning languages. Tap &quot;phrasebook&quot; and it explains the word in this sentence, in Arabic, with a definition and pictures. Tap &quot;mind&quot; and it recognises the phrase &quot;doesn't mind&quot; and explains that instead." width="100%"></a><br><sub>VocTap on a TED talk about learning languages. Tap "phrasebook" and it explains the word in this sentence, in Arabic, with a definition and pictures. Tap "mind" and it recognises the phrase "doesn't mind" and explains that instead.</sub><br><sub><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/voctap-lookup.mp4"><b>▶ Watch it in full quality (MP4)</b></a></sub>

### Then practise it

<a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/voctap-film.mp4"><img src="assets/media/voctap-practice.gif" alt="The same TED talk in the learning studio: type along with the speaker, write a line from dictation (a typo is flagged as you type), rebuild a sentence from word tiles, then the daily review card." width="100%"></a><br><sub>The same TED talk in the learning studio: type along with the speaker, write a line from dictation (a typo is flagged as you type), rebuild a sentence from word tiles, then the daily review card.</sub><br><sub><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/voctap-film.mp4"><b>▶ Watch it in full quality (MP4)</b></a></sub>

VocTap is a Chrome extension with a learner dashboard. Tap any word or phrase in a YouTube, Netflix or Udemy subtitle, or select it on a web page, and VocTap explains what it means in that sentence, in Arabic or English. It saves the word with its context, and spaced-repetition practice brings it back before you forget it. My co-founder and I built and run it together.

**What I built**

- **Chrome extension:** subtitle and web-page lookup, a context-aware explanation panel, saving words, and pronunciation.
- **Learning studio:** turns any video into exercises, line by line: watch, repeat aloud, type along, dictation, word bank and meaning, with speed and accuracy scoring.
- **Learner dashboard:** a daily three-minute review, dictionary, study mode, progress analytics, and spaced repetition.
- **Backend and billing:** APIs on Cloudflare Workers with a D1 database, an admin console, and subscription billing through Paddle.
- **Website:** bilingual Arabic/English marketing site with SEO landing pages, pricing and legal pages.

<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white" alt="React"> <img src="https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Workers"> <img src="https://img.shields.io/badge/D1-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="D1"> <img src="https://img.shields.io/badge/Chrome%20Extension-4285F4?style=flat-square&logo=googlechrome&logoColor=white" alt="Chrome Extension"> <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" alt="Vitest">

<table>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/25-practice-type-along.jpg"><img src="assets/projects/voctap/25-practice-type-along.jpg" alt="Practice type along"></a><br><sub>Practice type along</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/26-practice-dictation.jpg"><img src="assets/projects/voctap/26-practice-dictation.jpg" alt="Practice dictation"></a><br><sub>Practice dictation</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/27-practice-word-bank.jpg"><img src="assets/projects/voctap/27-practice-word-bank.jpg" alt="Practice word bank"></a><br><sub>Practice word bank</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/28-today-review.jpg"><img src="assets/projects/voctap/28-today-review.jpg" alt="Today review"></a><br><sub>Today review</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/24-lookup-phrase-context.jpg"><img src="assets/projects/voctap/24-lookup-phrase-context.jpg" alt="Lookup phrase context"></a><br><sub>Lookup phrase context</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/01-landing-ar.jpg"><img src="assets/projects/voctap/01-landing-ar.jpg" alt="Landing (Arabic)"></a><br><sub>Landing (Arabic)</sub></td>
</tr>
</table>

<details>
<summary><b>More VocTap screens (18)</b></summary>
<br>

<table>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/02-landing-en.jpg"><img src="assets/projects/voctap/02-landing-en.jpg" alt="Landing (English)"></a><br><sub>Landing (English)</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/03-difference.jpg"><img src="assets/projects/voctap/03-difference.jpg" alt="Difference"></a><br><sub>Difference</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/04-pricing.jpg"><img src="assets/projects/voctap/04-pricing.jpg" alt="Pricing"></a><br><sub>Pricing</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/05-how-it-works.jpg"><img src="assets/projects/voctap/05-how-it-works.jpg" alt="How it works"></a><br><sub>How it works</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/06-supported-platforms.jpg"><img src="assets/projects/voctap/06-supported-platforms.jpg" alt="Supported platforms"></a><br><sub>Supported platforms</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/07-learn-from-youtube.jpg"><img src="assets/projects/voctap/07-learn-from-youtube.jpg" alt="Learn from youtube"></a><br><sub>Learn from youtube</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/08-spaced-repetition.jpg"><img src="assets/projects/voctap/08-spaced-repetition.jpg" alt="Spaced repetition"></a><br><sub>Spaced repetition</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/09-landing-en-scroll.jpg"><img src="assets/projects/voctap/09-landing-en-scroll.jpg" alt="Landing (English) scroll"></a><br><sub>Landing (English) scroll</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/10-landing-en-scroll2.jpg"><img src="assets/projects/voctap/10-landing-en-scroll2.jpg" alt="Landing (English) scroll2"></a><br><sub>Landing (English) scroll2</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/11-extension-youtube-lookup.jpg"><img src="assets/projects/voctap/11-extension-youtube-lookup.jpg" alt="Extension youtube lookup"></a><br><sub>Extension youtube lookup</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/12-extension-webpage-lookup.jpg"><img src="assets/projects/voctap/12-extension-webpage-lookup.jpg" alt="Extension webpage lookup"></a><br><sub>Extension webpage lookup</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/13-practice-review-card.jpg"><img src="assets/projects/voctap/13-practice-review-card.jpg" alt="Practice review card"></a><br><sub>Practice review card</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/14-dashboard-progress.jpg"><img src="assets/projects/voctap/14-dashboard-progress.jpg" alt="Dashboard progress"></a><br><sub>Dashboard progress</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/15-dictionary-study-mode.jpg"><img src="assets/projects/voctap/15-dictionary-study-mode.jpg" alt="Dictionary study mode"></a><br><sub>Dictionary study mode</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/16-word-study-detail.jpg"><img src="assets/projects/voctap/16-word-study-detail.jpg" alt="Word study detail"></a><br><sub>Word study detail</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/21-lookup-context.jpg"><img src="assets/projects/voctap/21-lookup-context.jpg" alt="Lookup context"></a><br><sub>Lookup context</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/22-lookup-definition.jpg"><img src="assets/projects/voctap/22-lookup-definition.jpg" alt="Lookup definition"></a><br><sub>Lookup definition</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/voctap/23-lookup-images.jpg"><img src="assets/projects/voctap/23-lookup-images.jpg" alt="Lookup images"></a><br><sub>Lookup images</sub></td>
</tr>
</table>

</details>

<sub>The video is a public TED talk on YouTube. VocTap adds the subtitles, the transcript panel, the word panel and the practice modes on top of it.</sub>

<p align="right"><a href="#top">↑ back to top</a></p>

<a id="lexxi"></a>

## Lexxi — speak, and Lexxi writes the note

[Live demo](https://lexxi.vercel.app) · Full-Stack & AI Intern at Lexxi · source is private

<a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/lexxi/cover.jpg"><img src="assets/projects/lexxi/cover.jpg" alt="Lexxi — speak, and Lexxi writes the note cover"></a>

### 🎬 The 33-second film

<a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/lexxi-film.mp4"><img src="assets/media/lexxi-film.jpg" alt="Play the 33-second Lexxi film" width="100%"></a>

### ⭐ The strongest part: every sentence can be checked

<a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/lexxi-review.mp4"><img src="assets/media/lexxi-review.gif" alt="A sample visit becomes a note. &quot;Show source&quot; highlights the exact words in the transcript that each section came from. Lexxi lists what the visit did not mention, the doctor adds it, the Changes tab shows the edit, and the note is marked as reviewed." width="100%"></a><br><sub>A sample visit becomes a note. "Show source" highlights the exact words in the transcript that each section came from. Lexxi lists what the visit did not mention, the doctor adds it, the Changes tab shows the edit, and the note is marked as reviewed.</sub><br><sub><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/lexxi-review.mp4"><b>▶ Watch it in full quality (MP4)</b></a></sub>

Lexxi records or uploads a doctor–patient consultation in Arabic or English, transcribes it, and drafts a structured medical note from a template. The doctor then reviews, edits and approves it. Lexxi points out what the visit did not cover, such as allergies or family history, and keeps the transcript and every change beside the note. This portfolio version has a **new interface built from scratch**: Arabic and English with full RTL, light and dark themes, and layouts for phone and desktop.

**What I built**

- **Recording to note:** record, upload or paste a visit → Whisper transcription → an LLM drafts the note from the chosen template.
- **Review step:** a list of missing information, inline editing of each section, a change log and the transcript, and a "mark as reviewed" sign-off.
- **Templates and patients:** consultation, progress, SOAP and discharge templates, reusable snippets, and patient context for the draft.
- **Original client version:** I was the sole developer of the client's React/Vite + FastAPI build, which doctors tested.

<img src="https://img.shields.io/badge/Next.js%2015-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 15"> <img src="https://img.shields.io/badge/React%2019-20232A?style=flat-square&logo=react&logoColor=white" alt="React 19"> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/Whisper-412991?style=flat-square&logo=openai&logoColor=white" alt="Whisper"> <img src="https://img.shields.io/badge/Groq-F55036?style=flat-square" alt="Groq"> <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"> <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel">

<table>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/lexxi/02b-note-source-highlight.jpg"><img src="assets/projects/lexxi/02b-note-source-highlight.jpg" alt="Note source highlight"></a><br><sub>Note source highlight</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/lexxi/02d-note-missing-info.jpg"><img src="assets/projects/lexxi/02d-note-missing-info.jpg" alt="Note missing info"></a><br><sub>Note missing info</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/lexxi/02c-note-changes.jpg"><img src="assets/projects/lexxi/02c-note-changes.jpg" alt="Note changes"></a><br><sub>Note changes</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/lexxi/01-home-en.jpg"><img src="assets/projects/lexxi/01-home-en.jpg" alt="Home (English)"></a><br><sub>Home (English)</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/lexxi/08-home-ar-dark.jpg"><img src="assets/projects/lexxi/08-home-ar-dark.jpg" alt="Home (Arabic) dark"></a><br><sub>Home (Arabic) dark</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/lexxi/09-note-ar-dark.jpg"><img src="assets/projects/lexxi/09-note-ar-dark.jpg" alt="Note (Arabic) dark"></a><br><sub>Note (Arabic) dark</sub></td>
</tr>
</table>

<a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/lexxi/phones.jpg"><img src="assets/projects/lexxi/phones.jpg" alt="Lexxi on mobile" width="100%"></a>

<details>
<summary><b>More Lexxi screens (8)</b></summary>
<br>

<table>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/lexxi/00-before-redesign.png"><img src="assets/projects/lexxi/00-before-redesign.png" alt="Before redesign"></a><br><sub>Before redesign</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/lexxi/02-note-en.jpg"><img src="assets/projects/lexxi/02-note-en.jpg" alt="Note (English)"></a><br><sub>Note (English)</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/lexxi/03-note-en-full.jpg"><img src="assets/projects/lexxi/03-note-en-full.jpg" alt="Note (English) full"></a><br><sub>Note (English) full</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/lexxi/04-notes.jpg"><img src="assets/projects/lexxi/04-notes.jpg" alt="Notes"></a><br><sub>Notes</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/lexxi/05-patients.jpg"><img src="assets/projects/lexxi/05-patients.jpg" alt="Patients"></a><br><sub>Patients</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/lexxi/06-templates.jpg"><img src="assets/projects/lexxi/06-templates.jpg" alt="Templates"></a><br><sub>Templates</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/lexxi/07-settings.jpg"><img src="assets/projects/lexxi/07-settings.jpg" alt="Settings"></a><br><sub>Settings</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/lexxi/10-templates-ar-dark.jpg"><img src="assets/projects/lexxi/10-templates-ar-dark.jpg" alt="Templates (Arabic) dark"></a><br><sub>Templates (Arabic) dark</sub></td>
</tr>
</table>

</details>

<sub>The public demo is for synthetic or sample information only. It is not a medical device, and you should not enter real patient data.</sub>

<p align="right"><a href="#top">↑ back to top</a></p>

<a id="manage-engine"></a>

## Manage Engine — endpoint and IT-operations management

Full-Stack Software Engineer · team product (also called Sanad Engine) · [sanad.f9.sa](https://sanad.f9.sa/) · team source is private

<a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/cover.jpg"><img src="assets/projects/manage-engine/cover.jpg" alt="Manage Engine — endpoint and IT-operations management cover"></a>

### 🎬 The 33-second film

<a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/manage-engine-film.mp4"><img src="assets/media/manage-engine-film.jpg" alt="Play the 33-second Manage Engine film" width="100%"></a>

### ⭐ The strongest part: remote shell and remote screen, built from scratch

<a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/me-remote-shell.mp4"><img src="assets/media/me-remote-shell.gif" alt="A live PowerShell session on a server, opened from the browser: commands run on the device and the output streams back line by line." width="100%"></a><br><sub>A live PowerShell session on a server, opened from the browser: commands run on the device and the output streams back line by line.</sub><br><sub><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/me-remote-shell.mp4"><b>▶ Watch it in full quality (MP4)</b></a></sub>

<a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/11-remote-screen.jpg"><img src="assets/projects/manage-engine/11-remote-screen.jpg" alt="Remote screen session" width="100%"></a><br><sub>Remote screen: live view and control of a Windows laptop from the console.</sub>

### 📱 The mobile app

<a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/me-mobile.mp4"><img src="assets/media/me-mobile.gif" alt="From a push alert to a fixed server: open the device, see live CPU, hold to confirm a service restart, watch the PowerShell output stream back, and see the CPU fall." width="100%"></a><br><sub>From a push alert to a fixed server: open the device, see live CPU, hold to confirm a service restart, watch the PowerShell output stream back, and see the CPU fall.</sub><br><sub><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/me-mobile.mp4"><b>▶ Watch it in full quality (MP4)</b></a></sub>

<a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/mobile-1.jpg"><img src="assets/projects/manage-engine/mobile-1.jpg" alt="Sanad Engine mobile app: fleet overview, device live performance and a completed job" width="100%"></a>

<a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/mobile-2.jpg"><img src="assets/projects/manage-engine/mobile-2.jpg" alt="Sanad Engine mobile app: push alerts, hold-to-confirm, approvals and the Arabic interface" width="100%"></a>

A self-hosted platform that brings device discovery, agent deployment, remote access, software deployment, patching and IT workflows into one console. I work on it as part of the engineering team. It is a team product, not a solo project.

**What I built**

- **Remote access:** remote shell and remote screen sessions, built from scratch.
- **Discovery and agents:** Active Directory and network discovery with de-duplication, WinRM agent deployment, and the Windows agent's lifecycle and installer releases.
- **Console:** dashboard and design system, role-based access control, audit logs and reporting.
- **Mobile app:** a cross-platform Ionic app that gives administrators live device status and remote actions from their phones.

<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white" alt="React"> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"> <img src="https://img.shields.io/badge/Ionic-3880FF?style=flat-square&logo=ionic&logoColor=white" alt="Ionic"> <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright">

<table>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/03-dashboard.jpg"><img src="assets/projects/manage-engine/03-dashboard.jpg" alt="Dashboard"></a><br><sub>Dashboard</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/13-agent-deployment.jpg"><img src="assets/projects/manage-engine/13-agent-deployment.jpg" alt="Agent deployment"></a><br><sub>Agent deployment</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/14-patch-deployment.jpg"><img src="assets/projects/manage-engine/14-patch-deployment.jpg" alt="Patch deployment"></a><br><sub>Patch deployment</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/07-device-detail.jpg"><img src="assets/projects/manage-engine/07-device-detail.jpg" alt="Device detail"></a><br><sub>Device detail</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/08-device-live-performance.jpg"><img src="assets/projects/manage-engine/08-device-live-performance.jpg" alt="Device live performance"></a><br><sub>Device live performance</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/18-roles-rbac.jpg"><img src="assets/projects/manage-engine/18-roles-rbac.jpg" alt="Roles RBAC"></a><br><sub>Roles RBAC</sub></td>
</tr>
</table>

<details>
<summary><b>More Manage Engine screens (12)</b></summary>
<br>

<table>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/01-dashboard-anonymized.png"><img src="assets/projects/manage-engine/01-dashboard-anonymized.png" alt="Dashboard anonymized"></a><br><sub>Dashboard anonymized</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/02-software-library.png"><img src="assets/projects/manage-engine/02-software-library.png" alt="Software library"></a><br><sub>Software library</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/04-dashboard-attention.jpg"><img src="assets/projects/manage-engine/04-dashboard-attention.jpg" alt="Dashboard attention"></a><br><sub>Dashboard attention</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/05-devices.jpg"><img src="assets/projects/manage-engine/05-devices.jpg" alt="Devices"></a><br><sub>Devices</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/06-devices-approvals.jpg"><img src="assets/projects/manage-engine/06-devices-approvals.jpg" alt="Devices approvals"></a><br><sub>Devices approvals</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/09-remote-shell.jpg"><img src="assets/projects/manage-engine/09-remote-shell.jpg" alt="Remote shell"></a><br><sub>Remote shell</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/10-remote-shell-run-as.jpg"><img src="assets/projects/manage-engine/10-remote-shell-run-as.jpg" alt="Remote shell run as"></a><br><sub>Remote shell run as</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/11-remote-screen.jpg"><img src="assets/projects/manage-engine/11-remote-screen.jpg" alt="Remote screen"></a><br><sub>Remote screen</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/12-ad-discovery.jpg"><img src="assets/projects/manage-engine/12-ad-discovery.jpg" alt="AD discovery"></a><br><sub>AD discovery</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/15-patch-dashboard.jpg"><img src="assets/projects/manage-engine/15-patch-dashboard.jpg" alt="Patch dashboard"></a><br><sub>Patch dashboard</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/16-audit-log.jpg"><img src="assets/projects/manage-engine/16-audit-log.jpg" alt="Audit log"></a><br><sub>Audit log</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/manage-engine/17-users.jpg"><img src="assets/projects/manage-engine/17-users.jpg" alt="Users"></a><br><sub>Users</sub></td>
</tr>
</table>

</details>

<sub>Screens from the real console running locally, with a fictional company and devices served as sample data (no customer data). The two "anonymized" screens are from an earlier development preview. The mobile screens and clip are illustrative recreations in the console's own design (colours, fonts, icons and wording) with the same fictional company.</sub>

<p align="right"><a href="#top">↑ back to top</a></p>

<a id="techno-erp"></a>

## Techno ERP — operations at workforce scale

Full-Stack Engineer · one of three core engineers · [techno-erp.com](https://www.techno-erp.com/) · client source is private

<a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/techno-erp/cover.jpg"><img src="assets/projects/techno-erp/cover.jpg" alt="Techno ERP — operations at workforce scale cover"></a>

### ⭐ The strongest part: attendance that only counts on site

<a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/erp-gps-attendance.mp4"><img src="assets/media/erp-gps-attendance.gif" alt="Each project has a site and a radius. Workers check in from their phones, and a check-in counts only when it comes from inside the radius. A check-in from 412 m away is rejected and shown on the map." width="100%"></a><br><sub>Each project has a site and a radius. Workers check in from their phones, and a check-in counts only when it comes from inside the radius. A check-in from 412 m away is rejected and shown on the map.</sub><br><sub><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/erp-gps-attendance.mp4"><b>▶ Watch it in full quality (MP4)</b></a></sub>

A live, multi-tenant ERP that runs HR, projects, payroll, accounting, CRM and inventory for a Saudi business with a workforce of 550+ employees. Three of us built it from the ground up, and I worked end to end on key modules, not only the interface.

**What I built**

- **GPS attendance:** every project has a configured radius, and a worker can check in only from inside it.
- **HR and payroll:** employees, approvals, payroll runs and attendance analytics.
- **Security:** stronger role permissions and login-session protection.

<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"> <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"> <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">

<table>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/techno-erp/04-gps-attendance-radius.jpg"><img src="assets/projects/techno-erp/04-gps-attendance-radius.jpg" alt="GPS attendance radius"></a><br><sub>GPS attendance radius</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/techno-erp/03-dashboard.jpg"><img src="assets/projects/techno-erp/03-dashboard.jpg" alt="Dashboard"></a><br><sub>Dashboard</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/techno-erp/05-payroll-run.jpg"><img src="assets/projects/techno-erp/05-payroll-run.jpg" alt="Payroll run"></a><br><sub>Payroll run</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/techno-erp/06-approvals.jpg"><img src="assets/projects/techno-erp/06-approvals.jpg" alt="Approvals"></a><br><sub>Approvals</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/techno-erp/07-permissions-and-sessions.jpg"><img src="assets/projects/techno-erp/07-permissions-and-sessions.jpg" alt="Permissions and sessions"></a><br><sub>Permissions and sessions</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/techno-erp/02-attendance-analytics-sanitized.png"><img src="assets/projects/techno-erp/02-attendance-analytics-sanitized.png" alt="Attendance analytics sanitized"></a><br><sub>Attendance analytics sanitized</sub></td>
</tr>
</table>

<a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/techno-erp/phones.jpg"><img src="assets/projects/techno-erp/phones.jpg" alt="Techno ERP on mobile" width="100%"></a>

<details>
<summary><b>More Techno ERP screens (1)</b></summary>
<br>

<table>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/techno-erp/01-dashboard-sanitized.png"><img src="assets/projects/techno-erp/01-dashboard-sanitized.png" alt="Dashboard sanitized"></a><br><sub>Dashboard sanitized</sub></td>
</tr>
</table>

</details>

<sub>The two "sanitized" screens come from the live system with identifiers and figures removed. The other screens are illustrative recreations in the same design with fictional sample data: no real employees, salaries or sites. Satellite imagery © Esri.</sub>

<p align="right"><a href="#top">↑ back to top</a></p>

<a id="perfumes"></a>

## Leader Perfumes — Arabic e-commerce storefront

Client project · storefront and operations dashboard · source is private

<a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/perfume-store/cover.jpg"><img src="assets/projects/perfume-store/cover.jpg" alt="Leader Perfumes — Arabic e-commerce storefront cover"></a>

### ⭐ The strongest part: a fast, Arabic-first shop

<a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/perfumes-shop.mp4"><img src="assets/media/perfumes-shop.gif" alt="From the home page to a product, into the cart and on to the cart page." width="100%"></a><br><sub>From the home page to a product, into the cart and on to the cart page.</sub><br><sub><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/perfumes-shop.mp4"><b>▶ Watch it in full quality (MP4)</b></a></sub>

An Arabic-first perfume store: browse by brand, category or collection, search across Arabic and English names, keep a wishlist, add to the cart, check out, and follow the order live. Behind it is an operations dashboard for products and variants, inventory, orders, customers, banners and analytics, with an audit trail.

**What I built**

- **Storefront:** fuzzy search that works across Arabic and English spellings, filters, product variants and sizes, and WhatsApp ordering.
- **Orders:** checkout with delivery zones, and live order tracking that updates without a page refresh.
- **Operations:** catalog, inventory, orders and customers, plus analytics and an audit log for every admin action.
- **Quality:** Playwright end-to-end tests, structured data for SEO, and a mobile-first layout.

<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"> <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"> <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright">

<table>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/perfume-store/01-home.jpg"><img src="assets/projects/perfume-store/01-home.jpg" alt="Home"></a><br><sub>Home</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/perfume-store/07-product.jpg"><img src="assets/projects/perfume-store/07-product.jpg" alt="Product"></a><br><sub>Product</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/perfume-store/04-category.jpg"><img src="assets/projects/perfume-store/04-category.jpg" alt="Category"></a><br><sub>Category</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/perfume-store/02-home-collections.jpg"><img src="assets/projects/perfume-store/02-home-collections.jpg" alt="Home collections"></a><br><sub>Home collections</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/perfume-store/11-cart.jpg"><img src="assets/projects/perfume-store/11-cart.jpg" alt="Cart"></a><br><sub>Cart</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/perfume-store/12-checkout.jpg"><img src="assets/projects/perfume-store/12-checkout.jpg" alt="Checkout"></a><br><sub>Checkout</sub></td>
</tr>
</table>

<a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/perfume-store/phones.jpg"><img src="assets/projects/perfume-store/phones.jpg" alt="Leader Perfumes on mobile" width="100%"></a>

<details>
<summary><b>More Leader Perfumes screens (6)</b></summary>
<br>

<table>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/perfume-store/03-home-brands.jpg"><img src="assets/projects/perfume-store/03-home-brands.jpg" alt="Home brands"></a><br><sub>Home brands</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/perfume-store/05-brands.jpg"><img src="assets/projects/perfume-store/05-brands.jpg" alt="Brands"></a><br><sub>Brands</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/perfume-store/06-brand-page.jpg"><img src="assets/projects/perfume-store/06-brand-page.jpg" alt="Brand page"></a><br><sub>Brand page</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/perfume-store/08-best-sellers.jpg"><img src="assets/projects/perfume-store/08-best-sellers.jpg" alt="Best sellers"></a><br><sub>Best sellers</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/perfume-store/09-search.jpg"><img src="assets/projects/perfume-store/09-search.jpg" alt="Search"></a><br><sub>Search</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/perfume-store/10-added-to-cart.jpg"><img src="assets/projects/perfume-store/10-added-to-cart.jpg" alt="Added to cart"></a><br><sub>Added to cart</sub></td>
</tr>
</table>

</details>

<p align="right"><a href="#top">↑ back to top</a></p>

<a id="sanad"></a>

## Sanad — software for gold and jewelry shops

Built end to end · Windows desktop app with a licensing dashboard · source is private

<a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/sanad/cover.jpg"><img src="assets/projects/sanad/cover.jpg" alt="Sanad — software for gold and jewelry shops cover"></a>

### ⭐ The strongest part: a full sale, from scan to printed invoice

<a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/sanad-invoice.mp4"><img src="assets/media/sanad-invoice.gif" alt="Items are scanned in and the totals update, old gold is taken as part payment, the rest is split between cash and card, and the saved invoice prints with a paid stamp." width="100%"></a><br><sub>Items are scanned in and the totals update, old gold is taken as part payment, the rest is split between cash and card, and the saved invoice prints with a paid stamp.</sub><br><sub><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/sanad-invoice.mp4"><b>▶ Watch it in full quality (MP4)</b></a></sub>

An Arabic desktop system for gold and jewelry shops. Every sale, purchase and payment is karat-aware: weights convert to a common fineness, gold and cash balances are kept side by side, and old gold can be taken in as payment. Around the invoice sit stocktaking by barcode and RFID, account ledgers, daily gold prices, printed reports and add-on plugins.

**What I built**

- **Sales invoices:** items scanned in by barcode, karat, weight and workmanship per line, old-gold exchange, split cash and card payments, and running gold and cash balances.
- **Stock:** a stocktake screen that reads barcodes and RFID tags and shows what is still unread.
- **Accounts and reports:** customer ledgers in both weight and money, a reports hub, and print-ready A4 reports.
- **Delivery:** the Sanad rebrand and Arabic interface, a Windows installer, plugin licensing and a web dashboard for licences and releases.

<img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#"> <img src="https://img.shields.io/badge/.NET%20Framework-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET Framework"> <img src="https://img.shields.io/badge/WPF-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="WPF"> <img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white" alt="SQL Server"> <img src="https://img.shields.io/badge/Entity%20Framework-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="Entity Framework"> <img src="https://img.shields.io/badge/WiX-3C3C3C?style=flat-square" alt="WiX"> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white" alt="React"> <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase">

<table>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/sanad/02-sales-invoice.jpg"><img src="assets/projects/sanad/02-sales-invoice.jpg" alt="Sales invoice"></a><br><sub>Sales invoice</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/sanad/01-dashboard.jpg"><img src="assets/projects/sanad/01-dashboard.jpg" alt="Dashboard"></a><br><sub>Dashboard</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/sanad/03-barcode-inventory.jpg"><img src="assets/projects/sanad/03-barcode-inventory.jpg" alt="Barcode inventory"></a><br><sub>Barcode inventory</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/sanad/04-account-ledger.jpg"><img src="assets/projects/sanad/04-account-ledger.jpg" alt="Account ledger"></a><br><sub>Account ledger</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/sanad/07-printed-report.jpg"><img src="assets/projects/sanad/07-printed-report.jpg" alt="Printed report"></a><br><sub>Printed report</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/sanad/05-day-prices.jpg"><img src="assets/projects/sanad/05-day-prices.jpg" alt="Day prices"></a><br><sub>Day prices</sub></td>
</tr>
</table>

<details>
<summary><b>More Sanad screens (2)</b></summary>
<br>

<table>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/sanad/06-reports-hub.jpg"><img src="assets/projects/sanad/06-reports-hub.jpg" alt="Reports hub"></a><br><sub>Reports hub</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/sanad/08-plugins-backup.jpg"><img src="assets/projects/sanad/08-plugins-backup.jpg" alt="Plugins backup"></a><br><sub>Plugins backup</sub></td>
</tr>
</table>

</details>

<sub>Sanad is a Windows desktop app, so these screens are recreations in its real design (layouts, colours, fonts and icons from the app) with fictional sample data: no real customers, prices or shops. Amounts are in dinars.</sub>

<p align="right"><a href="#top">↑ back to top</a></p>

<a id="sight"></a>

## Sight — point the camera, hear the world

Graduation project · built with a team of three · Android app source is private · [Project page](https://mo7taseb.github.io/Sight/)

<a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/sight/cover.jpg"><img src="assets/projects/sight/cover.jpg" alt="Sight — point the camera, hear the world cover"></a>

### ⭐ The strongest part: five things it does, hands-free

<a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/sight-demo.mp4"><img src="assets/media/sight-demo.gif" alt="A real screen recording from the app (Arabic interface): a voice command, reading a printed page, describing the scene, recognising banknotes, and walking through a room." width="100%"></a><br><sub>A real screen recording from the app (Arabic interface): a voice command, reading a printed page, describing the scene, recognising banknotes, and walking through a room.</sub><br><sub><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/media/sight-demo.mp4"><b>▶ Watch it in full quality (MP4)</b></a></sub>

<a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/sight/sight-1.jpg"><img src="assets/projects/sight/sight-1.jpg" alt="Sight reads printed text and describes the scene" width="100%"></a>
<a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/sight/sight-2.jpg"><img src="assets/projects/sight/sight-2.jpg" alt="Sight home, banknote recognition, navigation and people screens" width="100%"></a>

Sight is a voice-first Android assistant for blind and low-vision people. Point the phone, or a small camera clipped onto any pair of glasses, and Sight reads text aloud, describes the scene, recognises banknotes and faces, and warns about obstacles. The whole app can be run by voice. Core features run on the device and keep working offline; an online AI layer adds richer descriptions and follow-up questions. It was tested with about 30 blind and low-vision people, including children.

**What I built**

- **Reading:** text recognition (OCR) that reads printed pages aloud in Arabic or English, with playback speed, text size and saving.
- **Money:** a currency-recognition model that names several banknotes in one frame.
- **Seeing:** scene description, on the device and through online AI, and "Ask about image" with follow-up questions.
- **Getting around:** offline navigation that describes the room ahead.
- **Control and safety:** voice commands for the whole app, and an SOS that sends a photo to a trusted contact.

<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin"> <img src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose"> <img src="https://img.shields.io/badge/CameraX-3DDC84?style=flat-square&logo=android&logoColor=white" alt="CameraX"> <img src="https://img.shields.io/badge/TensorFlow%20Lite-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow Lite"> <img src="https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=mediapipe&logoColor=white" alt="MediaPipe"> <img src="https://img.shields.io/badge/Tesseract%20OCR-3C3C3C?style=flat-square" alt="Tesseract OCR"> <img src="https://img.shields.io/badge/Room%20%2B%20SQLCipher-3DDC84?style=flat-square&logo=sqlite&logoColor=white" alt="Room + SQLCipher"> <img src="https://img.shields.io/badge/Gemini%20API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini API">

<details>
<summary><b>More Sight screens (7)</b></summary>
<br>

<table>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/sight/01-voice-home.jpg"><img src="assets/projects/sight/01-voice-home.jpg" alt="Voice home"></a><br><sub>Voice home</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/sight/02-read-text-camera.jpg"><img src="assets/projects/sight/02-read-text-camera.jpg" alt="Read text camera"></a><br><sub>Read text camera</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/sight/03-extracted-text.jpg"><img src="assets/projects/sight/03-extracted-text.jpg" alt="Extracted text"></a><br><sub>Extracted text</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/sight/04-scene-description.jpg"><img src="assets/projects/sight/04-scene-description.jpg" alt="Scene description"></a><br><sub>Scene description</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/sight/05-banknote-recognition.jpg"><img src="assets/projects/sight/05-banknote-recognition.jpg" alt="Banknote recognition"></a><br><sub>Banknote recognition</sub></td>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/sight/06-navigation-warning.jpg"><img src="assets/projects/sight/06-navigation-warning.jpg" alt="Navigation warning"></a><br><sub>Navigation warning</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/projects/sight/07-people-and-faces.jpg"><img src="assets/projects/sight/07-people-and-faces.jpg" alt="People and faces"></a><br><sub>People and faces</sub></td>
</tr>
</table>

</details>

<sub>The clip is a real screen recording from the app, sped up in places and shown in a phone frame. The phone images are real app screenshots; only the phone status bar was replaced. The "What I built" list covers my own parts; face recognition and obstacle detection were built by teammates.</sub>

<p align="right"><a href="#top">↑ back to top</a></p>

## More work

<a id="websites"></a>

### 🌐 Websites and landing pages

<a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/more/websites/cover.jpg"><img src="assets/more/websites/cover.jpg" alt="Eight Arabic-first demo websites on laptops" width="100%"></a>

Eight demo sites I built with Claude Code as examples for IN²A Systems' "Build projects with AI" course ads. Each one has its own brand, Arabic RTL layout, scroll animations and a working interaction (a booking, a cart, a QR order, a reminder), and each works on a phone.

<table>
<tr><td width="50%" valign="top"><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/more/websites/ibtisama-scroll.gif"><img src="assets/more/websites/ibtisama-scroll.gif" alt="Ibtisama website scrolling on a laptop" width="100%"></a><br><b>Ibtisama</b><br><sub>Dental clinic: services that open up, and online booking with a confirmation</sub></td><td width="50%" valign="top"><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/more/websites/sukkara-scroll.gif"><img src="assets/more/websites/sukkara-scroll.gif" alt="Sukkara website scrolling on a laptop" width="100%"></a><br><b>Sukkara</b><br><sub>Home sweets shop: products into the cart, and an Eid box you size yourself</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/more/websites/masar-scroll.gif"><img src="assets/more/websites/masar-scroll.gif" alt="Masar Motors website scrolling on a laptop" width="100%"></a><br><b>Masar Motors</b><br><sub>Car dealership: a sideways-scrolling showroom and a test-drive booking</sub></td><td width="50%" valign="top"><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/more/websites/layan-scroll.gif"><img src="assets/more/websites/layan-scroll.gif" alt="Layan Haddad website scrolling on a laptop" width="100%"></a><br><b>Layan Haddad</b><br><sub>Interior designer portfolio: an arch that flips between projects</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/more/websites/habba-scroll.gif"><img src="assets/more/websites/habba-scroll.gif" alt="Habba website scrolling on a laptop" width="100%"></a><br><b>Habba</b><br><sub>Specialty coffee: a QR menu where table 7 builds an order</sub></td><td width="50%" valign="top"><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/more/websites/kheet-scroll.gif"><img src="assets/more/websites/kheet-scroll.gif" alt="Kheet website scrolling on a laptop" width="100%"></a><br><b>Kheet</b><br><sub>Modest fashion: a thread that draws itself, a lookbook and a fabric magnifier</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/more/websites/nabd-scroll.gif"><img src="assets/more/websites/nabd-scroll.gif" alt="Nabd website scrolling on a laptop" width="100%"></a><br><b>Nabd</b><br><sub>Women's fitness coach: a heartbeat line and a session-booking app</sub></td><td width="50%" valign="top"><a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/more/websites/dawak-scroll.gif"><img src="assets/more/websites/dawak-scroll.gif" alt="Dawak website scrolling on a laptop" width="100%"></a><br><b>Dawak</b><br><sub>Pharmacy: dose reminders and a live delivery tracker</sub></td></tr>
</table>

**On a phone**

<a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/more/websites/mobile-1.gif"><img src="assets/more/websites/mobile-1.gif" alt="Ibtisama, Sukkara, Masar Motors and Layan Haddad scrolling on phones" width="100%"></a>
<a href="https://github.com/Mo7taseb/Mo7taseb/blob/main/assets/more/websites/mobile-2.gif"><img src="assets/more/websites/mobile-2.gif" alt="Habba, Kheet, Nabd and Dawak scrolling on phones" width="100%"></a>

<details>
<summary><b>Each site in sections (8)</b></summary>
<br>

<table>
<tr><td width="25%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/more/websites/ibtisama-cascade-dark.jpg"><img src="assets/more/websites/ibtisama-cascade-dark.jpg" alt="Ibtisama sections and phone view"></a><br><sub>Ibtisama</sub></td><td width="25%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/more/websites/sukkara-cascade-dark.jpg"><img src="assets/more/websites/sukkara-cascade-dark.jpg" alt="Sukkara sections and phone view"></a><br><sub>Sukkara</sub></td><td width="25%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/more/websites/masar-cascade-dark.jpg"><img src="assets/more/websites/masar-cascade-dark.jpg" alt="Masar Motors sections and phone view"></a><br><sub>Masar Motors</sub></td><td width="25%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/more/websites/layan-cascade-dark.jpg"><img src="assets/more/websites/layan-cascade-dark.jpg" alt="Layan Haddad sections and phone view"></a><br><sub>Layan Haddad</sub></td></tr>
<tr><td width="25%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/more/websites/habba-cascade-dark.jpg"><img src="assets/more/websites/habba-cascade-dark.jpg" alt="Habba sections and phone view"></a><br><sub>Habba</sub></td><td width="25%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/more/websites/kheet-cascade-dark.jpg"><img src="assets/more/websites/kheet-cascade-dark.jpg" alt="Kheet sections and phone view"></a><br><sub>Kheet</sub></td><td width="25%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/more/websites/nabd-cascade-dark.jpg"><img src="assets/more/websites/nabd-cascade-dark.jpg" alt="Nabd sections and phone view"></a><br><sub>Nabd</sub></td><td width="25%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/more/websites/dawak-cascade-dark.jpg"><img src="assets/more/websites/dawak-cascade-dark.jpg" alt="Dawak sections and phone view"></a><br><sub>Dawak</sub></td></tr>
</table>

</details>

<sub>Every business, name, price and phone number here is fictional. Product and people photos were generated with AI; all Arabic text is real HTML.</sub>

<a id="ai-office"></a>

### 🤖 An AI team in a 3D office

<a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/more/ai-office/office-1.jpg"><img src="assets/more/ai-office/office-1.jpg" alt="A 3D office with six AI employees at their desks" width="100%"></a>

<table><tr>
<td width="50%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/more/ai-office/office-2.jpg"><img src="assets/more/ai-office/office-2.jpg" alt="The web developer agent's card with work waiting for approval"></a><br><sub>Open an employee: their task, the work they handed in, and Approve / Notes / Reject</sub></td>
<td width="50%" valign="top"><a href="https://raw.githubusercontent.com/Mo7taseb/Mo7taseb/main/assets/more/ai-office/office-3.jpg"><img src="assets/more/ai-office/office-3.jpg" alt="The office at night"></a><br><sub>Night mode</sub></td>
</tr></table>

A marketing team made of six Claude Code agents, each with a role: chief of staff, content, social media, sales, market research and web. I give one a task from the office; a small Node server runs that agent, shows its steps live, and nothing goes out until I approve it. Built for IN²A Systems.

<p align="right"><a href="#top">↑ back to top</a></p>

## Toolbox

<p>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript"> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"> <img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#"><br>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white" alt="React"> <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"> <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"> <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite"><br>
<img src="https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="ASP.NET Core"> <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"> <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django"> <img src="https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Workers"><br>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"> <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase"> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"> <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright"> <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel">
</p>

<sub>I'm happy to walk through any of these projects and my technical decisions in an interview, without sharing client or team code.</sub>
