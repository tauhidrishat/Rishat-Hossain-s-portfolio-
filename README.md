# Rishat Cyberpunk Portfolio V3 (React + Vite)

## Run locally
1. Install Node.js 18+.
2. Extract the project.
3. In this folder run `npm install`
4. Run `npm run dev` and open the URL Vite prints.
5. Production build: `npm run build`; preview with `npm run preview`.

## Editing
Use the floating **Edit portfolio** control to edit profile/contact text, skill entries, experience entries, project titles/descriptions/tags, and education. Upload profile and project/gallery images from edit mode. Theme controls switch accent palettes. Save persists the portfolio data to localStorage in that browser. Export content JSON creates a backup.

## Deploy
Run `npm run build`. Upload the generated `dist/` directory to Netlify, Vercel static hosting, or GitHub Pages (configure the base path for a repository subpath if using Pages).

## Before publishing
- Replace email and phone placeholders.
- Add your actual headshot, project photos, institute, graduation year and CGPA.
- Add your CV as `public/cv.pdf` and wire the Download CV button to `/cv.pdf` in `src/main.jsx`.
- Social links are starter placeholders; add your actual profile URLs.
- Contact form uses mailto, not a server-side form backend.
