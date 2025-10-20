# Day-1 Landing Page

This repository contains the simple responsive landing page created for the Day-1 exercise.

What is included
- `index.html` - HTML5 page with header, responsive navigation, hero section, and footer.
- `style.css` - Styles using CSS Grid and Flexbox, plus media queries to make the layout responsive.
- `photo-1678203699263-917199c725b2.jpg` - example image used in the hero visual (already present in the folder).
- `datasets/` - placeholder folder for any datasets used (empty for this project).

How I built it
- Created a semantic HTML structure with a header (logo + nav), a main hero section and footer.
- Used CSS Grid for the main hero layout and Flexbox for header/footer alignment.
- Added a small JavaScript toggle to collapse/expand navigation on small screens.

How to run locally
1. Install Node.js and npm if you don't have them: https://nodejs.org/
2. From the project folder run a static server (one of the options below):

Using npx http-server (no install required):

```powershell
cd "C:\Users\KHAN TEHSEEN\OneDrive\Desktop\DAY-1"
npx http-server -c-1
```

Or using live-server (if installed):

```powershell
live-server
```

Open http://127.0.0.1:8080/ (or the address printed by the server) and resize the window or use browser DevTools to test responsiveness.

Screenshots guidance
- Place screenshots of the page at different widths inside the `screenshots/` folder and commit them. Example names: `screenshot-desktop.png`, `screenshot-mobile.png`.

License
This is a small demo. Use freely for learning and prototyping.
