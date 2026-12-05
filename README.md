# SathyaNathan J — portfolio

React + TypeScript + Vite. Responsive single-page site with project filtering, expandable case summaries, theme switch and email contact.

## Run locally
Install Node.js (a supported LTS release), open this folder in VS Code, then run:

```sh
npm install
npm run dev
```
Open the localhost URL printed by Vite. To create a production build run `npm run build`, then `npm run preview` to test it. Deploy the `dist` directory to a static hosting service; no backend is needed.

## Personalize before publishing
- Edit `src/data.ts` to verify your public name, email, employment history and project descriptions.
- Add actual LinkedIn and GitHub URLs in `profile`; empty values intentionally hide the links.
- To enable resume download, put a PDF in `public/resume.pdf` and set `resume` to `./resume.pdf` in the profile. No resume is bundled.
- Confirm permission to publicly mention employer and project names. No company source code is included.
- Learning goals are marked separately from professional work. Update them as you complete milestones.
- Email contact opens the visitor's mail client; no form server, analytics or account is required.
