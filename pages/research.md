---
layout: page
title: Research
permalink: /research/
---

## Parallel Remeshing

<video autoplay loop muted playsinline controls style="max-width: 100%;">
  <source src="{{ site.baseurl }}/assets/simulations/isotropic-parallel-remesh.webm" type="video/webm">
  Your browser does not support WebM video.
</video>

*Isotropic remeshing with MPI + OpenMP, using graph coloring and maximal independent sets.*

## CFD in CUDA

<div style="display: flex; flex-wrap: wrap; gap: 1rem;">
  <figure style="flex: 1 1 250px; min-width: 0; margin: 0;">
    <video autoplay loop muted playsinline controls style="width: 100%;">
      <source src="{{ site.baseurl }}/assets/simulations/colliding-rings-mesh.mp4" type="video/mp4">
    </video>
    <figcaption>Adaptive octree following two colliding vortex rings: a cut through the 3D mesh, coloured by vorticity. Level 9, up to 2.5 million cells, where a uniform grid would need 134 million.</figcaption>
  </figure>
  <figure style="flex: 1 1 250px; min-width: 0; margin: 0;">
    <video autoplay loop muted playsinline controls style="width: 100%;">
      <source src="{{ site.baseurl }}/assets/simulations/taylor-green.mp4" type="video/mp4">
    </video>
    <figcaption>3D Taylor–Green vortex (incompressible, Re = 800) breaking up into turbulence: vortices (λ<sub>2</sub> surfaces), coloured by vorticity. Level 7, up to 1.25 million cells.</figcaption>
  </figure>
</div>

*Adaptive simulations with [Basilisk](http://basilisk.fr) on its cell-based octree, running in CUDA. The Navier–Stokes solver runs on the GPU in double precision; the CPU refines and coarsens the tree.*

*Hardware: one laptop with an NVIDIA RTX A3000 (6 GB) and an Intel Core i9-11950H, CUDA 13.5. The runs took about 4 minutes (rings, 1061 steps) and 1 minute (Taylor–Green, 330 steps).*

*Code: [github.com/basilkottilingal/basilisk-cuda-tree](https://github.com/basilkottilingal/basilisk-cuda-tree), [https://basilisk.fr/sandbox/AhmedBasil/cuda-tree/README.md](https://basilisk.fr/sandbox/AhmedBasil/cuda-tree/README.md)*
