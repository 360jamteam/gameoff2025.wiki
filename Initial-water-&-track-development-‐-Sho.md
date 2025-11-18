## Water

Having been warned that 3D water was a challenging problem on its own (without considering the rest of the game), I was on the lookout for ways to get this handled simply and early. After some research, I came up with two water demo scenes:


<img width="600" src="https://github.com/user-attachments/assets/817a8d4d-0496-42d3-ac77-b42db534050f" />

The above water VisualShader, which I set up following this youtube video: [Tutorial: Simple 3D Water in Godot 4 - Bramwell](https://www.youtube.com/watch?v=XjCh2cN3Mfg) 

<img width="600" src="https://github.com/user-attachments/assets/30c14043-3a3d-4400-a673-bc25a8ccdf68" />

This [CC0 Wind Waker-style water shader](https://godotshaders.com/shader/wind-waker-water-no-textures-needed/), by NekotoArts.

![1 buoyancy](https://github.com/user-attachments/assets/ef561c02-6e40-4b2a-a06b-326f0c6c1fee)

Both options looked neat, but I had an easier time implementing buoyancy using the shader water height with the Wind Waker shader since it was coded rather than created in the VisualShader editor with nodes. So we went with that! 


## Track

After William took over and added a sweet controllable boat with a camera, it was time to give the boat somewhere to go besides the small square of water I had implemented the shader on. 

Our inspiration for the boat tricks is the snowboarding game, SSX Tricky (credit to William), and while our track would be flat instead of having jumps like SSX Tricky does, it did make sense to have some barriers to keep the boat on the track.

I went something I was familiar with from Assignment 2: a winding track built off a Path3D. This time though, I skipped the splines and spacefilling curves and just made the curve in the editor.

<img width="300" src="https://github.com/user-attachments/assets/3b478544-fc42-432f-ae3f-b5f0b70b6c91" /><img width="300" src="https://github.com/user-attachments/assets/28d37c38-7696-4f78-b90e-ceffe7b7b0d8" />

_Left: A2 Racetrack with splines and Hilbert curve, Right: Early boat track using editor curve_

Also because of A2, I was already somewhat familiar with generating a mesh along a curve using triangles. The walls will eventually be invisible or demarcated in a nicer way, but the red is good for now.

<img width="600" src="https://github.com/user-attachments/assets/162a9827-a990-41a5-b3f3-796603b94b73" />

_Larger, non-looping track_



## Collision

Now that there was something to bump into, it was time to drive around and see how the track felt! I added a very simple jump to the boat controls so I could get a feel for how that worked with the track. 

...This was where the physics started to get funky:

![3 collision1](https://github.com/user-attachments/assets/67575184-0927-4982-a885-09d6c05c6f96) 

- **Problem:** When the boat collided with a wall, it would do things like pull itself to face the wall and/or start flipping and spinning out (in a non-cool way).

- **Problem:** The boat went one speed in the water (where it was affected by forces that helped it float instead of fall down into nothingness) and then one much, much faster speed when jumping in the air and not experiencing any velocity damping.

- **Problem:** Adding a jump seemed to have made the code for getting the boat upright again (which worked perfectly when the boat was simply floating around in the water sqaure) not work properly, and the boat would no longer right itself.

![3 collision3](https://github.com/user-attachments/assets/c583d17b-f90e-48fb-9be4-fd0354dd6c94)

### _Cue debugging montage._ 

It was now far less nausea-inducing! Here was what I did:

- Skimmed the RigidBody3D docs and saw 
  - _"It cannot be controlled directly, instead, you must apply forces to it (gravity, impulses, etc.), and the physics simulation will calculate the resulting movement, rotation, react to collisions, and affect other physics bodies in its path."_ 
  - Our current `recoverBoat()` was directly adjusting the boat's transform, so I switched it over to use force applications instead. This helped a bit! But now the boat kept getting stuck upside down in the water.

- Set the wall friction to 0.0, which allowed the boat to slide along the wall when it hit it, instead of getting pulled to face it.

- Increased the mass of the boat's rigid body, and only allowed the forward and backward force applications from the [W] and [S] keys if the boat was in the water, so it could no longer get huge speed boots just by being in the air.

- Got advice from Nicole, who suggested increasing the `recoverSpeed` value in the `recoverBoat()` function. My increase to the boat's mass had made it so it needed WAY more juice to get back up, and when the small increases I had previously made didn't do what I wanted, I had assumed that the issue was more complicated. Nope! Turns out it was that simple.

- Went back to the docs and read any applicable physics sections in detail. Caught a few more mistakes we were making that the docs said could lead to odd physics behaviour: 
  - I had scaled the boat's collision object in the editor, and 
  - our inputs (and subsequent force applications) were happening in `_physics_process()` instead of `_integrate_forces()`. 
  - Neither of those mistakes were responsible for the issues I was having, but it was good to make sure they wouldn't cause different issues down the line.

## The results, after adding in Sunny's squid obstacles and giving them some collision: 
[Youtube: n0 l0ng3r 5tu(k und3r th3 w4v3z](https://www.youtube.com/watch?v=v34BieuV74w)
