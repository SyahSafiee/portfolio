# Portfolio — Compiled Source

Compiled export of the full project source for sharing/review. Generated from the working
tree of the `portfolio` repo (deployed at syahiransafiee-portfolio.vercel.app).

## Project structure

```
portfolio/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── main.js
└── assets/
    ├── syahiran_passport.png
    ├── MUHAMMAD SYAHIRAN MOHD SAFIEE_RESUME.pdf
    └── Muhammad_Syahiran_Resume_2026.pdf
```

(Binary files — the photo and the two resume PDFs — are not included below, only referenced
by their paths above.)

---

## `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Portfolio of Muhammad Syahiran — Software Engineer & Web Developer specializing in Laravel, full-stack development, and mobile apps." />
  <title>Muhammad Syahiran | Software Engineer & Web Developer</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:ital,opsz,wght@0,9..40,400;0,9..40,500;0,9..40,600;0,9..40,700;1,9..40,400&family=Syne:wght@600;700;800&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="css/styles.css" />
</head>
<body>
  <a class="skip-link" href="#main">Skip to content</a>

  <header class="site-header" id="top">
    <nav class="nav container" aria-label="Main navigation">
      <a class="logo" href="#top">MS<span class="logo-dot">.</span></a>
      <button class="nav-toggle" type="button" aria-expanded="false" aria-controls="nav-menu" aria-label="Open menu">
        <span></span><span></span><span></span>
      </button>
      <ul class="nav-links" id="nav-menu">
        <li><a href="#about">About</a></li>
        <li><a href="#education">Education</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#experience">Experience</a></li>
        <li><a href="#skills">Skills</a></li>
        <li><a href="#activities">Activities</a></li>
        <li><a href="#contact" class="nav-cta">Contact</a></li>
      </ul>
    </nav>
  </header>

  <main id="main">
    <section class="hero">
      <div class="hero-bg" aria-hidden="true"></div>
      <div class="container hero-inner hero-layout">
        <div class="hero-content">
          <p class="hero-eyebrow">Final-year Netcentric Computing · UiTM Perlis</p>
          <h1 class="hero-title">
            Muhammad Syahiran<br />
            <span class="hero-highlight">Bin Mohd Safice @ Mohd Safiee</span>
          </h1>
          <p class="hero-tagline">
            Aspiring Software Engineer &amp; Web Developer — Laravel, full-stack systems, and mobile solutions.
          </p>
          <div class="hero-stats">
            <div class="stat">
              <span class="stat-value">3.7</span>
              <span class="stat-label">Degree CGPA</span>
            </div>
            <div class="stat">
              <span class="stat-value">3.47</span>
              <span class="stat-label">Diploma CGPA</span>
            </div>
            <div class="stat">
              <span class="stat-value">Sep–Dec</span>
              <span class="stat-label">2026 Internship</span>
            </div>
          </div>
          <div class="hero-actions">
            <a href="#projects" class="btn btn-primary">View projects</a>
            <a href="assets/MUHAMMAD SYAHIRAN MOHD SAFIEE_RESUME.pdf" class="btn btn-outline" download>Download resume</a>
          </div>
          <div class="hero-social">
            <a href="https://github.com/SyahSafiee" target="_blank" rel="noopener noreferrer" aria-label="GitHub">GitHub</a>
            <a href="https://www.linkedin.com/in/muhammadsyahiran19/" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn">LinkedIn</a>
            <a href="mailto:syahiransafiee19@gmail.com" aria-label="Email">Email</a>
          </div>
        </div>
        <figure class="hero-portrait">
          <div class="hero-portrait-frame" aria-hidden="true">
            <span class="hero-portrait-ring"></span>
            <span class="hero-portrait-corner hero-portrait-corner--tl"></span>
            <span class="hero-portrait-corner hero-portrait-corner--br"></span>
          </div>
          <img
            src="assets/syahiran_passport.png"
            alt="Portrait of Muhammad Syahiran"
            width="340"
            height="425"
            loading="eager"
            decoding="async"
          />
          <figcaption class="hero-portrait-badge">
            <span class="hero-portrait-status" aria-hidden="true"></span>
            Open for internship · 2026
          </figcaption>
        </figure>
      </div>
    </section>

    <section class="section" id="about">
      <div class="container">
        <h2 class="section-title">About</h2>
        <div class="about-grid">
          <figure class="about-portrait">
            <img
              src="assets/syahiran_passport.png"
              alt=""
              width="200"
              height="250"
              loading="lazy"
              decoding="async"
            />
          </figure>
          <div class="about-copy">
          <p class="lead">
            I specialize in full-stack development, Laravel, and API integration. As a final-year Netcentric Computing student with hands-on experience building scalable web applications and mobile solutions, I lead technical projects, optimize MySQL databases, and work in Agile teams.
          </p>
          <p>
            I am seeking a technical internship from <strong>September to December 2026</strong> to apply my expertise in network-based systems and mobile application development.
          </p>
          <ul class="about-details">
            <li>
              <span class="detail-label">Location</span>
              70 Kampung Tetambah, Manir, 21200 Kuala Terengganu, Terengganu
            </li>
            <li>
              <span class="detail-label">Phone</span>
              <a href="tel:+60199855902">019-985 5902</a>
            </li>
            <li>
              <span class="detail-label">Email</span>
              <a href="mailto:syahiransafiee19@gmail.com">syahiransafiee19@gmail.com</a>
            </li>
          </ul>
          </div>
        </div>
      </div>
    </section>

    <section class="section section-alt" id="education">
      <div class="container">
        <h2 class="section-title">Education</h2>
        <div class="timeline">
          <article class="timeline-item">
            <div class="timeline-meta">
              <time datetime="2024-04">Apr 2024 — Present</time>
              <span class="badge">CGPA 3.71</span>
            </div>
            <h3>Bachelor of Computer Science (Hons.) Netcentric Computing</h3>
            <p class="timeline-place">Universiti Teknologi MARA (UiTM) Cawangan Perlis</p>
            <p>Key coursework: Mobile Application Development, Web Development, Digital Forensics, Network Design and Analysis.</p>
          </article>
          <article class="timeline-item">
            <div class="timeline-meta">
              <time datetime="2021-08/2024-03">Aug 2021 — Mar 2024</time>
              <span class="badge">CGPA 3.47</span>
            </div>
            <h3>Diploma in Mathematical Science</h3>
            <p class="timeline-place">Universiti Teknologi MARA (UiTM) Cawangan Kelantan</p>
            <p>Key coursework: Pure &amp; Applied Mathematics, Statistics &amp; Analytics, Computing &amp; Operations.</p>
          </article>
          <article class="timeline-item">
            <div class="timeline-meta">
              <time datetime="2020">2020</time>
              <span class="badge">5A 6B</span>
            </div>
            <h3>Sijil Pelajaran Malaysia (SPM)</h3>
            <p class="timeline-place">SMK Agama Dato' Haji Abbas</p>
          </article>
        </div>
      </div>
    </section>

    <section class="section" id="projects">
      <div class="container">
        <h2 class="section-title">Projects</h2>
        <div class="cards">
          <article class="card">
            <span class="card-role">Mobile Developer</span>
            <h3>Crowdsourcing &amp; GPS Tracking App</h3>
            <p>Collaborated in an Agile team to build a location-based mobile application for real-time hazard reporting.</p>
            <ul class="card-list">
              <li>Optimized UI/UX for responsiveness with dynamic GPS map markers</li>
              <li>Integrated Firebase for crowdsourced data and user notifications</li>
            </ul>
            <div class="tags">
              <span>Flutter</span><span>Dart</span><span>Firebase</span><span>GPS</span><span>Agile</span>
            </div>
          </article>
          <article class="card card-featured">
            <span class="card-role">Lead Developer</span>
            <h3>UiTM StudyHub</h3>
            <p class="card-subtitle">Collaborative web platform for academic resource sharing</p>
            <p>Engineered a centralized platform to streamline resource sharing and eliminate fragmented communication.</p>
            <ul class="card-list">
              <li>Laravel &amp; MySQL backend with secure auth, file uploads, and course-code indexed search</li>
              <li>Interactive Spaced Repetition System flashcard tool for collaborative learning</li>
            </ul>
            <div class="tags">
              <span>Laravel</span><span>PHP</span><span>MySQL</span><span>Authentication</span>
            </div>
          </article>
          <article class="card">
            <span class="card-role">Web Developer &amp; Network Specialist</span>
            <h3>University Coursework</h3>
            <p>Engineered scalable web systems using Laravel and PHP for various academic projects.</p>
            <ul class="card-list">
              <li>Network troubleshooting and digital forensics analysis</li>
              <li>Stable internet connectivity and system security enhancements</li>
            </ul>
            <div class="tags">
              <span>Laravel</span><span>PHP</span><span>Forensics</span><span>Networking</span>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section class="section section-alt" id="experience">
      <div class="container">
        <h2 class="section-title">Experience</h2>
        <div class="experience-list">
          <article class="exp-item">
            <time datetime="2025-08/2025-11">Aug — Nov 2025</time>
            <div>
              <h3>Waiter · Duyong Marina Resort</h3>
              <p>Customer inquiry resolution and brand representation.</p>
            </div>
          </article>
          <article class="exp-item">
            <time datetime="2025-03/2025-06">Mar — Jun 2025</time>
            <div>
              <h3>Sales Assistant · Kek &amp; Batik</h3>
              <p>Transaction accuracy and inventory management.</p>
            </div>
          </article>
          <article class="exp-item">
            <time datetime="2022-09/2025-11">Sep 2022 — Nov 2025</time>
            <div>
              <h3>Waiter · KST Ikan Bakar</h3>
              <p>High-volume coordination and communication.</p>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section class="section" id="skills">
      <div class="container">
        <h2 class="section-title">Skills</h2>
        <div class="skills-grid">
          <div class="skill-group">
            <h3>Proficient</h3>
            <ul class="skill-tags">
              <li>Java</li><li>PHP</li><li>Laravel</li><li>GitHub</li><li>Canva</li>
            </ul>
          </div>
          <div class="skill-group">
            <h3>Familiar</h3>
            <ul class="skill-tags skill-tags-muted">
              <li>Flutter</li><li>Dart</li><li>Firebase</li><li>HTML</li><li>CSS</li>
            </ul>
          </div>
          <div class="skill-group">
            <h3>Soft skills</h3>
            <ul class="skill-tags skill-tags-soft">
              <li>Adaptability</li><li>Cross-cultural communication</li><li>Teamwork</li><li>Problem-solving</li><li>Data entry</li>
            </ul>
          </div>
          <div class="skill-group">
            <h3>Languages</h3>
            <ul class="lang-list">
              <li><strong>Malay</strong> — Native</li>
              <li><strong>English</strong> — Intermediate</li>
              <li><strong>Arabic</strong> — Basic</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <section class="section section-alt" id="activities">
      <div class="container">
        <h2 class="section-title">Activities &amp; Involvement</h2>
        <div class="activities-grid">
          <div class="activity-block">
            <h3>Leadership</h3>
            <ul>
              <li><strong>Jan 2025 — Jan 2026</strong> · Executive Committee, Technical &amp; Logistic · BiTS — managed technical requirements and equipment for university programs.</li>
              <li><strong>Jan 2023 — Jan 2024</strong> · Executive Committee, Organization Management and Quality · DiQMA — quality assurance and committee operations for academic programs.</li>
            </ul>
          </div>
          <div class="activity-block">
            <h3>Programs &amp; Events</h3>
            <ul>
              <li>Delegate — Cultural Orientation Malaysia-Indonesia Program 2025</li>
              <li>Program Committee — Program Kesedaran Kewangan (KWSP, Bank Negara, PERKESO)</li>
              <li>Facilitator — Bengkel Pemerkasaan Pembelajaran (AR, AI &amp; IoT)</li>
              <li>Participant — International Competitive Programming and Multimedia Competition 2025</li>
              <li>Participant — ToT Literasi Teknologi IR4.0</li>
              <li>Participant — Program Dunia Selepas Diploma: Peluang dan Cabaran</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <section class="section contact-section" id="contact">
      <div class="container">
        <h2 class="section-title">Get in touch</h2>
        <p class="contact-lead">Open to technical internships (Sep–Dec 2026) and collaboration on web or mobile projects.</p>
        <div class="contact-cards">
          <a href="mailto:syahiransafiee19@gmail.com" class="contact-card">
            <span class="contact-icon" aria-hidden="true">✉</span>
            <span class="contact-label">Email</span>
            <span class="contact-value">syahiransafiee19@gmail.com</span>
          </a>
          <a href="tel:+60199855902" class="contact-card">
            <span class="contact-icon" aria-hidden="true">☎</span>
            <span class="contact-label">Phone</span>
            <span class="contact-value">019-985 5902</span>
          </a>
          <a href="https://www.linkedin.com/in/muhammad-syahiran-mohd-safiee-615146309/" class="contact-card" target="_blank" rel="noopener noreferrer">
            <span class="contact-icon" aria-hidden="true">in</span>
            <span class="contact-label">LinkedIn</span>
            <span class="contact-value">Connect on LinkedIn</span>
          </a>
          <a href="https://github.com/SyahSafiee" class="contact-card" target="_blank" rel="noopener noreferrer">
            <span class="contact-icon" aria-hidden="true">{ }</span>
            <span class="contact-label">GitHub</span>
            <span class="contact-value">@SyahSafiee</span>
          </a>
        </div>
        <p class="reference">
          <strong>Reference:</strong> Muhammad Hafiz Bin Ismail — Lecturer, Faculty of Computer and Mathematical Sciences, UiTM Perlis ·
          <a href="mailto:mohammadhafiz@uitm.edu.my">mohammadhafiz@uitm.edu.my</a> · +60 12 424 8192
        </p>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container footer-inner">
      <p>&copy; <span id="year"></span> Muhammad Syahiran Bin Mohd Safice @ Mohd Safiee</p>
      <a href="#top" class="back-top">Back to top ↑</a>
    </div>
  </footer>

  <script src="js/main.js"></script>
</body>
</html>
```

---

## `css/styles.css`

```css
/* Muhammad Syahiran — Portfolio */
:root {
  --bg: #0a0e14;
  --bg-alt: #111820;
  --surface: #161d28;
  --border: rgba(255, 255, 255, 0.08);
  --text: #e8edf4;
  --text-muted: #8b9aad;
  --accent: #2dd4bf;
  --accent-dim: rgba(45, 212, 191, 0.15);
  --accent-glow: rgba(45, 212, 191, 0.35);
  --font-display: "Syne", system-ui, sans-serif;
  --font-body: "DM Sans", system-ui, sans-serif;
  --container: min(1120px, 92vw);
  --header-h: 72px;
  --radius: 12px;
  --transition: 0.25s ease;
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
  scroll-padding-top: var(--header-h);
}

body {
  margin: 0;
  font-family: var(--font-body);
  font-size: 1rem;
  line-height: 1.65;
  color: var(--text);
  background: var(--bg);
  -webkit-font-smoothing: antialiased;
}

img {
  max-width: 100%;
  height: auto;
}

a {
  color: var(--accent);
  text-decoration: none;
  transition: color var(--transition);
}

a:hover {
  color: #5eead4;
}

.container {
  width: var(--container);
  margin-inline: auto;
}

.skip-link {
  position: absolute;
  top: -100px;
  left: 1rem;
  padding: 0.5rem 1rem;
  background: var(--accent);
  color: var(--bg);
  border-radius: 6px;
  z-index: 200;
  font-weight: 600;
}

.skip-link:focus {
  top: 1rem;
}

/* Header */
.site-header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  height: var(--header-h);
  background: rgba(10, 14, 20, 0.85);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--border);
}

.nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 100%;
}

.logo {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: 1.35rem;
  color: var(--text);
  letter-spacing: -0.02em;
}

.logo-dot {
  color: var(--accent);
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 1.75rem;
  list-style: none;
  margin: 0;
  padding: 0;
}

.nav-links a {
  color: var(--text-muted);
  font-size: 0.9rem;
  font-weight: 500;
}

.nav-links a:hover,
.nav-links a:focus-visible {
  color: var(--text);
}

.nav-cta {
  padding: 0.45rem 1rem;
  background: var(--accent-dim);
  border: 1px solid rgba(45, 212, 191, 0.35);
  border-radius: 999px;
  color: var(--accent) !important;
}

.nav-cta:hover {
  background: rgba(45, 212, 191, 0.25);
}

.nav-toggle {
  display: none;
  flex-direction: column;
  gap: 5px;
  padding: 8px;
  background: none;
  border: none;
  cursor: pointer;
}

.nav-toggle span {
  display: block;
  width: 24px;
  height: 2px;
  background: var(--text);
  border-radius: 2px;
  transition: var(--transition);
}

/* Hero */
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  padding: calc(var(--header-h) + 3rem) 0 4rem;
  overflow: hidden;
}

.hero-bg {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(ellipse 80% 60% at 70% 20%, var(--accent-glow), transparent 50%),
    radial-gradient(ellipse 50% 40% at 10% 80%, rgba(59, 130, 246, 0.12), transparent 45%),
    linear-gradient(180deg, var(--bg) 0%, var(--bg-alt) 100%);
  pointer-events: none;
}

.hero-bg::after {
  content: "";
  position: absolute;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
  opacity: 0.5;
}

.hero-inner {
  position: relative;
  z-index: 1;
}

.hero-layout {
  display: grid;
  gap: 3rem;
  align-items: center;
}

@media (min-width: 900px) {
  .hero-layout {
    grid-template-columns: 1fr minmax(260px, 340px);
    gap: 3.5rem;
  }
}

.hero-portrait {
  position: relative;
  margin: 0 0 1.25rem;
  justify-self: center;
  width: min(100%, 340px);
}

.hero-portrait img {
  display: block;
  width: 100%;
  aspect-ratio: 4 / 5;
  object-fit: cover;
  object-position: center top;
  border-radius: calc(var(--radius) + 4px);
  border: 1px solid var(--border);
  box-shadow:
    0 24px 48px rgba(0, 0, 0, 0.45),
    0 0 0 1px rgba(45, 212, 191, 0.12),
    0 0 60px var(--accent-glow);
}

.hero-portrait-frame {
  position: absolute;
  inset: -12px;
  pointer-events: none;
  z-index: -1;
}

.hero-portrait-ring {
  position: absolute;
  inset: 0;
  border-radius: calc(var(--radius) + 12px);
  background: linear-gradient(145deg, var(--accent), rgba(59, 130, 246, 0.6));
  opacity: 0.35;
  filter: blur(20px);
}

.hero-portrait-corner {
  position: absolute;
  width: 28px;
  height: 28px;
  border-color: var(--accent);
  border-style: solid;
  opacity: 0.7;
}

.hero-portrait-corner--tl {
  top: 0;
  left: 0;
  border-width: 2px 0 0 2px;
  border-radius: 4px 0 0 0;
}

.hero-portrait-corner--br {
  right: 0;
  bottom: 0;
  border-width: 0 2px 2px 0;
  border-radius: 0 0 4px 0;
}

.hero-portrait-badge {
  position: absolute;
  left: 50%;
  bottom: -0.75rem;
  transform: translateX(-50%);
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem 1rem;
  font-size: 0.8rem;
  font-weight: 600;
  white-space: nowrap;
  color: var(--text);
  background: var(--surface);
  border: 1px solid rgba(45, 212, 191, 0.35);
  border-radius: 999px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
}

.hero-portrait-status {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--accent);
  box-shadow: 0 0 8px var(--accent);
  animation: pulse-status 2s ease-in-out infinite;
}

@keyframes pulse-status {
  0%,
  100% {
    opacity: 1;
    transform: scale(1);
  }
  50% {
    opacity: 0.65;
    transform: scale(0.9);
  }
}

@media (max-width: 899px) {
  .hero-portrait {
    order: -1;
    width: min(72vw, 280px);
    margin-bottom: 0.5rem;
  }
}

.hero-eyebrow {
  font-size: 0.85rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  color: var(--accent);
  margin: 0 0 1rem;
}

.hero-title {
  font-family: var(--font-display);
  font-size: clamp(2.25rem, 6vw, 3.75rem);
  font-weight: 800;
  line-height: 1.1;
  letter-spacing: -0.03em;
  margin: 0 0 1.25rem;
}

.hero-highlight {
  display: block;
  font-size: clamp(1.1rem, 3vw, 1.65rem);
  font-weight: 600;
  color: var(--text-muted);
  margin-top: 0.35em;
}

.hero-tagline {
  max-width: 36rem;
  font-size: 1.15rem;
  color: var(--text-muted);
  margin: 0 0 2rem;
}

.hero-stats {
  display: flex;
  flex-wrap: wrap;
  gap: 2rem;
  margin-bottom: 2rem;
}

.stat {
  display: flex;
  flex-direction: column;
}

.stat-value {
  font-family: var(--font-display);
  font-size: 1.75rem;
  font-weight: 700;
  color: var(--accent);
}

.stat-label {
  font-size: 0.8rem;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.06em;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  margin-bottom: 2.5rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.85rem 1.5rem;
  font-family: var(--font-body);
  font-size: 0.95rem;
  font-weight: 600;
  border-radius: 999px;
  border: none;
  cursor: pointer;
  transition: transform var(--transition), box-shadow var(--transition), background var(--transition);
}

.btn:hover {
  transform: translateY(-2px);
}

.btn-primary {
  background: var(--accent);
  color: var(--bg);
  box-shadow: 0 4px 24px var(--accent-glow);
}

.btn-primary:hover {
  color: var(--bg);
  box-shadow: 0 8px 32px var(--accent-glow);
}

.btn-outline {
  background: transparent;
  color: var(--text);
  border: 1px solid var(--border);
}

.btn-outline:hover {
  border-color: var(--accent);
  color: var(--accent);
}

.hero-social {
  display: flex;
  gap: 1.5rem;
}

.hero-social a {
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--text-muted);
}

.hero-social a:hover {
  color: var(--accent);
}

/* Sections */
.section {
  padding: 5rem 0;
}

.section-alt {
  background: var(--bg-alt);
}

.section-title {
  font-family: var(--font-display);
  font-size: clamp(1.75rem, 4vw, 2.25rem);
  font-weight: 700;
  margin: 0 0 2.5rem;
  letter-spacing: -0.02em;
}

.section-title::after {
  content: "";
  display: block;
  width: 48px;
  height: 3px;
  background: var(--accent);
  margin-top: 0.75rem;
  border-radius: 2px;
}

.lead {
  font-size: 1.15rem;
  color: var(--text);
  margin: 0 0 1rem;
}

.about-grid {
  display: grid;
  gap: 2rem;
  align-items: start;
}

@media (min-width: 768px) {
  .about-grid {
    grid-template-columns: auto 1fr;
    gap: 2.5rem 3rem;
    max-width: none;
  }
}

.about-portrait {
  margin: 0;
  justify-self: center;
}

.about-portrait img {
  display: block;
  width: 168px;
  aspect-ratio: 4 / 5;
  object-fit: cover;
  object-position: center top;
  border-radius: var(--radius);
  border: 1px solid var(--border);
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.35);
}

@media (min-width: 768px) {
  .about-portrait img {
    width: 200px;
  }
}

.about-copy {
  max-width: 42rem;
}

.about-grid p {
  color: var(--text-muted);
  margin: 0 0 1rem;
}

.about-details {
  list-style: none;
  padding: 0;
  margin: 2rem 0 0;
  display: grid;
  gap: 1rem;
}

.about-details li {
  padding: 1rem 1.25rem;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  color: var(--text-muted);
}

.detail-label {
  display: block;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--accent);
  margin-bottom: 0.25rem;
}

/* Timeline */
.timeline {
  display: grid;
  gap: 1.5rem;
}

.timeline-item {
  padding: 1.5rem 1.75rem;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  border-left: 3px solid var(--accent);
}

.timeline-meta {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 0.5rem;
}

.timeline-meta time {
  font-size: 0.85rem;
  color: var(--text-muted);
}

.badge {
  font-size: 0.75rem;
  font-weight: 600;
  padding: 0.2rem 0.6rem;
  background: var(--accent-dim);
  color: var(--accent);
  border-radius: 999px;
}

.timeline-item h3 {
  font-family: var(--font-display);
  font-size: 1.15rem;
  margin: 0 0 0.35rem;
}

.timeline-place {
  font-weight: 600;
  color: var(--text-muted);
  margin: 0 0 0.5rem;
  font-size: 0.95rem;
}

.timeline-item p:last-child {
  margin: 0;
  color: var(--text-muted);
  font-size: 0.95rem;
}

/* Cards */
.cards {
  display: grid;
  gap: 1.5rem;
}

@media (min-width: 768px) {
  .cards {
    grid-template-columns: repeat(2, 1fr);
  }

  .card-featured {
    grid-column: 1 / -1;
  }
}

.card {
  padding: 1.75rem;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  transition: border-color var(--transition), transform var(--transition);
}

.card:hover {
  border-color: rgba(45, 212, 191, 0.3);
  transform: translateY(-2px);
}

.card-featured {
  border-color: rgba(45, 212, 191, 0.25);
  background: linear-gradient(135deg, var(--surface) 0%, rgba(45, 212, 191, 0.06) 100%);
}

.card-role {
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--accent);
}

.card h3 {
  font-family: var(--font-display);
  font-size: 1.25rem;
  margin: 0.5rem 0;
}

.card-subtitle {
  color: var(--text-muted);
  font-size: 0.9rem;
  margin: -0.25rem 0 0.75rem;
}

.card p {
  color: var(--text-muted);
  font-size: 0.95rem;
  margin: 0 0 0.75rem;
}

.card-list {
  margin: 0 0 1rem;
  padding-left: 1.2rem;
  color: var(--text-muted);
  font-size: 0.9rem;
}

.card-list li {
  margin-bottom: 0.35rem;
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.tags span {
  font-size: 0.75rem;
  padding: 0.25rem 0.65rem;
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 6px;
  color: var(--text-muted);
}

/* Experience */
.experience-list {
  display: grid;
  gap: 1rem;
}

.exp-item {
  display: grid;
  gap: 0.5rem;
  padding: 1.25rem 1.5rem;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
}

@media (min-width: 600px) {
  .exp-item {
    grid-template-columns: 140px 1fr;
    gap: 1.5rem;
    align-items: start;
  }
}

.exp-item time {
  font-size: 0.85rem;
  color: var(--accent);
  font-weight: 600;
}

.exp-item h3 {
  font-size: 1.05rem;
  margin: 0 0 0.25rem;
}

.exp-item p {
  margin: 0;
  color: var(--text-muted);
  font-size: 0.95rem;
}

/* Skills */
.skills-grid {
  display: grid;
  gap: 2rem;
}

@media (min-width: 640px) {
  .skills-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

.skill-group h3 {
  font-size: 0.85rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--text-muted);
  margin: 0 0 0.75rem;
}

.skill-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  list-style: none;
  padding: 0;
  margin: 0;
}

.skill-tags li {
  padding: 0.4rem 0.85rem;
  background: var(--accent-dim);
  color: var(--accent);
  border-radius: 8px;
  font-size: 0.9rem;
  font-weight: 500;
}

.skill-tags-muted li {
  background: var(--surface);
  color: var(--text);
  border: 1px solid var(--border);
}

.skill-tags-soft li {
  background: transparent;
  color: var(--text-muted);
  border: 1px solid var(--border);
}

.lang-list {
  list-style: none;
  padding: 0;
  margin: 0;
  color: var(--text-muted);
}

.lang-list li {
  margin-bottom: 0.35rem;
}

/* Activities */
.activities-grid {
  display: grid;
  gap: 2rem;
}

@media (min-width: 768px) {
  .activities-grid {
    grid-template-columns: 1fr 1fr;
  }
}

.activity-block h3 {
  font-family: var(--font-display);
  font-size: 1.1rem;
  margin: 0 0 1rem;
  color: var(--accent);
}

.activity-block ul {
  margin: 0;
  padding-left: 1.2rem;
  color: var(--text-muted);
}

.activity-block li {
  margin-bottom: 0.75rem;
}

/* Contact */
.contact-section {
  text-align: center;
}

.contact-lead {
  max-width: 32rem;
  margin: -1rem auto 2.5rem;
  color: var(--text-muted);
}

.contact-cards {
  display: grid;
  gap: 1rem;
  margin-bottom: 2.5rem;
}

@media (min-width: 600px) {
  .contact-cards {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 900px) {
  .contact-cards {
    grid-template-columns: repeat(4, 1fr);
  }
}

.contact-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.35rem;
  padding: 1.5rem 1rem;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  color: var(--text);
  transition: border-color var(--transition), transform var(--transition);
}

.contact-card:hover {
  border-color: var(--accent);
  transform: translateY(-3px);
  color: var(--text);
}

.contact-icon {
  font-size: 1.5rem;
  color: var(--accent);
  font-weight: 700;
}

.contact-label {
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--text-muted);
}

.contact-value {
  font-size: 0.9rem;
  font-weight: 500;
  text-align: center;
  word-break: break-word;
}

.reference {
  font-size: 0.85rem;
  color: var(--text-muted);
  max-width: 40rem;
  margin: 0 auto;
  line-height: 1.6;
}

/* Footer */
.site-footer {
  padding: 2rem 0;
  border-top: 1px solid var(--border);
}

.footer-inner {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
}

.footer-inner p {
  margin: 0;
  font-size: 0.9rem;
  color: var(--text-muted);
}

.back-top {
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--text-muted);
}

.back-top:hover {
  color: var(--accent);
}

/* Reveal animation */
.reveal {
  opacity: 0;
  transform: translateY(24px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}

.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}

/* Mobile nav */
@media (max-width: 768px) {
  .nav-toggle {
    display: flex;
  }

  .nav-links {
    position: fixed;
    top: var(--header-h);
    left: 0;
    right: 0;
    flex-direction: column;
    gap: 0;
    padding: 1rem 0 1.5rem;
    background: var(--bg-alt);
    border-bottom: 1px solid var(--border);
    transform: translateY(-120%);
    opacity: 0;
    visibility: hidden;
    transition: transform var(--transition), opacity var(--transition), visibility var(--transition);
  }

  .nav-links.is-open {
    transform: translateY(0);
    opacity: 1;
    visibility: visible;
  }

  .nav-links li {
    width: 100%;
    text-align: center;
  }

  .nav-links a {
    display: block;
    padding: 0.85rem 1rem;
  }

  .nav-toggle[aria-expanded="true"] span:nth-child(1) {
    transform: translateY(7px) rotate(45deg);
  }

  .nav-toggle[aria-expanded="true"] span:nth-child(2) {
    opacity: 0;
  }

  .nav-toggle[aria-expanded="true"] span:nth-child(3) {
    transform: translateY(-7px) rotate(-45deg);
  }
}
```

---

## `js/main.js`

```js
(function () {
  const navToggle = document.querySelector(".nav-toggle");
  const navMenu = document.querySelector(".nav-links");
  const navLinks = document.querySelectorAll(".nav-links a");
  const yearEl = document.getElementById("year");

  if (yearEl) {
    yearEl.textContent = new Date().getFullYear();
  }

  if (navToggle && navMenu) {
    navToggle.addEventListener("click", () => {
      const expanded = navToggle.getAttribute("aria-expanded") === "true";
      navToggle.setAttribute("aria-expanded", String(!expanded));
      navMenu.classList.toggle("is-open");
    });

    navLinks.forEach((link) => {
      link.addEventListener("click", () => {
        navToggle.setAttribute("aria-expanded", "false");
        navMenu.classList.remove("is-open");
      });
    });
  }

  const sections = document.querySelectorAll(
    ".section .container, .hero-inner, .hero-portrait, .card, .timeline-item, .exp-item"
  );

  sections.forEach((el) => el.classList.add("reveal"));

  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add("visible");
          observer.unobserve(entry.target);
        }
      });
    },
    { threshold: 0.12, rootMargin: "0px 0px -40px 0px" }
  );

  sections.forEach((el) => observer.observe(el));

  const header = document.querySelector(".site-header");
  let lastScroll = 0;

  window.addEventListener(
    "scroll",
    () => {
      const y = window.scrollY;
      if (header) {
        header.style.boxShadow =
          y > 20 ? "0 4px 24px rgba(0, 0, 0, 0.35)" : "none";
      }
      lastScroll = y;
    },
    { passive: true }
  );
})();
```
