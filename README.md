# Anuj Maurya — Developer Portfolio

A personal developer portfolio built with React, featuring an introduction, experience, services, résumé and contact sections.

## Stack

React 19, Vite 8, Tailwind CSS 4, Framer Motion, AOS and EmailJS browser SDK.

## Local development

```bash
git clone https://github.com/anujmaurya2024/ANUJWEBSITE.git
cd ANUJWEBSITE
```

```bash
npm ci
npm run dev
```

Use the Node.js version supported by Vite 8. Open the URL printed in the terminal.

## Build and checks

```bash
npm run lint
npm run build
npm run preview
```

## Project structure

- `src/App.jsx` — composition of portfolio sections
- `src/components/` — preloader, navigation, hero, about, services, experience, résumé, contact and footer
- `public/` — static resources

Review the contact component configuration before deploying; never place private credentials in frontend code. Build output is in `dist/`.
