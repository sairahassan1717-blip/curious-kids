# Curious Cubs - Kids YouTube Channel Website

A modern, colorful, and highly responsive website template built for kids' YouTube channels or educational platforms.

## Features Let's Explore! 🐾
- **Kid-Friendly Aesthetics**: Vibrant color palette, rounded buttons, and bold fun typography (Fredoka One & Nunito).
- **Responsive Layout**: Works flawlessly on Desktop, Tablet, and Mobile. Includes a custom mobile hamburger menu.
- **Micro-Animations**: Playful hover animations and floating elements to keep users engaged.
- **Content Sections**:
  - Hero Section with Call To Action
  - About Channel Section
  - Latest Videos (YouTube Embeds)
  - Latest Shorts (YouTube Embeds)
  - Parents Newsletter Subscription form
  - Contact Form
- **Code Highlights**: Pure HTML, CSS (flexbox & grid, custom properties), and vanilla JavaScript.

## File Structure 📁
```
/curious cubs
├── index.html            <- Main HTML structure
├── assets
│   ├── css
│   │   └── styles.css    <- All design and animations
│   └── js
│       └── script.js     <- Interactivity (Menu, Forms)
└── README.md             <- Instructions
```

## How to Customize 🛠️
1. **Change Colors & Fonts**: Open `assets/css/styles.css` and update the `:root` CSS variables.
2. **Update Videos/Shorts**: Open `index.html`, find the `<iframe src="...">` tags, and replace the `src` URL with your own YouTube video/short embed link.
3. **Change Images/Links**: Replace placeholder emojis and `#` links with your actual images and URLs.

## Deployment 🚀 (Vercel / GitHub Pages / Netlify)

This project consists of static files, making it incredibly easy to host for free!

**To deploy on Vercel:**
1. Upload this folder to a new **GitHub repository**.
2. Go to [Vercel](https://vercel.com/) and sign in with GitHub.
3. Click "Add New Project" and select your repository.
4. Click "Deploy". Vercel will automatically detect the static HTML files and publish your site!

**To deploy on GitHub Pages:**
1. Upload the files to a repository named `yourusername.github.io` (or just your repo).
2. Go to Repo Settings > Pages.
3. Select the `main` branch as the source and save.
4. Your site will be live at the provided GitHub Pages URL shortly.
