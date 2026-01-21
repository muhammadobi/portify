# Professional Python Engineer Portfolio

A modern, responsive portfolio website showcasing the skills and projects of a mid-level Python engineer. Built with vanilla HTML, CSS, and JavaScript featuring smooth animations, dark mode, and a clean professional design.

## ✨ Features

- **Modern Design**: Clean, professional UI with gradient accents and smooth animations
- **Dark Mode**: Toggle between light and dark themes with persistence
- **Fully Responsive**: Perfect display on all devices (mobile, tablet, desktop)
- **Smooth Animations**: Scroll-triggered animations, typing effects, and progress bars
- **Interactive Elements**: Hover effects, smooth scrolling, and dynamic counters
- **Sections Include**:
  - Hero with animated typing text and code window
  - About with animated statistics
  - Skills with progress bars
  - Work Experience timeline
  - Featured Projects showcase
  - Contact form with social links

## 🚀 Quick Start

1. **Clone or Download** this repository
2. **Open** `index.html` in your browser
3. **Customize** the content with your information

That's it! No build process or dependencies required.

## 📝 Customization Guide

### Personal Information

Edit `index.html` and update the following sections:

#### 1. Hero Section
```html
<h1 class="hero-title">Your Name</h1>
<p class="hero-description">Your professional description...</p>
```

#### 2. About Section
Update the text content and statistics:
```html
<h3 class="stat-number" data-target="50">0</h3>
```
Change `data-target` values to match your experience.

#### 3. Skills Section
Modify skill percentages:
```html
<div class="skill-progress" data-progress="95"></div>
```
Change `data-progress` value (0-100).

#### 4. Experience Section
Add/remove experience cards in the timeline section.

#### 5. Projects Section
Update project cards with your actual projects and links.

#### 6. Contact Section
Update contact information:
```html
<a href="mailto:your.email@example.com">your.email@example.com</a>
<a href="tel:+1234567890">+1 (234) 567-890</a>
```

### Typing Animation

Edit `main.js` to customize the typing text phrases:
```javascript
const phrases = [
    'Your custom phrase 1.',
    'Your custom phrase 2.',
    'Your custom phrase 3.'
];
```

### Color Scheme

Edit `style.css` to change colors in the `:root` section:
```css
:root {
    --primary-color: #6366f1;  /* Main brand color */
    --secondary-color: #10b981; /* Accent color */
    --accent-color: #f59e0b;    /* Highlight color */
}
```

### Social Links

Update social media links in the contact section:
```html
<a href="https://github.com/yourusername" target="_blank">
<a href="https://linkedin.com/in/yourusername" target="_blank">
<a href="https://twitter.com/yourusername" target="_blank">
```

## 🎨 Sections Overview

### Navigation
- Sticky navigation bar
- Mobile-responsive hamburger menu
- Smooth scroll to sections
- Theme toggle button

### Hero
- Animated typing text
- Call-to-action buttons
- Code window with syntax highlighting
- Particle background animation

### About
- Professional biography
- Technology stack list
- Animated statistics cards
- Years of experience, projects completed, etc.

### Skills
- Categorized skill sets
- Animated progress bars
- Backend, Database, DevOps, and Tools categories
- Percentage-based proficiency display

### Experience
- Timeline-style layout
- Company details and roles
- Responsibilities and achievements
- Technology tags

### Projects
- Featured projects (large cards)
- Additional projects (small cards)
- Technology stack badges
- GitHub and live demo links

### Contact
- Contact information display
- Social media links
- Contact form (requires backend integration)
- Location and availability

## 📱 Responsive Breakpoints

- Desktop: 1280px+
- Tablet: 768px - 1279px
- Mobile: < 768px

## 🔧 Advanced Customization

### Adding New Sections

1. Add section in `index.html`:
```html
<section class="new-section" id="new-section">
    <div class="container">
        <div class="section-header">
            <span class="section-number">06.</span>
            <h2 class="section-title">New Section</h2>
            <div class="section-line"></div>
        </div>
        <!-- Your content -->
    </div>
</section>
```

2. Add navigation link:
```html
<li><a href="#new-section" class="nav-link">New Section</a></li>
```

### Contact Form Integration

The contact form currently prevents default submission. To make it functional:

1. **Using FormSubmit.co** (No backend required):
```html
<form action="https://formsubmit.co/your@email.com" method="POST">
```

2. **Using Formspree**:
```html
<form action="https://formspree.io/f/your-form-id" method="POST">
```

3. **Custom Backend**: Implement your own API endpoint in `main.js`

### Adding Google Analytics

Add before closing `</head>` tag:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=YOUR-GA-ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'YOUR-GA-ID');
</script>
```

## 🌐 Deployment

### GitHub Pages

1. Push code to GitHub repository
2. Go to Settings > Pages
3. Select branch (main) and folder (root)
4. Your site will be live at `https://yourusername.github.io/repository-name`

### Netlify

1. Drag and drop the folder to Netlify
2. Or connect your GitHub repository
3. Site will be deployed automatically

### Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in project directory
3. Follow the prompts

## 📄 File Structure

```
portify/
├── index.html          # Main HTML file
├── style.css           # All styles and animations
├── main.js            # JavaScript functionality
└── README.md          # Documentation (this file)
```

## 🎯 Performance Tips

- Images: Optimize and compress images before adding
- Fonts: Already using system fonts for fast loading
- Icons: Using Font Awesome CDN (consider self-hosting for better performance)

## 🐛 Troubleshooting

**Dark mode not saving:**
- Check browser localStorage permissions

**Animations not working:**
- Ensure JavaScript is enabled
- Check browser console for errors

**Mobile menu not closing:**
- Clear browser cache
- Check JavaScript console

## 📧 Support

For issues or questions:
- Check the code comments in each file
- Review this README
- Inspect browser console for errors

## 📜 License

Free to use for personal and commercial projects. Attribution appreciated but not required.

## 🙏 Credits

- Fonts: [Google Fonts](https://fonts.google.com/) (Inter, JetBrains Mono)
- Icons: [Font Awesome](https://fontawesome.com/)
- Design: Original custom design

---

**Built with ❤️ for Python Engineers**

Update your content, deploy, and start showcasing your skills!
