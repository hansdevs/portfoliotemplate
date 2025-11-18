# Web Portfolio Template

A basic, clean portfolio template built with HTML, CSS, and JavaScript. Perfect for developers and creatives who want a simple online presence.

## Project Structure

```
├── index.html          # Landing page with projects, about section
├── resume.html         # Resume/CV page
├── styling/
│   ├── index.css       # General page styling (sage green theme)
│   ├── components.css  # Reusable components (col-3, buttons, navbar, footer)
│   └── resume.css      # Resume page styling
├── javascript/
│   └── main.js         # Basic interactivity
├── assets/
│   └── empty.jpg       # Placeholder images
├── cname               # Custom domain configuration for GitHub Pages
└── .gitignore          # Files to exclude from git
```

## CNAME File

The `cname` file is used to configure a **custom domain** for your GitHub Pages site.

### How to Use a Custom Domain on GitHub:

1. **Purchase a domain** from a domain registrar (GoDaddy, Namecheap, Google Domains, etc.)

2. **Add your domain to the CNAME file:**
   - Open the `cname` file in your repository
   - Add your custom domain (e.g., `yourname.com` or `www.yourname.com`)
   - Save and commit the file

3. **Configure DNS settings at your domain registrar:**
   - For apex domain (`yourname.com`):
     - Add **A records** pointing to GitHub's IP addresses:
       - `185.199.108.153`
       - `185.199.109.153`
       - `185.199.110.153`
       - `185.199.111.153`
   
   - For www subdomain (`www.yourname.com`):
     - Add a **CNAME record** pointing to `yourusername.github.io`

4. **Enable custom domain in GitHub Pages settings:**
   - Go to your repository → Settings → Pages
   - Under "Custom domain", enter your domain
   - Check "Enforce HTTPS" (after DNS propagation)

5. **Wait for DNS propagation** (can take up to 24-48 hours)

## .gitignore File

The `.gitignore` file tells Git which files or directories to **ignore** and not track in version control.

### Purpose:
- Prevents sensitive information (API keys, passwords) from being committed
- Excludes system files (`.DS_Store` on macOS, `Thumbs.db` on Windows)
- Ignores build artifacts, dependencies, and temporary files
- Keeps your repository clean and focused on source code

### Common entries for web projects:
```
.DS_Store
node_modules/
*.log
.env
```

## Getting Started

1. Clone this repository
2. Replace placeholder content with your information
3. Update images in the `assets/` folder
4. Customize colors in CSS files if desired
5. Deploy to GitHub Pages or any web hosting service

## Styling Notes

- Color scheme: Sage green and muted earth tones
- Responsive design with mobile-first approach
- Simple, clean components - **not over-engineered**


