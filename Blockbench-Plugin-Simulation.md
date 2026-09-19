# Simulation

The plugin can run the library's solver in the viewport, so you can check a rig's
reach and folding before exporting anything.

<!-- screenshot: a limb reaching for its target in the viewport -->

**Add Marionette Target**, with a limb selected, drops a Null Object at the
chain's tip. Drag it and the limb will reach for it.

**Simulate Marionette Rig** toggles the solve for every limb, ignoring ones without a target.

Turning the simulation off will return you to the exact pose you were at before simulating. 
However, within the simulation, you are free to edit the segments, e.g. scaling the bones, 
changing the geometry, and the simulation will update accordingly. It is recommended to work 
within simulation mode most of the time when authoring models.