# MTS browser interface

MTS provides a local browser interface for configuring and monitoring
simulations, inspecting scientific results and exporting figures. Install and
open it from the workspace root using the [installation guide](../InstallationGuide.html).

## Local data output

In **Overview → Local data output path**, select a local site and enter an
empty destination folder. Use **Move current output** to transfer the site's
runs and archives. Use **Create local site** to keep the existing output and
add a separate destination for future runs. Local sites share the simulator
build of the site they were created from.

If a move affects running simulations, review their checkpoints and choose
**Stop, move and resume**. The new attempts resume from their latest saved
checkpoints, repeating any later steps. Wait for runs without usable
checkpoints or create a separate site. Selecting a drive root proposes an
`MTS` folder on that drive.

## Start a simulation

In **Start simulations**, select an experiment and execution site. Set the mesh
size, loading schedule and output options. Save the settings as a preset to
reuse them, or import a native MTS2D `.conf` file. **Start simulation** launches
one run. Local individual runs continue when the GUI closes.

- **Simple shear** applies a shear transformation. **Axial compression** and
  **tension** support affine loading or displacement of a driven boundary.
  For vertical boundary compression, drive the top, fix the bottom, and leave
  the sides free. Displacement uses mesh length units.
- **Nanoindentation** uses a circular indenter with bottom fixation and free
  sides. Plot vertical reaction force against load for a force–depth curve.
- **Sequential slip** drives selected edge regions. For example, enter
  `1.5,2.5,2.5` for three full slips at the midpoint of the selected edges.
- Select `contiTriangular` or `triangularCubic` for a staggered triangular mesh.
  Boundary displacement supports top and bottom loading on this lattice.
- Select **Conti2Phase (experimental)** under **Additional settings → Energy
  density function** for a square initial sample with equal-depth square and
  triangular wells. See [Scientific issues](../docs/TheSimulationProcess.md#scientific-issues).

Use **Custom mesh** to preview the sample on the selected execution site.
Click to remove triangles and Shift-click to restore material from the original
lattice. Download `initialMesh.vtu` to save the edited mesh separately. An
individual run stores its edited mesh in the run folder.

To create a campaign, select a saved preset and add sweep parameters. Linear and
logarithmic sweeps include both endpoints. Custom values can define specific
seeds or settings. Save the campaign, review its size and execution site, then
launch it. Completed members are skipped and other folder conflicts are
reported individually. Use a separate output root for independent repetitions
with identical settings.

## Monitor and retrieve results

**Monitor data** shows cached records by site or campaign. **Fast refresh**
waits for updated records for active and new runs and reuses completed records.
**Full refresh** verifies all runs in the selection and detects missing folders.
For a remote site, click **Full refresh** again to check scan progress or
retrieve the result.
**Last update** shows when the displayed inventory was generated. Scheduler
state and scientific completion are displayed from separate records.

**Runtime** and **ETR** show the last recorded simulation runtime and estimated
time remaining. Click a column heading to sort within the displayed groups.
Right-click a heading or choose **Columns** to show or hide columns. Drag a
heading to change its position. The browser saves column preferences.

Select a simulation to plot its local macro data. For a remote simulation, MTS
retrieves the macro table and run metadata. Compatible runs that differ only by
seed can be included in the plot.

- **Use as template** loads a run's settings and initial mesh for a fresh run.
- **Load further** creates a new run folder using a checkpoint from the source.
  It preserves the source run. **Resume** starts a new attempt in the original
  folder for a failed or stopped local run with a valid checkpoint. Failed
  remote runs also support resume.
- **Archive** moves an inactive run out of the active output root. **Archive
  log** shows archived runs and supports restoring them. **Remove all missing**
  clears records for folders that are already absent.

Use **Open simulation folder** to work with local files in place. **Plot** uses
`macroData.csv`, **Load settings** uses `config.conf`, and **Animate** requires
native VTU snapshots in `data/` plus the run configuration and manifest. Linux
folder browsing requires Zenity or KDialog. A full path can be entered directly.

## Plot and animate

Restart restores the selected page and loads data for other pages as they are
opened. A saved plot preview remains visible while its data is checked. Export
becomes available after validation.

Select a campaign and local data collection, or select a run in Monitor data.
For campaigns, a red **Refresh** button indicates missing or outdated CSVs
relative to the latest saved Monitor inventory. Click it to download those
files and reload the plot options. When no collection is selected, MTS
creates one for the campaign. Download progress appears in the Terminal.

Plot a saved response column against load for a curve, or select a varied
campaign parameter on X for scalar comparisons. Assign other varied parameters
to colour or gradient, or hold them fixed. A scalar response can use the first,
last, mean, minimum or maximum of the saved rows. Timing summaries use completed
sampling targets and exclude diagnostic runs. Response plots can use the accepted
steps from a partial run. The plot reports missing samples, omitted diagnostic
rows and runs excluded because their data could not be validated.

The seed mean weights each available seed equally and displays sample standard
deviation when available. With differing monotonic load grids, interpolation is
restricted to the common load interval. Select one seed to inspect repeated or
nonmonotonic loads on incompatible grids. Preview and PDF export use the same
plot specification. Named presets retain the axes, filters and appearance.
When both color and gradient are assigned, **Separate color and gradient keys**
lists the colors and uses grayscale samples to identify the shades.
Under **Legend and axes → Fit**, choose **Linear** for a fit in the plotted
units or **Power law** on logarithmic axes. Group fits by color or gradient
to compare slopes. Leave the fit range blank to use all shared X values or
enter a narrower range. The legend reports the fitted slope or exponent.
**Export code** downloads a Python script that uses MTSPlot and the selected
local data. Edit the Matplotlib figure or axes in the script before saving.

For **Animate**, select one run with saved mesh snapshots. In **View**, use
**Show all options** to list the cell and point fields stored in the selected
VTU file or the run's latest snapshot. Vector components can be selected
individually. Point fields colour each triangle by its vertex mean.
**Reduced lattice angle** reconstructs the lattice metric from the strain
tensor in full-field VTU snapshots (`C11`, `C12`, `C22`) and the run's
recorded constitutive reference. The VTU fields `G11`, `G12`, and `G22`
describe the current mesh edges.
An ideal triangular lattice gives 60° and an ideal square lattice gives 90°.
The default colour limits are fixed at these values across frames.
Choose a playback schedule and display limits. **VTU files per unit load** in
the simulation settings controls the cadence of regular snapshots. For remote
runs, MTS retrieves the snapshots needed for rendering. MP4 requires FFmpeg
with H.264 encoding. MTS uses the system executable or the path in
`.mts/ffmpeg-path`.

Enable **Symmetric colour limits** for a range centred on zero. Clear it to
set the lower and upper colour limits independently. Raw VTU fields use
independent limits by default.

By default, automatic colour limits come from the last saved mesh. Clear
**Range from last frame** to use the scheduled animation frames. Preview uses
the same colour limits as export. The preview frame menu selects the first,
middle or last frame. Animation presets store rendering and playback settings,
including the opacity curve.

## Connections and logs

Use **SSH connections** to manage connections and site profiles. Check the
connection and use **Deploy** on its row to update one server, or **Update MTS
on servers** to update all enabled servers. Deployment transfers the manager,
campaign files and verified source. Use **Build** on a server row to compile
MTS2D Release there, or **Build on servers** to build on all current servers.
Outdated deployments and profiles using retained executables are skipped.
Use **Setup and tools** for local builds.

**Slurm control** in the advanced tools holds, releases or cancels reviewed
queued jobs. **Review matching jobs** queries the live queue and displays the
matching IDs. **Run reviewed action** rechecks those jobs before proceeding.

The Terminal updates recurring progress in place and keeps warnings and
completion messages in the operation history. **Abort** interrupts
supported reads and animation tasks. **Restart MTS** reloads the backend and
restores the browser draft where possible. **Quit MTS** ends the local GUI
session. Simulation workers have independent lifetimes. Logs are in
`.mts/server.log` and `.mts/launcher.log`.

## Development

The loopback HTTP server and task lifecycle are in `server.py`. Monitoring and
archive operations are in `monitor.py`. Plot sources, previews and exports
are in `plots.py`. Simulation forms use `simulation_setup.py`, and
`submission.py` adapts form and campaign selections to the
[manager API](../MTSManager/API.md). Browser assets are in `static/`.

See the [simulation process](../docs/TheSimulationProcess.md) for run records and
remote execution, and [testing](../tests/Testing.md) for verification commands.
