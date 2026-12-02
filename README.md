# Differential Geometry Lecture Notes

**Wang Yuyao** · [Read the notes (PDF)](./Differential_Geometry.pdf) · [LaTeX source](./main.tex)

How much of a curve can you recover from the way it bends and twists? Part I starts with this question for curves in Euclidean space, then studies surfaces through their fundamental forms, geodesics, and curvature. Part II returns to a familiar object, the tangent vector, and builds the machinery to define it on an abstract smooth manifold.

## Contents

Page numbers refer to the numbers printed in the notes. The chapter titles link to their LaTeX source files.

| Part I · Classical differential geometry | Pages | Topics |
| --- | ---: | --- |
| [0. Introduction](./introduction.tex) | 2 | The questions of curve reconstruction, enclosed area, and shortest paths |
| [1. Curve theory](./curve.tex) | 3–19 | Arc length, Frenet frames, curvature and torsion, the fundamental theorems of plane and space curves, turning number, and the isoperimetric inequality |
| [2. Surface theory](./surface%20theory.tex), §§2.1–2.5 | 20–52 | Regular surfaces, the Gauss map, the three fundamental forms, minimal surfaces, and Gaussian curvature |
| Chapter 2, §§2.6–2.8 | 52–80 | Geodesics, Christoffel symbols, the Gauss–Codazzi equations, Bonnet’s theorem, polyhedral angle defects, Gauss–Bonnet, and Poincaré–Hopf |

| Part II · Modern differential geometry | Pages | Topics |
| --- | ---: | --- |
| [3. Smooth manifolds](./smooth_manifolds.tex) | 82–101 | Topological manifolds, charts and smooth atlases, projective spaces, and manifolds with boundary |
| [4. Smooth maps between manifolds](./smooth%20map%20between%20manifolds.tex) | 102–109 | Smooth functions, maps in local coordinates, and diffeomorphisms |
| [5. Partition of unity](./partitions%20of%20unity.tex) | 110–115 | Bump functions, partitions of unity, extension of smooth functions, and exhaustion functions |
| [6. Tangent vectors](./tangent%20vectors.tex) | 116–130 | Tangent vectors as derivations and as velocities of curves, differentials of maps, coordinate bases, and the tangent bundle |

[Appendix A](./main.tex) (p. 131) collects the chain rule and the inverse and implicit function theorems.

## Three questions to explore

- **What connects a catenoid and a helicoid?** In §2.4.3 (p. 43), the Weierstrass–Enneper representation gives a family of minimal surfaces. Two choices of the same angle parameter produce the catenoid and the helicoid.
- **Where does the curvature of a cube sit?** In §2.7.5 (p. 70), each vertex has three right angles around it, leaving an angle defect of $\pi/2$. The eight defects add to $4\pi$. The notes repeat the calculation for all five Platonic solids and track the boundary angles when two faces are removed.
- **Why must a tangent vector field on a sphere vanish somewhere?** Section 2.8 (p. 77) defines the index of an isolated zero. Poincaré–Hopf relates the sum of these indices to the Euler characteristic, giving the hairy ball theorem on the two-sphere.

## Working with the source

Open [main.tex](./main.tex) as the root document in your LaTeX editor. It sets the chapter order and loads the individual files linked above. The [compiled PDF](./Differential_Geometry.pdf) includes a clickable table of contents.

[MIT License](https://opensource.org/licenses/MIT)
