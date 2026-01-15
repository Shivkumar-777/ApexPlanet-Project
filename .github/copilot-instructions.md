# Copilot Instructions for Task1-WebPage

## Project Overview
This is a simple static webpage project consisting of HTML, CSS, and JavaScript files for an internship task at ApexPlanet. It demonstrates basic web development skills with no backend or complex interactions.

## Architecture
- **index.html**: Main HTML structure with semantic elements (header, sections), embedded image, external link, and interactive button.
- **style.css**: External stylesheet defining layout, colors, and responsive design elements.
- **script.js**: JavaScript file containing event handlers for user interactions.

Data flow is minimal - static content with client-side scripting for alerts.

## Key Patterns
- **HTML Structure**: Use semantic HTML5 elements. Link external CSS in `<head>` and JS at end of `<body>`.
- **Styling Approach**: External CSS with element and class selectors. Consistent green color scheme (#2e8b57). Centered layout with margins and padding.
- **JavaScript Interactions**: Inline `onclick` attributes on elements calling functions defined in script.js.
  - Example: `<button onclick="showAlert()">Click Me</button>` triggers `function showAlert() { alert("Hello! You clicked the button."); }`
- **Assets**: Placeholder images from external URLs; no local assets.

## Developer Workflows
- **Development**: Edit files directly; no build tools required. Open index.html in browser to preview.
- **Testing**: Manual browser testing; refresh page after changes.
- **Deployment**: Static hosting; upload all three files to web server.

## Conventions
- File naming: Lowercase, descriptive (index.html, style.css, script.js).
- Code style: Simple, readable; no minification or frameworks.
- Content: Internship-focused with placeholder content and external links.

## Integration Points
- External image hosting (via.placeholder.com).
- External links open in new tabs with `target="_blank"`.

Reference files: `index.html` (structure), `style.css` (styling patterns), `script.js` (interaction logic).