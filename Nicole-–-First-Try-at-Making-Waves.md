This was my first attempt at doing waves before we switched to Sho’s new system. The water shader and floating setup were already made by Sho. I just tried to make the water react a bit more to what the boat was doing.

Originally, what I wanted was a small ripple or bump to appear right where the boat hit the water, instead of only having the big global waves the shader already had. So I added a few extra values to the water script and shader for “ripple centers” and timers. The shader would lift the water slightly at those spots and then fade it out. It technically worked, the boat could read the wave height correctly, and nothing broke, but the ripples were really subtle. The Wind Waker water moves so much already that my little bumps were basically invisible.

Today I cleaned all of that up and rebuilt the system properly inside a new branch. Instead of relying only on shader bumps, I made a working “WaveSpawnerRows” script that spawns a row of wave bumps ahead of the boat, plus a new WaveRipple scene that makes an actual mesh ripple appear every time the boat hits the water or moves with the wave. It finally reacts the way I originally wanted in Version 1, just without breaking things or syncing badly with Sho’s shader. This version works consistently, doesn’t sink the boat, and the ripples show up only when the boat actually moves forward.

Even though the shader-only ripple version didn’t make it into the final game, it helped me understand how the water math works, how the boat samples height, and how to pass arrays safely into a shader. And now with the updates I added today, the idea behind Version 1 is fully working in a cleaner, more stable way.

Here’s what the ripples looked like when I was testing them: <br>
[My First Wave Attempt with Ripples](https://youtu.be/YwaSnIZ5uOM)

In the video, the boat is just moving around normally. The ripple appears when the boat lands back onto the water after a jump or drop. It shows up as a small circle behind the boat that expands and fades fast. Back then, because the water motion was already strong, the ripple effect blended in easily, which is why we didn’t keep that version. Now the new ripple system does the same thing, just way more visible and reliable.

That’s pretty much it. The shader-only version didn’t make it into the final game, but I kept the branch because it was my first try at waves, and it helped me learn how the water works. Today’s updates brought that idea back in a cleaner way inside the new branch.