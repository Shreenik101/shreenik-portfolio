# Shreenik Pawar — Portfolio

Personal portfolio site. Static HTML/CSS/JS — no build step required.

## View locally

```powershell
cd portfolio
python -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080).

## Deploy to Vercel (GitHub)

### 1. Install Git (if needed)

Download from [git-scm.com/download/win](https://git-scm.com/download/win), install, then restart your terminal.

### 2. Create a GitHub repo

1. Go to [github.com/new](https://github.com/new)
2. Name it e.g. `shreenik-portfolio`
3. Leave it empty (no README, no .gitignore)
4. Copy the repo URL

### 3. Push this folder to GitHub

Run these in PowerShell from the `portfolio` folder:

```powershell
cd c:\Users\shree\Downloads\crs\portfolio
git init
git add .
git commit -m "Initial portfolio site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/shreenik-portfolio.git
git push -u origin main
```

Replace `YOUR_USERNAME` and the repo name with yours.

### 4. Connect Vercel

1. Go to [vercel.com](https://vercel.com) → **Add New → Project**
2. Import your GitHub repo
3. Settings:
   - **Framework Preset:** Other
   - **Build Command:** leave empty
   - **Output Directory:** leave empty
4. Click **Deploy**

Your site will be live at `your-project.vercel.app`. Future pushes to `main` redeploy automatically.

## Deploy without GitHub (Vercel CLI)

```powershell
npm i -g vercel
cd c:\Users\shree\Downloads\crs\portfolio
vercel
vercel --prod
```

## Structure

```
portfolio/
├── index.html
├── css/styles.css
├── js/main.js
├── vercel.json
└── README.md
```
