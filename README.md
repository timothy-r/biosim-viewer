# BioSim Viewer

The browser UI is in [public/index.html](public/index.html). It polls `/frames/latest.jpg`
on the same origin and keeps the last completed frame visible between updates.

Run the sibling `web-platform` project with Docker Compose to serve the viewer with a local
BioSim simulation. Nginx serves files from `public/`, so place browser assets there.
