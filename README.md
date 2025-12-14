# Ecobuild Website

A professional, responsive website for Ecobuild - transforming plastic waste into sustainable construction materials.

## About Ecobuild

Ecobuild transforms non-recyclable plastic cartons into lightweight, insulating eco-bricks for construction, solving both plastic pollution and affordable housing challenges.

### Key Features
- 🏗️ **Eco-friendly bricks** from plastic waste
- 🌍 **Environmental impact** - reduces landfill waste
- 🏠 **Affordable housing** solutions
- 📊 **Data-driven** approach with real statistics
- 📱 **Fully responsive** design
- ♿ **Accessibility** compliant

## Live Demo

The website is hosted on GitHub Pages and available at: `https://planovaapps.github.io/ecobuild-website`

## 📁 Project Structure

```
ecobuild-website/
├── index.html          # Main HTML file
├── css/
│   └── style.css       # Main styles, css reset, responsive layout logic
├── img/                # Image assets
│   ├── .gitkeep
│   ├── brick-showcase.jpeg
│   ├── hydraulic-press.jpg
│   ├── plastic-pollution-india.jpg
│   └── rural-construction.jpg
├── js/
│   └── main.js         # Interactive JavaScript
├── .editorconfig
├── .gitattributes
├── .gitignore
├── favicon.ico
├── icon.svg
├── robots.txt
├── DEPLOYMENT.md
└── README.md           # This file
```

## Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with animations
- **Vanilla JavaScript** - Interactive features
- **Font Awesome** - Icons
- **Google Fonts** - Typography (Inter)

## Features

### Responsive Design
- Mobile-first approach
- Tablet and desktop optimizations
- Touch-friendly interface
- Adaptive layouts

### Interactive Elements
- Smooth scrolling navigation
- Animated statistics
- Parallax effects
- Contact form with validation
- Mobile hamburger menu
- Hover effects and micro-interactions

### Accessibility
- Semantic HTML5 structure
- ARIA labels and roles
- Keyboard navigation support
- Screen reader friendly
- Focus management

### Performance
- Optimized CSS and JavaScript
- Lazy loading ready
- Debounced scroll events
- Minimal external dependencies

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Sections

1. **Hero** - Compelling introduction with call-to-action
2. **Problem** - Environmental and housing challenges
3. **Solution** - Eco-brick technology and process
4. **Impact** - Statistics and triple bottom line benefits
5. **About** - Mission, vision, and values
6. **Contact** - Get involved and partnership opportunities

## Design System

### Colors
- **Primary**: #27ae60 (Green)
- **Secondary**: #2ecc71 (Light Green)
- **Accent**: #3498db (Blue)
- **Warning**: #e74c3c (Red)
- **Text**: #2c3e50 (Dark Blue-gray)
- **Background**: #ffffff (White)

### Typography
- **Font Family**: Inter (Google Fonts)
- **Headings**: 700 weight
- **Body Text**: 400 weight
- **Responsive scaling** for all screen sizes

## Deployment on GitHub Pages

### Prerequisites
- GitHub account
- Git installed locally

### Steps

1. **Clone or download this repository**
   ```bash
   git clone https://github.com/planovaapps/ecobuild-website.git
   cd ecobuild-website
   ```

2. **Create a new GitHub repository**
   - Go to GitHub and create a new repository named `ecobuild-website`
   - Make sure it's public

3. **Push to GitHub**
   ```bash
   git add .
   git commit -m "Initial commit - Ecobuild website"
   git branch -M main
   git remote set-url origin https://github.com/yourusername/ecobuild-website.git
   git push -u origin main
   ```

4. **Enable GitHub Pages**
   - Go to your repository settings
   - Scroll down to "GitHub Pages" section
   - Under "Source", select "Deploy from a branch"
   - Choose "main" branch and "/ (root)" folder
   - Click "Save"

5. **Access your website**
   - Your site will be available at: `https://yourusername.github.io/ecobuild-website`

### Custom Domain (Optional)

To use a custom domain:

1. **Add a CNAME file**
   ```bash
   echo "yourdomain.com" > CNAME
   git add CNAME
   git commit -m "Add custom domain"
   git push
   ```

2. **Configure DNS**
   - Go to your domain registrar
   - Add a CNAME record pointing to `yourusername.github.io`

## Customization

### Updating Content
- Edit `index.html` for text content changes
- Modify `css/style.css` for visual changes
- Update `js/main.js` for interactive features

### Adding Images
- Place images in `assets/images/`
- Reference them in HTML with relative paths

### Changing Colors
- Update CSS variables in `css/style.css`
- Modify gradient definitions as needed

## 🔧 Development

### Local Development
Since this is a static website, you can use any local server:

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (if you have http-server installed)
npx http-server

# Using PHP
php -S localhost:8000
```

Then open `http://localhost:8000` in your browser.

### Code Validation
- HTML: [W3C Markup Validator](https://validator.w3.org/)
- CSS: [W3C CSS Validator](https://jigsaw.w3.org/css-validator/)
- JavaScript: [JSHint](https://jshint.com/)

## Performance

The website is optimized for:
- **Fast loading** - Minimal dependencies
- **SEO friendly** - Semantic HTML and meta tags
- **Mobile performance** - Responsive images and layouts
- **Accessibility** - WCAG 2.1 AA compliant

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Contact

- **Email**: planovaapps@gmail.com
- **Website**: https://planovaapps.github.io/ecobuild-website
- **GitHub Issues**: For bugs and feature requests

## Acknowledgments

- Font Awesome for icons
- Google Fonts for typography
- Normalize.css for CSS reset
- The open-source community

---

Built with ❤️ for a sustainable future
