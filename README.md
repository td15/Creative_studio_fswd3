# Responsive One-Page Website

A modern, responsive single-page website for a fictional design agency called "CreativeStudio" built with HTML5 and CSS3.

## Features

### ✅ Core Requirements Met

1. **Page Structure**
   - Uses HTML5 semantic tags (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`)
   - 5 sections with unique IDs: `#home`, `#about`, `#services`, `#portfolio`, `#contact`

2. **Sticky Navigation Bar**
   - Fixed position with semi-transparent background
   - Subtle shadow and backdrop blur effect
   - Logo/brand name and navigation links
   - Visually distinct with contrasting colors

3. **Smooth Scrolling**
   - CSS `scroll-behavior: smooth` for seamless navigation
   - Clicking navigation links smoothly scrolls to corresponding sections

4. **Hamburger Menu (Mobile-First Design)**
   - Collapses into hamburger menu on screens < 768px
   - Uses CSS `:checked` pseudo-class with hidden checkbox
   - Smooth slide-in animation with fade effect
   - Animated hamburger icon (transforms to X when open)

5. **Responsive Design**
   - Flexbox and CSS Grid for layouts
   - Mobile-first approach with media queries
   - Optimized for mobile, tablet, and desktop

6. **Visual Design & Interactivity**
   - Modern Poppins font from Google Fonts
   - Hover effects on navigation links (underline animation)
   - Smooth transitions and animations throughout
   - Interactive portfolio items with overlay effects

### 🎨 Additional Features

- **Modern Design**: Clean, professional design with gradient backgrounds
- **Interactive Elements**: Hover effects, animations, and smooth transitions
- **Accessibility**: Focus styles and semantic HTML structure
- **Performance**: Optimized CSS with efficient selectors and minimal JavaScript
- **Cross-browser Compatibility**: Works on all modern browsers

## File Structure

```
├── index.html          # Main HTML file with semantic structure
├── style.css           # Complete CSS with responsive design
└── README.md          # Project documentation
```

## Sections Overview

### 🏠 Home Section
- Hero section with gradient background
- Animated content with fade-in effects
- Call-to-action button

### 👥 About Section
- Company description and mission
- Statistics cards with hover effects
- Grid layout that adapts to screen size

### 🛠️ Services Section
- 6 service cards with icons
- Hover animations and scaling effects
- Responsive grid layout

### 🎨 Portfolio Section
- 6 portfolio items with overlay effects
- Hover animations reveal project details
- Placeholder images with gradient backgrounds

### 📞 Contact Section
- Contact information with icons
- Functional contact form
- Two-column layout that stacks on mobile

## Responsive Breakpoints

- **Desktop**: > 768px - Full horizontal navigation
- **Tablet**: 768px - Hamburger menu, adjusted layouts
- **Mobile**: < 480px - Single column layouts, optimized spacing

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## How to Use

1. **Open the website**: Simply open `index.html` in any modern web browser
2. **Navigate**: Click on navigation links to smoothly scroll to sections
3. **Mobile experience**: On mobile devices, tap the hamburger menu to access navigation
4. **Interact**: Hover over elements to see animations and effects

## CSS Features Used

- **CSS Grid**: For responsive layouts
- **Flexbox**: For navigation and component alignment
- **CSS Custom Properties**: For consistent theming
- **Media Queries**: For responsive breakpoints
- **CSS Animations**: For smooth transitions and effects
- **Backdrop Filter**: For modern glass-morphism effects
- **CSS Pseudo-classes**: For interactive states

## Performance Optimizations

- Minimal CSS with efficient selectors
- No external JavaScript dependencies
- Optimized animations using `transform` and `opacity`
- Efficient use of CSS Grid and Flexbox
- Responsive images and scalable design

## Customization

The website is easily customizable:

- **Colors**: Modify CSS custom properties in the root
- **Fonts**: Change the Google Fonts import
- **Content**: Update HTML content in each section
- **Layout**: Adjust grid and flexbox properties
- **Animations**: Modify keyframes and transition properties

## License

This project is open source and available under the MIT License.

---

**Built with ❤️ using HTML5 and CSS3** 