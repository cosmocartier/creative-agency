# Creative Portfolio Website

A modern, interactive portfolio website built with React and advanced animation libraries. This application showcases creative work with smooth animations, custom interactions, and a professional presentation.

## 🎨 Overview

This is a creative agency/studio portfolio website featuring:
- **Interactive Home Page** with project showcases and team information
- **Detailed Work Page** with project case studies
- **Smooth Animations** powered by GSAP and Framer Motion
- **Custom Cursor** and interactive elements
- **Responsive Design** optimized for all devices
- **3D Graphics** integration with Three.js
- **Video Integration** for project presentations

## 🚀 Features

### Core Functionality
- **Multi-page Navigation** with React Router
- **Smooth Scrolling** with React Lenis
- **Page Transitions** with Framer Motion
- **Custom Cursor** with interactive states
- **Responsive Design** with mobile optimization
- **Scroll-triggered Animations** using GSAP ScrollTrigger

### Visual Elements
- **Hero Gradient** effects and animations
- **Project Grid** with hover interactions
- **Video Player** for project content
- **Navigation Bar** with scroll-based visibility
- **Back Button** component for easy navigation
- **Transition Effects** between pages

### Content Sections
- **Home Page**: Hero section, project showcase, team info, manifesto
- **Work Page**: Detailed project case studies with descriptions and media

## 🛠️ Technology Stack

### Frontend Framework
- **React 18.3.1** - Modern React with hooks and functional components
- **Vite 6.0.1** - Fast build tool and development server

### Animation & Interaction
- **GSAP 3.12.5** - Professional animation library
- **Framer Motion 11.15.0** - React animation library
- **React Lenis 0.0.47** - Smooth scrolling implementation
- **SplitType 0.3.4** - Text splitting for animations

### 3D & Graphics
- **Three.js 0.171.0** - 3D graphics library
- **dat.GUI 0.7.9** - Debug interface for 3D scenes

### UI & Icons
- **Lucide React 0.468.0** - Modern icon library
- **React Icons 5.4.0** - Comprehensive icon collection

### Routing
- **React Router 7.1.1** - Client-side routing

### Development Tools
- **ESLint 9.15.0** - Code linting
- **TypeScript types** for React and React DOM

## 📦 Installation

### Prerequisites
- **Node.js** (version 16 or higher)
- **npm** or **yarn** package manager

### Local Development Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd origin
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Start development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173` (or the URL shown in your terminal)

### Available Scripts

```bash
# Development
npm run dev          # Start development server with hot reload

# Build
npm run build        # Build for production

# Preview
npm run preview      # Preview production build locally

# Linting
npm run lint         # Run ESLint to check code quality
```

## 🏗️ Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── BackButton/     # Navigation back button
│   ├── Cursor/         # Custom cursor component
│   ├── HeroGradient/   # Hero section gradient effects
│   ├── NavBar/         # Navigation bar component
│   ├── Transition/     # Page transition effects
│   └── VideoPlayer/    # Custom video player
├── pages/              # Main application pages
│   ├── Home/           # Home page with project showcase
│   │   ├── Home.jsx    # Main home page component
│   │   ├── Home.css    # Home page styles
│   │   └── projects.js # Project data
│   └── Work/           # Work page with project details
│       ├── Work.jsx    # Work page component
│       └── Work.css    # Work page styles
├── assets/             # Static assets
├── App.jsx             # Main application component
├── main.jsx            # Application entry point
└── index.css           # Global styles

public/                 # Public assets
├── projects/           # Project images
├── work/               # Work page images
├── video/              # Video content
├── team/               # Team member images
├── manifesto/          # Manifesto content
├── processes/          # Process images
├── marquee/            # Marquee content
├── loader/             # Loading animations
├── cta/                # Call-to-action content
└── site-icon.png       # Favicon
```

## 🚀 Deployment

### Production Build

1. **Create production build**
   ```bash
   npm run build
   ```

2. **Preview production build locally**
   ```bash
   npm run preview
   ```

### Server Deployment Options

#### Option 1: Static Hosting (Recommended)
The application builds to static files that can be deployed to any static hosting service:

**Netlify:**
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Deploy
netlify deploy --prod --dir=dist
```

**Vercel:**
```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel --prod
```

**GitHub Pages:**
```bash
# Add to package.json scripts
"deploy": "gh-pages -d dist"

# Install gh-pages
npm install --save-dev gh-pages

# Deploy
npm run deploy
```

#### Option 2: Traditional Web Server
Deploy the `dist` folder to any web server:

**Apache:**
```apache
# .htaccess file for SPA routing
RewriteEngine On
RewriteBase /
RewriteRule ^index\.html$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.html [L]
```

**Nginx:**
```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

#### Option 3: Docker Deployment
Create a `Dockerfile`:

```dockerfile
# Build stage
FROM node:18-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### Environment Variables
Create a `.env` file for any environment-specific configurations:

```env
VITE_API_URL=your_api_url_here
VITE_ANALYTICS_ID=your_analytics_id
```

## 🔧 Configuration

### Vite Configuration
The project uses Vite for building. Configuration is in `vite.config.js`:

```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: {
    port: 5173,
    open: true
  },
  build: {
    outDir: 'dist',
    sourcemap: false
  }
})
```

### ESLint Configuration
Code quality is maintained with ESLint. Configuration in `eslint.config.js`:

```javascript
import js from '@eslint/js'
import reactPlugin from 'eslint-plugin-react'
import reactHooksPlugin from 'eslint-plugin-react-hooks'
import reactRefreshPlugin from 'eslint-plugin-react-refresh'

export default [
  js.configs.recommended,
  {
    plugins: {
      react: reactPlugin,
      'react-hooks': reactHooksPlugin,
      'react-refresh': reactRefreshPlugin,
    },
    rules: {
      'react-refresh/only-export-components': [
        'warn',
        { allowConstantExport: true },
      ],
    },
  },
]
```

## 📱 Responsive Design

The application is fully responsive with breakpoints:
- **Desktop**: 1200px and above
- **Tablet**: 768px - 1199px
- **Mobile**: Below 768px

Mobile-specific features:
- Simplified navigation
- Touch-optimized interactions
- Reduced animations for performance
- Optimized image loading

## 🎯 Performance Optimization

### Build Optimizations
- **Code Splitting**: Automatic with Vite
- **Tree Shaking**: Unused code elimination
- **Asset Optimization**: Automatic image and font optimization
- **Minification**: CSS and JavaScript minification

### Runtime Optimizations
- **Lazy Loading**: Images and components
- **Smooth Scrolling**: Hardware-accelerated scrolling
- **Animation Performance**: GPU-accelerated animations
- **Memory Management**: Proper cleanup of event listeners

## 🐛 Troubleshooting

### Common Issues

**Port already in use:**
```bash
# Kill process on port 5173
lsof -ti:5173 | xargs kill -9
```

**Build errors:**
```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

**Animation performance issues:**
- Check browser console for errors
- Ensure GSAP plugins are properly registered
- Verify ScrollTrigger is imported correctly

### Development Tips

1. **Use React DevTools** for component debugging
2. **Enable source maps** in development for better debugging
3. **Monitor performance** with browser dev tools
4. **Test on multiple devices** for responsive design

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📞 Support

For support and questions:
- Create an issue in the repository
- Contact the development team
- Check the documentation

---

**Built with ❤️ using React, Vite, and modern web technologies**
