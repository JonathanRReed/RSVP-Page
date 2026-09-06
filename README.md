# Noko RSVP demo

A UT Dallas web-development class project for a sample Noko IRL tasting event. The page has an RSVP form, countdown, sharing controls, and a dark theme.

Submissions save in the current browser's `localStorage`. They do not reserve a place with an event organizer. The configured event date is October 4, 2025, now in the past.

## Preview

Open `index.html` in a browser. For a local HTTP server:

```bash
python3 -m http.server
```

There is no build step. The confetti library loads from a CDN.

## Files and customization

| File | Contents |
| --- | --- |
| `index.html` | Form, countdown, labels, and validation attributes |
| `styles.css` | Theme, layout, focus states, and reduced-motion rules |
| `main.js` | Form storage, countdown, sharing, and confetti |

Change `eventDate` in `main.js` for a different demo event. Edit the `:root` variables in `styles.css` for colors. Keep form markup and JavaScript validation aligned when changing fields.

Use sample details when trying the form. Sharing uses the Web Share API with a clipboard fallback. Dynamic status messages use ARIA live regions; animation respects reduced-motion settings.

## License

Source code uses [MIT](LICENSE). Event and brand names are excluded. See [NOTICE.md](NOTICE.md).
