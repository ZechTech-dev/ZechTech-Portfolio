<h1 align="center">ZechTech Portfolio</h1>

<p align="center"><i>Cold head. Warm code. A cartoon-style developer portfolio.</i></p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=react,vite,tailwind,js,html,css,git,github,vercel&perline=9" alt="Tech stack" />
</p>

---

The source code of my personal portfolio website. The whole site is a little freezer: it starts at -30°C and gets warmer as you scroll. You can drag the thermostat, wipe the frost off the portrait, flip through my projects like a book, and play with the tech stack.

It started as a static HTML prototype and is being rebuilt with React, Vite, and Tailwind CSS. There is no backend, so it deploys for free on Vercel or GitHub Pages, and the contact form opens a pre-filled email instead of posting to a server.

**What's inside**

- Hero with an interactive thermostat dial and a frosted portrait
- Project showcase with previews, a tech filter, and a page-flip case study book
- Interactive tech stack grouped by backend, frontend, and workflow
- Contact form that opens a pre-filled email
- Fully responsive, from phones to wide desktops

### Run it locally

```bash
git clone https://github.com/ZechTech-dev/ZechTech-dev-Portfolio.git
cd ZechTech-dev-Portfolio
npm install
npm run dev
```

Open `http://localhost:5173`. To build for production, run `npm run build` and the site lands in `dist/`.

### Deploy

On Vercel, import the repo and keep the defaults (build command `npm run build`, output directory `dist`). On GitHub Pages, set `base: '/ZechTech-dev-Portfolio/'` in `vite.config.js` and publish the `dist/` folder.

<p align="center">
  <img src="https://img.shields.io/badge/status-in%20development-FFA94D?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/hosting-static-0A101A?style=for-the-badge" alt="Static hosting" />
  <img src="https://img.shields.io/badge/license-MIT-2EA44F?style=for-the-badge" alt="License" />
</p>
