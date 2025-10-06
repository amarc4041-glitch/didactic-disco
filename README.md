
# Amar Web Developer

Simple Node.js + Express app that accepts `.html` or `.zip` uploads and creates a live site link under `/sites/<id>/`.

## Files
- `server.js` — Express backend + upload handling
- `public/index.html` — Frontend upload page (the UI)
- `sites/` — Generated sites will be stored here (auto-created at runtime)

## How to run locally
1. Install Node.js (recommended >=18)
2. In project folder:
```bash
npm install
node server.js
```
3. Open `http://localhost:3000` and upload a `.html` or `.zip`.

## Deploying to GitHub and Render (recommended)
1. Create a new GitHub repository and push this project.
2. Go to https://render.com -> New -> Web Service
   - Connect your GitHub repo
   - Build Command: `npm install`
   - Start Command: `node server.js`
   - Region: choose nearest
Render will give you a public URL — upload files there and you'll get links like `https://your-render-url/sites/abcdef/`.

## Deploying to Vercel
Vercel supports Node servers but you may prefer Render or Railway if unfamiliar. If you use Vercel, use the "Deploy from Git" option and set the start command to `node server.js`.

## Security & Notes
- This is a minimal demo. In production, you should:
  - Validate and sanitize uploads
  - Limit upload sizes and types
  - Scan/sanitize HTML if needed
  - Use HTTPS and secure hosting
  - Add authentication if only certain users should upload

## License
MIT
