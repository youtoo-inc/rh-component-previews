# Research Hub - Component Previews

Interactive HTML mockups of UI components for design review and stakeholder feedback.

## 🌐 Live Preview

**GitHub Pages**: https://youtoo-inc.github.io/rh-component-previews/

## 📱 Components

### PDF/Webpage Detail Page
- **Path**: `/pdf-viewer/`
- **Issue**: [#555](https://github.com/youtoo-inc/rh-app/issues/555)
- **Status**: ✅ Ready for Review
- **Preview**: https://youtoo-inc.github.io/rh-component-previews/pdf-viewer/

**Features**:
- Instagram-style layout
- Fixed header with back button and title
- Scrollable content area for PDF/webpage
- Fixed side controls (like, save, share)
- Fixed bottom meta with author info and follow button
- Brand green (#42B574) for avatars and active states

## 🎨 Brand Guidelines

- **Primary Color**: Brand Green `#42B574`
- **Icons**: Feather & Material Community
- **Font**: System (SF Pro / Roboto)
- **Background**: `#F8F9FA` (light), `#FFFFFF` (white)
- **Text**: `#000000` (primary), `#343A40` (secondary)

## 📂 Structure

```
rh-component-previews/
├── index.html              # Landing page with all previews
├── pdf-viewer/
│   └── index.html          # PDF viewer component mockup
└── README.md               # This file
```

## 🚀 Adding New Previews

1. Create a new directory for your component:
   ```bash
   mkdir component-name
   ```

2. Add your HTML mockup:
   ```bash
   cp mockup.html component-name/index.html
   ```

3. Update `index.html` to add a preview card

4. Commit and push:
   ```bash
   git add .
   git commit -m "feat: Add component-name preview"
   git push origin main
   ```

5. GitHub Pages will automatically deploy (takes 1-2 minutes)

## 🔗 Links

- **Main Repository**: [youtoo-inc/rh-app](https://github.com/youtoo-inc/rh-app)
- **API Repository**: [youtoo-inc/rh-api](https://github.com/youtoo-inc/rh-api)
- **Database**: [youtoo-inc/unicircles](https://github.com/youtoo-inc/unicircles)

## 📝 Notes

- All previews are pure HTML/CSS/JavaScript (no build process)
- Designed for easy sharing with stakeholders
- Version controlled for tracking design iterations
- Deployed automatically via GitHub Pages

## 🤝 Contributing

1. Create mockups in the main rh-app repository first
2. Once approved for preview, copy to this repository
3. Keep mockups self-contained (all assets in one directory)
4. Follow brand guidelines
5. Test locally before pushing

## 📄 License

Private - Youtoo Inc © 2024

