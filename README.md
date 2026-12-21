# Earth from space

A real-time WebGL 2 shader of Earth seen from orbit: https://earth.sellenrick.com

Everything is in `index.html`, with no build step or libraries. Serve the folder with any static web server.

Surface maps are adapted from NASA Blue Marble and Black Marble imagery. The elevation and water maps come from the MIT-licensed [three-globe](https://github.com/vasturiano/three-globe) package. Clouds, atmosphere, aurora, stars and the Moon are generated in the shader.

Zooming in loads sharper Blue Marble and Black Marble tiles for the area in view, and Right now loads the previous day's satellite clouds. Both come straight from NASA, and the page falls back to its own maps and weather if they are unavailable. We acknowledge the use of imagery provided by services from NASA's Global Imagery Browse Services (GIBS), part of NASA's Earth Science Data and Information System (ESDIS).
