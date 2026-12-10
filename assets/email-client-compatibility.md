# Email Client Compatibility Notes

Email client support varies by client, operating system, account type, and rendering engine. Treat these as conservative engineering guidelines, not a guarantee.

- Prefer table-based layouts and inline critical CSS.
- Treat media queries, background images, rounded corners, gradients, and advanced selectors as progressive enhancement.
- Do not depend on JavaScript, forms, CSS grid/flexbox, or CSS animation for essential content.
- Use linked image thumbnails rather than relying on embedded video playback.
- Use animated GIF only when the first frame is a complete static fallback.
- Consider VML for buttons or backgrounds when classic Outlook desktop support is a requirement.
- Test real messages in Gmail, Outlook desktop/web, Apple Mail, and major mobile clients before production.
- Verify dark-mode behavior; clients may alter colors unpredictably.
