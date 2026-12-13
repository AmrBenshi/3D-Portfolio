# 3D Portfolio

An interactive developer portfolio experiment combining React interfaces, Three.js scenes, and motion to present skills, experience, and projects.

[Developer Portfolio](https://amr-benshi.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/amrbenshi)

## Features

- Interactive 3D canvas scenes using React Three Fiber and Drei
- Animated sections and project presentation
- Experience timeline and technology showcase
- Contact form integration with EmailJS

## Tech Stack

React 18 · Vite · Three.js · React Three Fiber · Drei · Framer Motion · Tailwind CSS · EmailJS

## Project Structure

- `src/components/` — portfolio sections and navigation
- `src/components/canvas/` — 3D scene components
- `public/` — static assets
- `src/` — application code and styling

## Getting Started

Install Node.js and npm using a version compatible with the project's dependencies.

```bash
git clone https://github.com/AmrBenshi/3D-Portfolio.git
cd 3D-Portfolio
npm ci
npm run dev
```

Open http://localhost:5173 (or the URL printed by the development server).

### Contact form configuration

To use the EmailJS integration, provide the following values in a local `.env` file:

```dotenv
VITE_APP_EMAILJS_SERVICE_ID=
VITE_APP_EMAILJS_TEMPLATE_ID=
VITE_APP_EMAILJS_PUBLIC_KEY=
```

Vite exposes `VITE_` variables to browser code. Never place private API keys in them.

### Production build

```bash
npm run build
```

## Project Status and Limitations

An earlier portfolio experiment; the current professional portfolio is linked below. 3D rendering performance may vary by device.

The setup commands describe the repository's configured scripts; compatibility with current runtime versions and successful execution should be verified locally.

## Author

Maintained in the portfolio of **Amr Benshi** — Software Engineer / Full Stack Developer.

[GitHub](https://github.com/AmrBenshi) · [Portfolio](https://amr-benshi.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/amrbenshi)
