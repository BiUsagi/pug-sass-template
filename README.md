# Pug + Sass Template 2025

A modern, production-ready template built with Pug and Sass featuring a clean architecture, responsive design, and automated build system.

![Template Preview](https://img.shields.io/badge/Template-2025-blue?style=for-the-badge)
![Pug](https://img.shields.io/badge/Pug-3.0+-green?style=flat-square)
![Sass](https://img.shields.io/badge/Sass-1.92+-pink?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

## ✨ Features

- 🎨 **Modern Design** - Clean, responsive layout
- 🚀 **Fast Development** - Live reload with Browser Sync
- 📦 **Modular Architecture** - Organized components and layouts
- 🔧 **Automated Build** - Complete build system with watch mode
- 📱 **Responsive Grid** - Mobile-first approach
- 🎯 **SEO Ready** - Optimized HTML structure
- 🔄 **Easy Customization** - Well-structured Sass variables
- ⚡ **Performance Focused** - Optimized CSS output

## 📁 Project Structure

```
pug-sass-template/
├── src/
│   ├── pug/
│   │   ├── layouts/           # Base layouts
│   │   │   └── base.pug       # Main layout template
│   │   ├── components/        # Reusable components
│   │   │   ├── header.pug     # Site header
│   │   │   └── footer.pug     # Site footer
│   │   └── pages/            # Individual pages
│   │       ├── index.pug     # Homepage
│   │       ├── about.pug     # About page
│   │       └── contact.pug   # Contact page
│   ├── sass/
│   │   ├── base/             # Base styles
│   │   │   ├── _variables.sass # Design tokens
│   │   │   ├── _reset.sass    # CSS reset
│   │   │   └── _typography.sass # Typography styles
│   │   ├── layouts/          # Layout styles
│   │   │   ├── _header.sass  # Header styles
│   │   │   ├── _footer.sass  # Footer styles
│   │   │   └── _grid.sass    # Grid system
│   │   ├── components/       # Component styles
│   │   │   ├── _buttons.sass # Button styles
│   │   │   └── _cards.sass   # Card styles
│   │   └── main.sass        # Main Sass file
│   └── assets/              # Static assets
│       └── images/          # Images
├── dist/                    # Compiled output
├── package.json            # Dependencies & scripts
└── README.md              # This file
```

## 🚀 Quick Start

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/BiUsagi/pug-sass-template.git
   cd pug-sass-template
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Start development server**

   ```bash
   npm run dev
   ```

4. **Open your browser**
   ```
   http://localhost:3000
   ```

## 📜 Available Scripts

| Command                | Description                             |
| ---------------------- | --------------------------------------- |
| `npm run dev`          | Start development mode with live reload |
| `npm run build`        | Build for production                    |
| `npm run build:pug`    | Compile Pug templates only              |
| `npm run build:sass`   | Compile Sass stylesheets only           |
| `npm run build:assets` | Copy assets to dist folder              |
| `npm run watch`        | Watch files for changes                 |
| `npm run watch:pug`    | Watch Pug files only                    |
| `npm run watch:sass`   | Watch Sass files only                   |
| `npm run watch:assets` | Watch asset files only                  |
| `npm run serve`        | Start local server                      |
| `npm run clean`        | Clean dist folder                       |

## 🎨 Customization

### Colors & Variables

Edit `src/sass/base/_variables.sass` to customize:

```sass
// Colors
$primary-color: #3498db
$secondary-color: #2ecc71
$text-color: #333
$bg-color: #fff

// Typography
$font-family: 'Inter', sans-serif
$font-size-base: 16px

// Spacing
$spacing-sm: 0.5rem
$spacing-md: 1rem
$spacing-lg: 2rem
```

### Adding New Pages

1. Create a new `.pug` file in `src/pug/pages/`
2. Extend the base layout:

   ```pug
   extends ../layouts/base

   block content
     .container
       h1 Your New Page
       p Content goes here
   ```

3. Run `npm run build` to compile

### Adding Components

1. Create component in `src/pug/components/`
2. Add corresponding styles in `src/sass/components/`
3. Import in `src/sass/main.sass`
4. Include in your pages using `include ../components/yourcomponent`

## 🔧 Build Process

The template includes a complete build system:

1. **Pug Compilation** - Templates are compiled to clean HTML
2. **Sass Compilation** - Stylesheets are compiled and optimized
3. **Asset Management** - Images and fonts are copied to dist
4. **Live Reload** - Browser automatically refreshes on changes

## 📱 Responsive Design

The template includes a mobile-first responsive grid system:

```pug
.grid.grid--2    // 2 columns
.grid.grid--3    // 3 columns
```

All components are designed to work seamlessly across devices.

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- iOS Safari (latest)
- Chrome Android (latest)

## 📦 Dependencies

### Development Dependencies

- **pug** & **pug-cli** - Template engine
- **sass** - CSS preprocessor
- **browser-sync** - Live reload server
- **concurrently** - Run multiple commands
- **cpx** - Cross-platform file copying

## 🚀 Deployment

### Build for Production

```bash
npm run build
```

The `dist/` folder contains all files ready for deployment.

### Deploy to Netlify

1. Connect your GitHub repository to Netlify
2. Set build command: `npm run build`
3. Set publish directory: `dist`

### Deploy to Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel`
3. Follow the prompts

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with [Pug](https://pugjs.org/) template engine
- Styled with [Sass](https://sass-lang.com/) preprocessor
- Inspired by modern web development best practices

## 📞 Support

If you have any questions or need help, please:

1. Check the [Issues](https://github.com/BiUsagi/pug-sass-template/issues) page
2. Create a new issue if your problem isn't already addressed
3. Provide as much detail as possible

---

**Made with ❤️ for the developer community**

⭐ Don't forget to star this repository if it helped you!
