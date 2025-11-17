# Waves – Nicole’s First Attempt (Shader-Based Wave Spawner)

**Author:** Nicole Zino <br>
**Branch:** `nicole-feature-wave-spawning` <br> 
**Status:** Not used anymore (replaced by Sho’s new wave meshes), but documented here for reference. <br>
**Summary:** A prototype system where I tried to spawn local waves using the water shader instead of separate mesh waves. <br>

## Goal

This was my first attempt at adding gameplay waves into the water itself.

The idea was pretty simple:
- When something happened (like hitting a trigger), the water surface would bulge upward at that point.
- The bulge would rise and fade out, like a splash.
- The boat would react to this bump so the shader and the boat physics stayed synced.

## What I Implemented

### 1. Updates to the existing Water script (`Water.gd`)

- I reused the water script Sho set up and added extra logic on top.
- The script already handled:
  - Base wave movement
  - Keeping the shader’s time in sync
  - A working get_height() function so the boat could float.
- What I added:
  - A system to store spawned waves (their position + when they started).
  - Code to remove old waves after they “finished.”
  - Code to send all of that information into the water shader every frame.

### 2. Shader changes (`water.gdshader`)

- The Wind Waker–style shader originally just made the water surface wobble nicely.
- I added the ability for the shader to also:
  - Receive an array of wave centers and times.
  - Check each vertex on the water surface to see if it’s close to one of those waves.
  - Push the water upwards around that point (creating the bump).
  - Make that bump grow and then fade out.

In short, the shader was able to draw extra little “ripples” wherever I told it to.

### 3. GDScript → Shader communication

- The water script collected all the waves and sent:
  - wave positions
  - timestamps
  - radius, height, and lifetime settings

directly into the shader every frame. <br>

This kept the shader’s animation perfectly synced with the gameplay logic.

### 4. Boat interaction (`boat.gd`)

- The boat didn’t just float on a fixed height:
- It called `water.get_height()` every frame.
- This used the same math as the shader, so the boat would float correctly on top of the “fake” ripples I added.
- The plan was for triggers (like bumping things) to call `Water.add_wave_at_world_position(position) `

which would create a visible splash under the boat.

## What Worked

- The boat floating on the water height worked perfectly with the math.
- The shader didn’t break, it accepted the wave data without errors.
- The spawned-wave system (adding, tracking, removing) worked as expected.

Overall, the system worked functionally.

## What Didn’t Fully Work

- Even though the system worked on paper, it didn’t look great in the game:
  - The bumps were hard to see because the water shader already had lots of motion.
  - Players couldn’t easily tell when a wave was actually triggered.
  - Debugging shader timing + script timing took a lot of effort.
  - For the jam timeline, it was slower to iterate compared to using simple 3D mesh waves.
That's why we switched to Sho's new idea, big visible 3D waves with clear collision. 


## Current Status

- This shader-based spawned wave system is **not used in the main gameplay path** anymore.
- The working approach now is Sho’s **HyperRealisticWave** system:
  - Separate `Area3D` waves spawned along the `TrackPath`.
  - Clear collision and visual feedback.
- However, this attempt is still useful as:
  - A reference for how to sync a 3D object with a vertex shader.
  - A starting point for future projects that want **fully shader-driven** local waves.

## Lessons Learned

- Trying to tie gameplay directly into shader movement is possible, but slow to iterate.
- Small shader bumps are easy to hide inside noisy water animation.
- For game feel, big mesh-based waves communicate better to players.
- Even if a feature doesn’t ship, documenting it helps preserve knowledge for the team.

