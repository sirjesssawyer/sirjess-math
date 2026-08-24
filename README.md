# FABM2 Boss Battle - Maestro Jess Edition
ABM 12 - 1st Term Examination Game

Game built from FABM2_-_ABM_12_1ST_TERM_EXAM.docx
- 40 Questions (20 MC, 10 TF, 10 Identification)
- 3 Worlds + Speed Run
- Branded for Maestro Jess - Tanza, Cavite

## Run locally
```bash
npm install
npm run dev
```

## Deploy to GitHub Pages
1. Create repo on GitHub, e.g. `fabm2-boss-battle`
2. Push this code
```bash
git init
git add .
git commit -m "Initial - FABM2 Boss Battle"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/fabm2-boss-battle.git
git push -u origin main
```
3. Deploy
```bash
npm run build
npm run deploy
```
Or enable GitHub Actions: Settings -> Pages -> Source: GitHub Actions, use Vite workflow.

## Single-file version
`dist/index.html` or `single-file/fabm2-game.html` can be uploaded anywhere.

Built for ABM 12 - Maestro Jess
