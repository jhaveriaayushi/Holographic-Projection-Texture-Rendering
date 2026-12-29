# Holographic Projection for Visual Illusions

My fourth-year Engineering project at the University of Cambridge (2024): using holograms to project textures that appear to have real depth.

![Bubble wrap projected onto my layered screen and onto a flat surface](images/bubble-wrap.png)

*A bubble wrap texture on my layered screen (left) and on an ordinary flat surface (right). My own photos.*

## What is holographic projection?

An ordinary projector works like a stencil: it blocks light where the picture should be dark. A holographic projector instead **steers** the light to where the picture should be bright.

1. A laser shines on a tiny screen of pixels.
2. Each pixel slightly delays the light that hits it (its *phase*).
3. The light waves spread out and overlap. This is called *diffraction*. Where they line up they make bright spots, and where they oppose each other they cancel.
4. The result is a picture on the other side.

The pattern on the pixels is the **hologram**. It looks like random speckle, and acts like a very complicated diffraction grating.

### Where the Fourier transform comes in

A Fourier transform describes a picture as a sum of simple ripples. Light does this naturally: the image far from the hologram (or at the focus of a lens) is approximately the Fourier transform of the pattern on the screen.

So to show a chosen picture, the computer works backwards, using the inverse Fourier transform to find a pattern that will produce it.

**Holographic engineering** is the work of making this happen in practice: the optics, the hardware and the algorithms that calculate the patterns.

## Why algorithms matter

My display could only give each pixel one of two phase values. That loses information, which adds noise, a mirror-image copy and other unwanted light. Different algorithms cope with this in different ways. I learned how each of these works and how to code them in MATLAB and Python.

| Algorithm | The idea | In my tests |
|---|---|---|
| Naive | Calculate the pattern once and round it to two values | No recognisable image |
| Gerchberg-Saxton | Go back and forth between pattern and image, improving each time | Recognisable, but noisy |
| Direct Binary Search | Flip one pixel at a time and keep changes that help | Studied; much slower |
| One-Step Phase Retrieval (OSPR) | Show several noisy versions quickly, so the eye averages out the noise | Clearest, and the one I used most |
| Adaptive OSPR | Each version corrects for the noise in the one before | Studied |

## Taking it further: texture and depth

**The point of the project** was to make a projected texture, such as bubble wrap or water, look three-dimensional.

First I tried holograms that focus at different distances. With pictures big enough to show detail, the layers blurred into one another unless they were about 25 cm apart, far too much for a surface texture.

So I moved the depth into the screen:

1. Treat the picture as a depth map, where brighter means closer.
2. Split it into a few brightness levels.
3. Project it onto stacked semi-transparent sheets and view from the back. Brighter areas show through more layers, so they seem to stand out.

This gave visible depth, especially around hard edges. The trade-off is that the sheets scatter light, so the picture is less sharp than on a flat surface.

![A test image of nested squares and its projection from the front and back](images/layered-depth-test.png)

I also pre-warped images so they can be projected onto tilted and curved surfaces.

![Warped checkerboard projected onto a light bulb](images/sphere-warp.png)

## Optimising the hologram algorithms

I also worked on optimising the Fourier transform based hologram algorithms, including the Fresnel versions, which focus images at chosen distances. That code builds on work started by someone else, so I can't share it here.

## Contents

| File | What it is |
|---|---|
| [Presentation](presentation.pdf) | **Start here.** A shorter, visual overview of the project |
| [Full report](Holographic%20Projection%20for%20Visual%20Illusions.pdf) | Theory, experiments and results (public version) |
| [make_layers.m](make_layers.m) | Splits a depth map into brightness levels, with uniform, normal or quantile thresholds |
| [warp_sphere.m](warp_sphere.m) | Pre-distorts an image so it looks undistorted on a ball |
| [run_demo.m](run_demo.m) | Runs both on test images it creates itself |

Some images have been removed from the public report, and their places are marked.

## Running the code

    run_demo

The code files here are only examples, not all the code from the project. They are simplified rewrites in MATLAB of parts of it. They run in GNU Octave and need no input images.

## Credits

Supervised by Prof. Tim Wilkinson. Jinze Sha shared hologram generation code that gave me my starting point. Code from the Cambridge CMMPE group is not included here.
