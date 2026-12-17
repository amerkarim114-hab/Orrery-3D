<!-- ak-author -->
<p align="center">
  <a href="https://eng-amer-karim.vercel.app"><img src="author.png" width="88" height="88" alt="Eng. Amer Karim"></a><br>
  <a href="https://eng-amer-karim.vercel.app"><b>Eng. Amer Karim</b> — Senior 2027 · One Day or Day One</a>
</p>

---

# Orrery

The solar system on its real orbits, for any date you like.

## What it does

- **Real elements** - the eight planets carry their J2000 mean orbital elements: semi-major axis, eccentricity, inclination, node, perihelion and mean longitude.
- **Kepler solved live** - every frame works out the mean anomaly for the date, solves M = E - e sin E by Newton iteration, and places the planet on its true ellipse.
- **Real timing** - planets speed up at perihelion and slow at aphelion, inner planets lap the outer ones, and the readout gives the true distance in AU.
- **Scrub the date** - a slider from 2000 to 2050, or let it run at six days a second.
- **Follow a planet** - click one, or use the buttons, to hold it and read its distance and its year.
- **Trails and a top view** - a fading trail behind each planet, and a straight-down view of the ecliptic.

## What is compressed

Planet radii and orbital distances are on log scales so all eight orbits fit on one screen. The angles, the shapes and the timing are not scaled.

## Built with

JavaScript, Three.js and WebGL. The orbital elements, the Kepler solver and the geometry are written for this project.

## Author

Amer Karim

## Run it

Open index.html in a browser, or visit the GitHub Pages link.
