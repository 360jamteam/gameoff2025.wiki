This was my first attempt at doing waves before we switched to Sho’s new system.
The water shader and floating setup were already made by Sho — I just tried to make the water react a bit more to what the boat was doing.

What I wanted was a small ripple or bump to appear right where the boat hit the water, instead of only having the big global waves the shader already had. So I added a few extra values to the water script and shader for “ripple centers” and timers. The shader would lift the water slightly at those spots and then fade it out.

It technically worked: the boat could read the wave height correctly, and the shader didn’t break. The problem was that the ripples were really subtle. The Wind Waker-style water was already moving a lot, so my little bumps were hard to see unless you were staring right at them. After some testing, it made more sense to move to Sho’s HyperRealisticWave meshes, since those are way easier to notice and debug.

Even though this version isn’t used anymore, it was still helpful. I learned how the shader math actually lines up with the mesh, how the boat samples the water height, and how to pass arrays into a shader without breaking it.

Here’s what the ripples looked like when I was testing them: <br>
[My First Wave Attempt with Ripples](https://youtu.be/YwaSnIZ5uOM)

In the video, the boat is just moving around normally. The ripple appears when the boat lands back onto the water after a jump or drop. It shows up as a small circle behind the boat that expands and fades fast. Because the main water motion is already strong, the ripple effect blends in easily, which is basically why we didn’t keep this version.

That’s pretty much it. It didn’t make it into the final game, but I kept the branch because it was my first try at waves, and it helped me understand about how the water works,