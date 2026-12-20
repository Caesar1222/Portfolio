# Cesar Batrez-Delatorre — Portfolio

Computer science at Syracuse University, graduating May 2027. Looking for full-time software engineering and quant roles, especially in Chicago.

**[Live site](https://caesar1222.github.io/Portfolio/)** · [Resume (PDF)](Images/Cesar_Batrez_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/cesar-batrez-delatorre) · [Email](mailto:cesar.btrez.del@gmail.com)

[![The site's opening screen: the name Cesar Batrez-Delatorre in a LaTeX-style serif on dark navy, beside a network of stops with the shortest route drawn in orange](Images/site-preview.png)](https://caesar1222.github.io/Portfolio/)

*Figure 1. The hero runs Dijkstra's algorithm live on a randomly generated transit network. Click any stop and it finds the shortest route there.*

## About this site

A single-page portfolio covering my background, experience, research, and projects, with a contact form at the end. It's plain HTML, CSS, and JavaScript, styled like a research paper: LaTeX's typeface, numbered figure captions, and Syracuse orange for the route.

## How the hero works

The network at the top of the page is a nod to my first research project, where I used Dijkstra's algorithm to find faster routes through Syracuse's 36-stop campus shuttle network. Every page load builds a new random network:

1. **Find open space.** The script measures each line of hero text and the nav bar, marks them off-limits, and estimates the room left over to decide how many stops to place (12 to 46).
2. **Spread the stops out.** Best-candidate sampling tries several random spots for each new stop and keeps the one farthest from the rest, so stops don't clump.
3. **Connect them like a transit map.** Links are added shortest-first, with at most three per stop, no crossings, and none cutting through text (checked with Liang–Barsky line clipping). A union-find pass then joins any separate pieces with the shortest link that still avoids the text.
4. **Route.** Dijkstra's algorithm finds the shortest path, and the animation replays its search: the shortest-path tree grows in blue as each stop is settled, then the route draws in orange. The caption reports how many stops the search explored to prove the route is shortest.

Click a stop to route to it from the current destination, or press **Try a random stop** for a far one. The network rebuilds when the window size changes a lot, and it waits for the fonts to load so it routes around the real text.

## Accessibility

The page uses semantic landmarks, a skip link, labeled controls, and visible focus outlines. The mobile menu reports whether it's open and closes with Escape, and screen readers hear the route readout and form status as they change. The layout reflows for tablets and phones, and smooth scrolling, transitions, and the hero animation all switch off when a visitor's system asks for reduced motion.

## Built with

- HTML, CSS, and vanilla JavaScript, with no frameworks, dependencies, or build step
- The Canvas 2D API for the hero
- Latin Modern, the LaTeX typeface family, self-hosted as WOFF
- Google Apps Script and Google Sheets behind the contact form
- GitHub Pages for hosting

## Project structure

```text
Portfolio/
├── index.html                    # all page content, one comment banner per section
├── style.css                     # layout and type; colors and fonts are variables in :root
├── script.js                     # mobile menu, contact form, hero network and animation
├── favicon.ico, favicon.svg, apple-touch-icon.png
├── Images/
│   ├── Cesar_Batrez_Resume.pdf   # linked from every Resume button
│   ├── logo.png
│   ├── cesar-guitar.jpg          # About photo
│   ├── source-poster.png         # SOURCE Explore 2025 poster (shuttle network)
│   ├── source-poster-2.png       # SOURCE Spring 2026 poster (matrix approximation)
│   ├── work-1.png, work-3.png    # earlier-project screenshots
│   └── site-preview.png          # the screenshot in this README
└── fonts/
    ├── modern-*.woff             # Latin Modern subsets
    ├── README.txt                # which original font each file comes from
    └── GUST-FONT-LICENSE.txt
```

## Run it locally

There's no build step. Open `index.html` in a browser, or serve the folder:

```bash
git clone https://github.com/Caesar1222/Portfolio.git
cd Portfolio
python3 -m http.server 8000
```

Then visit <http://localhost:8000>. The contact form posts to the live Google Sheet even from a local copy, so test messages land there too.

## Making changes

- **Text and sections:** edit `index.html`. Each section (Hero, About, Experience, Research and projects, Contact) starts with a comment banner.
- **Resume:** replace `Images/Cesar_Batrez_Resume.pdf` and keep the file name. All three download buttons point to it and save it as `Cesar_Batrez-Delatorre_Resume.pdf`.
- **Colors and fonts:** change the CSS variables at the top of `style.css`.
- **Contact form:** messages go to the Google Apps Script web app set as `scriptURL` in `script.js`.
- **Publishing:** GitHub Pages serves the site from the `main` branch (Settings → Pages → Deploy from a branch → `main`, `/ (root)`), so pushed changes go live within a few minutes.

## Credits

Type is Latin Modern by B. Jackowski and J. M. Nowacki, used under the GUST Font License. The files in `fonts/` are subsets converted to WOFF and renamed as that license requests; `fonts/README.txt` maps each one to its original.

Site content, photos, and resume © 2026 Cesar Batrez-Delatorre.
