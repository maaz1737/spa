# Maaz Khalid Portfolio (Client-Side React SPA)

Pure client-side React + Vite + Tailwind CSS v4. No SSR, no server code.

## Run locally
```bash
npm install
npm run dev
```

## Build for production
```bash
npm run build
```
Output goes to `dist/` with an `index.html` at the root.

## Deploy on Netlify
1. Push to GitHub
2. New site → import repo
3. Build command: `npm run build`
4. Publish directory: `dist`
5. The included `_redirects` / `netlify.toml` already handle SPA routing.

## Contact form
The form is currently a UI-only mock (shows a success toast). To actually receive
emails on Netlify, add `data-netlify="true"` and a `name` attribute to the `<form>`
in `src/components/portfolio/Contact.tsx`, then configure Netlify Forms to
notify `khalidmaaz766@gmail.com`.
