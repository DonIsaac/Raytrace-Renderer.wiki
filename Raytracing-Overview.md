# What is Raytracing?

Raytracing is a method of 3D rendering that allows for photo realistic images. However, this comes at a price: raytracing cannot be used for real time rendering because it takes too long. If you are interested in real-time rendering, look into [OpenGL](https://www.opengl.org/). 

# How Does it Work?

In the real world, photons come out of a light source, which then bounce off a number of objects before hitting your eyes. However, light sources produce what is basically an infinite amount of photons in all directions, most of which we don't even see. Obviously, this is computationally impossible. However, another approach to this is tracing the light rays backwards, from our eyes to the objects in the scene, and then to the light source. This is the essence of raytracing. 