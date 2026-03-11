# DD1354 fluid simulation

This is a project in the course DD1354 at KTH about simulating fluids using particle-based methods in Unity. I will be using this file to document progress on the project.

# Week 1

Here is an image showcasing the simulation. It is running at around 60 fps on my CPU and uses 1000 particles to represent the fluid. 

<img width="1234" height="713" alt="image" src="https://github.com/user-attachments/assets/ceb8e129-ec83-476b-b2bd-e024928f885b" />

There are some issues with particles clumping around the border and the simulation can be quite unstable unless you use a very small time step. However, the fluid still looks nice enough to showcase.

Originally I had planned to run the simulation on a single CPU thread, but I ended up parallelizing it anyway as it was much easier than anticipated in C#.
