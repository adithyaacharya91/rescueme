# GoTo Rescue — Feature Inventory & Use Case Explorer

An interactive single-page app that lets you browse GoTo Rescue capabilities
organised by **support session phase**, filter them by **use case**, and drill
into outcomes and configuration guidance.

---

## 🚀 Deploy to Railway in 3 steps

1. **Push this repo to GitHub**
   ```bash
   git init
   git add .
   git commit -m "initial commit"
   git remote add origin https://github.com/<your-username>/rescue-feature-explorer.git
   git push -u origin main
   ```

2. **Create a new Railway project**
   - Go to [railway.app](https://railway.app) → *New Project* → *Deploy from GitHub repo*
   - Select this repository

3. **Railway auto-detects Node.js** via `package.json` and runs `npm start`
   - The `PORT` environment variable is set automatically by Railway
   - Your app will be live at `https://<your-project>.up.railway.app`

---

## 🛠 Local development

```bash
npm install
npm start
# open http://localhost:3000
```

---

## 📁 Project structure

```
rescue-feature-explorer/
├── public/
│   └── index.html        # Full self-contained SPA (HTML + CSS + JS)
├── server.js             # Express static file server
├── package.json          # Node dependencies & start script
├── railway.toml          # Railway deployment config
├── .gitignore
└── README.md
```

---

## ✏️ Adding capabilities / use cases

All data lives in the `<script>` block inside `public/index.html`.  
Edit the `CAPABILITIES`, `USE_CASES`, `PHASES`, and `FAMILIES` arrays to customise the content.
