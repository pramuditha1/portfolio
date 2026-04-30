# Pramuditha Jayasinghe - Portfolio

A clean, modern, and responsive portfolio website built with HTML, CSS, and vanilla JavaScript. Designed for deployment on GitHub Pages.

## 🚀 Deploy on GitHub Pages

### Option 1: Deploy from `main` branch

1. Push this repository to GitHub:
   ```bash
   git init
   git add .
   git commit -m "Initial commit - portfolio website"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_USERNAME.github.io.git
   git push -u origin main
   ```

2. Go to your repository **Settings** → **Pages**
3. Under "Source", select **Deploy from a branch**
4. Choose `main` branch and `/ (root)` folder
5. Click **Save**

Your site will be live at: `https://YOUR_USERNAME.github.io`

### Option 2: Use `username.github.io` repository

For a personal GitHub Pages site:
1. Create a repository named `YOUR_USERNAME.github.io`
2. Push the code to the `main` branch
3. The site auto-deploys at `https://YOUR_USERNAME.github.io`

## 📁 Project Structure

```
portfolio/
├── index.html      # Main HTML file
├── styles.css      # All styles (responsive)
├── script.js       # Minimal JavaScript interactions
└── README.md       # This file
```

## ✨ Features

- **Pure HTML/CSS/JS** - No build step required
- **Responsive Design** - Works on all screen sizes
- **Smooth Animations** - Scroll-triggered fade-ins
- **Accessible** - Semantic HTML, ARIA labels
- **SEO Optimized** - Meta tags, Open Graph
- **Fast Loading** - No heavy frameworks
- **Dark navbar** on scroll with backdrop blur
- **Interactive timeline** for experience
- **Animated skill bars**
- **Back-to-top button**

## 🎨 Customization

- Edit `styles.css` CSS variables in `:root` to change the color scheme
- Update content directly in `index.html`
- Add your profile photo by placing an image in the project and updating the hero section

## 📝 License

MIT
