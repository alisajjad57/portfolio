# Personal Portfolio

A responsive React portfolio built with Vite, Tailwind CSS, and Framer Motion.

## Prerequisites

- Node.js 20.19+ or 22.12+
- npm

## Installation

```bash
git clone <repository-url>
cd portfolio
npm install
```

## Run Locally

```bash
npm run dev
```

Open the local URL shown in the terminal, usually `http://localhost:5173/portfolio/`.

## Available Commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server with hot reload |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |
| `npm run deploy` | Build and deploy the site to GitHub Pages |

## Update Portfolio Content

Portfolio content is stored in React components under `src/sections/`:

| Content | File |
| --- | --- |
| Name, introduction, profile photo, and social links | `src/sections/Hero.jsx` |
| About text and mission statement | `src/sections/About.jsx` |
| Skills | `src/sections/Skills.jsx` |
| Work experience | `src/sections/Experience.jsx` |
| Testimonials | `src/sections/Testimonials.jsx` |
| Projects | `src/sections/Projects.jsx` |
| Navigation and contact button | `src/layout/Navbar.jsx` |
| Footer and social links | `src/layout/Footer.jsx` |

### Experience

Update the `experiences` array near the top of `src/sections/Experience.jsx`. Each item accepts a period, role, company, description, technologies, and `current` status.

### Projects

Update the `projects` array near the top of `src/sections/Projects.jsx`. Each project includes:

- `title`
- `description`
- `image`
- `tags`
- `link`

Add project images to `public/projects/` and reference them using a path such as `/portfolio/projects/project-name.png`.

### Personal Information and Images

The primary profile images and resume are in `public/`:

- `public/profile-photo.png`
- `public/arsalan.jpeg`
- `public/hero-bg.jpg`
- `public/Resume.pdf`

Update social links and contact information in `src/sections/Hero.jsx`, `src/layout/Navbar.jsx`, `src/layout/Footer.jsx`, and `src/sections/Contact.jsx`.

## EmailJS Contact Form

The contact form is currently commented out in `src/App.jsx`. To enable it, uncomment the contact import and `<Contact />` section, then create a `.env` file in the project root:

```env
VITE_EMAILJS_SERVICE_ID=your_service_id
VITE_EMAILJS_TEMPLATE_ID=your_template_id
VITE_EMAILJS_PUBLIC_KEY=your_public_key
```

Get these values from your EmailJS account and restart the development server after changing environment variables.

## Deployment

The project is configured with `/portfolio` as the Vite base path for GitHub Pages. To deploy:

```bash
npm run deploy
```

This builds the site and publishes the `dist/` directory to the `gh-pages` branch.
