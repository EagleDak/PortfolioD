# Dakota - Cyberpunk Portfolio Website

A stunning blue cyberpunk-themed portfolio website for a Full Stack Developer, featuring neon effects, glitch animations, and a futuristic design aesthetic.

## 🚀 Features

- **Cyberpunk Design**: Blue neon theme with glitch effects and futuristic styling
- **Fully Responsive**: Works seamlessly on desktop, tablet, and mobile devices
- **Interactive Animations**: 
  - Typing effect for hero subtitle
  - Animated skill bars
  - Scroll-triggered animations
  - Glitch text effects
  - Particle animations
- **Smooth Scrolling**: Enhanced navigation experience
- **Modern UI/UX**: Clean, professional design with cyberpunk aesthetics

## 📁 Project Structure

```
Portfolio - Dakota/
├── index.html      # Main HTML structure
├── styles.css      # All styling and animations
├── script.js       # JavaScript functionality
└── README.md       # Project documentation
```

## 🛠️ Setup Instructions

### Option 1: Direct File Opening
1. Simply open `index.html` in your web browser
2. No build process or dependencies required!

### Option 2: Local Server (Recommended)
For the best experience, use a local server:

**Using Python:**
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

**Using Node.js (http-server):**
```bash
npx http-server
```

**Using PHP:**
```bash
php -S localhost:8000
```

Then open `http://localhost:8000` in your browser.

## 🎨 Customization

### Colors
Edit the CSS variables in `styles.css` to customize the color scheme:

```css
:root {
    --primary-blue: #00d4ff;
    --secondary-blue: #0099cc;
    --dark-blue: #001122;
    /* ... more colors */
}
```

### Content
- **Personal Information**: Update the hero section, about section, and contact information in `index.html`
- **Skills**: Modify the skills section with your own technologies and proficiency levels
- **Projects**: Add your own projects with descriptions, links, and tags
- **Stats**: Update the statistics in the about section

### Typing Effect
Modify the phrases array in `script.js`:

```javascript
const phrases = [
    'Your Custom Text 1',
    'Your Custom Text 2',
    // Add more phrases
];
```

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 🎯 Sections

1. **Hero**: Eye-catching introduction with animated typing effect
2. **About**: Personal information and statistics
3. **Skills**: Technical skills with animated progress bars
4. **Projects**: Portfolio showcase with hover effects
5. **Contact**: Contact form and social links

## 🔧 Technologies Used

- HTML5
- CSS3 (with animations and transitions)
- Vanilla JavaScript (no frameworks required)
- Google Fonts (Orbitron & Rajdhani)

## 📝 Notes

- The contact form currently logs to console. To make it functional, integrate with a backend service or email API.
- Replace placeholder images with your own photos.
- Update all links (GitHub, LinkedIn, email) with your actual profiles.

## 📄 License

This project is open source and available for personal and commercial use.

---

Built with ❤️ and lots of ☕

