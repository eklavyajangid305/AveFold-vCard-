# AveFold vCard

A responsive digital contact card for **Eklavya Jangid, AI/ML Engineer**. Visitors can send an email, call, open LinkedIn, or download a one-page contact PDF. The entire card lives in [index.html](index.html), including the portrait, landscape illustration, styles, and JavaScript.

## Run locally

Download `index.html` and open it in a modern browser. There are no dependencies, build steps, or server requirements.

To work from a local copy of the repository, run the following commands and open `index.html` in the cloned folder.

```sh
git clone https://github.com/eklavyajangid305/AveFold-vCard-.git
cd AveFold-vCard-
```

The card, PDF download, and QR generation work offline. Opening Gmail or LinkedIn requires an internet connection.

## Using the card

| Control | What it does |
| --- | --- |
| Sun or moon | Switches themes and saves the preference when browser storage is available |
| Email, LinkedIn, and phone | Opens a pre-addressed Gmail draft, the LinkedIn profile, or the device dialer |
| Copy | Copies the adjacent contact detail, including the full URL for LinkedIn |
| Save contact | Downloads a PDF with the name, role, email, clickable LinkedIn URL, and mobile number |
| Scan to view my LinkedIn | Reveals a QR code that opens the same LinkedIn profile on another device |

## Implementation

- **Layout and accessibility** — CSS Grid and Flexbox keep the card centered and let the skill tags wrap. Keyboard focus indicators and reduced-motion support are built in.
- **Theme** — CSS custom properties control the page palette and inline SVG landscape. On the first visit, the card follows the device theme.
- **PDF** — JavaScript reads the displayed contact details and creates a downloadable PDF in the browser.
- **QR code** — A custom JavaScript encoder draws a Version 4 QR code with medium error correction on a canvas. The white four-module margin stays visible in both themes.

## Updating the profile

Edit the profile heading, role, skills, and portrait in the HTML. Update both the displayed text and the destination of each contact link. The LinkedIn link supplies the destination for the copy button, PDF, and QR code.

Keep the LinkedIn URL within the encoder's 62-byte limit. The PDF generator uses a fixed layout and plain ASCII text. Check the downloaded file after changing field lengths or character sets.

## Verification checklist

- Check the layout at 360px and desktop widths for horizontal scrolling.
- Switch themes with the QR panel open and closed, then refresh to check persistence.
- Test each contact link and compare each copied value with its source.
- Download the PDF and follow its LinkedIn link.
- Scan the QR code in both themes and confirm it opens the same profile.
