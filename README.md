# Venkata Bhargav Devarampati — Portfolio

A responsive personal portfolio for my work as a backend and full-stack software engineer. The site presents my experience, projects, technical stack, certifications, resume, and contact information in a clean, terminal-inspired interface.

**Live portfolio:** https://portfolio-team-solo10.vercel.app  
**GitHub Pages:** https://devbhargav07.github.io/bhargav-portfolio/

## About the Portfolio

This portfolio is built as a single-page static website with plain HTML, CSS, and JavaScript. It has no build step or runtime dependencies.

The page highlights:

- Software engineering experience with Django, Django REST Framework, FastAPI, MySQL, Redis, Celery, and MQTT
- IoT telemetry, OTA firmware upgrades, WebSockets, and RBAC work
- Full-stack and personal projects
- Interactive system architecture and API examples
- Education, certifications, and current learning interests
- Contact details and downloadable resume

## Highlights

- Responsive desktop and mobile navigation
- Dark and light themes with saved preference
- Scroll progress indicator
- Mobile-friendly menu
- Scroll-triggered reveal animations
- Interactive telemetry system map
- Interactive API design examples
- Open and close API sketch panel
- VPN provisioning lifecycle dialog
- Copy-to-clipboard email and phone buttons
- Accessible reduced-motion support
- Semantic HTML and structured person metadata
- Search and social preview metadata

## Tech Stack

- HTML5
- CSS3
- JavaScript (ES6+)
- Google Fonts: Plus Jakarta Sans and JetBrains Mono
- GitHub Pages
- Vercel

No JavaScript framework or package manager is used.

## Project Structure

```text
bhargav-portfolio/
├── index.html       # Complete portfolio page, styles, and scripts
├── README.md        # Project documentation
└── resume.pdf       # Downloadable resume
```

## Run Locally

Because the portfolio uses static files, you can open `index.html` directly in a browser.

For a local server:

```bash
git clone https://github.com/DevBhargav07/bhargav-portfolio.git
cd bhargav-portfolio
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

## Featured Projects

### Real-time IoT Telemetry Platform

A backend platform for device monitoring using MQTT, Django REST Framework, Celery, Redis, MySQL, and WebSockets. The portfolio describes the system flow from device ingestion through APIs, background processing, storage, and live dashboard updates.

### VPN Provisioning Automation

Python and Bash tooling that automates OpenVPN certificate generation, static IP assignment, validation, and revocation.

### EmberChat: Secure Messaging Platform

A full-stack messaging application using FastAPI, React, Vite, Tailwind CSS, WebSockets, and PostgreSQL. It includes temporary 24-hour messages and per-message visibility controls.

### Video & Audio Downloader

A Flask application for downloading YouTube video or audio through a Python backend with a plain HTML, CSS, and JavaScript frontend.

## Deployment

The repository can be deployed directly with GitHub Pages from the `main` branch.

It is also suitable for deployment on Vercel or any static hosting platform without a build command.

## Customize

Most portfolio content is defined directly in `index.html`.

You can update:

- Name and professional summary in the hero section
- Experience and project cards
- Skills and certifications
- Email and social links
- `resume.pdf`
- Theme colors in the `:root` and `[data-theme="light"]` CSS variables
- Page metadata and canonical URLs in the `<head>` section

## Contact

- **GitHub:** https://github.com/DevBhargav07
- **LinkedIn:** https://www.linkedin.com/in/venkata-bhargav-devarampati-5b3563233/
- **Email:** bhargavdevarampati24@gmail.com

## License

No license is currently specified. All rights reserved unless a license is added to the repository.
