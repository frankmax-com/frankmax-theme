# Frankmax Professional Theme

A modern, professional Hugo theme designed for GitHub governance and enterprise security websites.

## Features

- **Automatic Day/Night Mode** - Based on client timezone (6 AM - 6 PM = light, 6 PM - 6 AM = dark)
- **Manual Theme Toggle** - Sun/moon icon in header for user preference override
- **Professional Design** - Clean, welcoming design with modern typography
- **Multi-language Support** - Built-in support for multiple languages
- **Responsive Design** - Mobile-first approach with perfect cross-device compatibility
- **Performance Optimized** - Fast loading times and SEO optimization
- **Accessibility Compliant** - WCAG guidelines adherence

## Installation

### As a Git Submodule (Recommended)

```bash
git submodule add https://github.com/frankmax/frankmax-theme.git themes/frankmax
```

### Manual Installation

1. Download the theme
2. Extract to `themes/frankmax`
3. Update your `config.toml`

## Configuration

Add to your `config.toml`:

```toml
theme = "frankmax"

[params]
  description = "Your site description"
  whatsapp = "+65 8315 7449"  # Optional emergency hotline
  email = "contact@example.com"
```

### Multi-language Setup

```toml
[languages]
  [languages.en-xx]
    languageName = "English"
    weight = 1
  [languages.zh-sg]
    languageName = "中文"
    weight = 2
```

## Theme Structure

```
themes/frankmax/
├── layouts/
│   ├── _default/
│   │   └── baseof.html      # Base template
│   └── index.html           # Homepage template
├── static/
│   └── css/
│       └── frankmax.css     # Main stylesheet
├── theme.toml               # Theme configuration
└── README.md               # This file
```

## Customization

### Colors

The theme uses CSS custom properties for easy customization:

```css
:root {
  --primary-blue: #2563eb;
  --bg-primary: #ffffff;
  --text-primary: #1e293b;
}
```

### Typography

Built with Inter font for professional appearance:

```css
--font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
```

## License

All Rights Reserved - Frankmax Digital

## Support

- **Email:** contact@frankmax.digital
- **Emergency Hotline:** +65 8315 7449
- **Website:** https://frankmax.digital