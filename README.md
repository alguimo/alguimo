# Álvaro M. Guiñón

Web developer focused on Java, Spring Boot, and Angular.

After seven years working in digital media and product at GAMETV (Movistar eSports), where I coordinated development teams, technical vendors, analytics, and site migrations, I moved into software development. Between 2022 and 2025 I completed a Higher National Diploma in Web Application Development (DAW) while working full-time, followed by a full-stack internship at Integra Consultores. I am currently studying a B.Sc. in Computer Engineering at UOC (132/240 ECTS) to go further into software architecture and data analysis.

I live in Rion-des-Landes (France) and am looking to join a development team in France, Spain, or European remote.

Portfolio & CV: [guinon.dev](https://guinon.dev/en/) ([Español](https://guinon.dev/es/) · [Français](https://guinon.dev/fr/)) · [LinkedIn](https://www.linkedin.com/in/alvaroguinon/) · [alvaro@guinon.dev](mailto:alvaro@guinon.dev)

## Selected projects

### [ChooseTheName](https://github.com/alguimo/choosethename)

Collaborative web application for proposing names in a group and choosing one through elimination voting rounds. I built the Spring Boot API from an OpenAPI contract, schema migrations with Flyway, MapStruct DTOs, JWT authentication, the Angular frontend, and unit, integration, and RestAssured functional tests running on GitHub Actions.

*Java 17 · Spring Boot 3 · Angular 17 · PostgreSQL · Docker*

### [How Long Without Raids](https://github.com/alguimo/howlongwithoutraids) ([Live site](https://alguimo.github.io/howlongwithoutraids/))

Trilingual static web app tracking how long each Pokémon has gone without appearing in Pokémon GO raids and which rotations are upcoming, with zero backend in production and no runtime API calls from the browser. A daily GitHub Actions workflow runs the Python ETL pipeline against PostgreSQL 16 (persisted in GitHub Releases), exports a validated JSON snapshot, runs pytest and Vitest suites, and deploys to GitHub Pages.

*Python · PostgreSQL 16 · Astro · TypeScript · Tailwind CSS · Docker · GitHub Actions*

### [Convertisseur WEDA](https://github.com/alguimo/xml-parser)

Desktop utility that converts XML/ZIP patient exports from the French medical software WEDA into two-column A4 PDF reports in French, processing archives in memory without writing patient data to disk. It supports manual drag-and-drop and watched-folder conversion from the Windows system tray, and ships as an Inno Setup installer with SHA-256 verified background updates via GitHub Releases.

*Python · CustomTkinter · lxml · BeautifulSoup4 · ReportLab · PyInstaller*

### [Cooperativa](https://github.com/alguimo/cooperativa)

Maintenance and deployment work on an existing agricultural cooperative website. I migrated broken transactional email from Nodemailer to Resend, added honeypot and language-based spam filtering, built an interactive product catalog with label zoom, and configured deployment and DNS on Railway.

*Node.js · Express · Resend · Railway*

## Stack and languages

- **Main stack:** Java, Spring Boot, SQL (PostgreSQL, MariaDB), JPA / Hibernate, Angular, TypeScript, Astro, HTML/CSS, Docker, Git.
- **Data and scripting (ongoing training):** Python (pandas, NumPy, SciPy, lxml, BeautifulSoup4, ReportLab) and foundations of R and statistics.
- **Previous product and web work:** Technical and editorial SEO, audience analytics (GA4, Looker Studio), CMP / GDPR, WordPress, Node.js, PHP.
- **Languages:** Spanish (native), Catalan (C1), English (B2 · Cambridge First), French (B2 · DELF).
