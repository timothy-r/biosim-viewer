# BioSim Viewer

The browser UI is in [public/index.html](public/index.html). It polls `/frames/status.json`
on the same origin and loads the completed image named in the status. It displays the generation,
step, and run state, and keeps the last completed frame visible between updates.

Run the sibling `web-platform` project with Docker Compose to serve the viewer with a local
BioSim simulation. Nginx serves files from `public/`, so place browser assets there.
