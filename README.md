# BioSim Viewer

The browser UI is in [public/index.html](public/index.html). It polls `/frames/status.json`
on the same origin and loads the completed image named in the status. It displays the generation,
step, and run state, and keeps the last completed frame visible between updates.
It also displays the latest completed generation's genetic diversity and average genome length.
Use **Start** to launch a run, **Pause** to hold it, and **Resume** to continue it.
While paused, use **Step once** to advance a single step and see its completed frame.
Use **Stop** to end a running or paused run and keep the last completed frame visible.
Use **Apply settings** to edit the Altruism parameters during a run. The viewer shows the
scheduled step and confirms application when that step completes. If paused, advance with
**Step once** or **Resume** to reach that step.
**Restart** begins a new run from generation zero.

Run the sibling `web-platform` project with Docker Compose to serve the viewer with a local
BioSim simulation. Nginx serves files from `public/`, so place browser assets there.
