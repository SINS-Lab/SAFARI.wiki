SAFARI is a classical scattering simulation code. This code minimizes the number of trajectories that must be computed in order to achieve a given energy and angular resolution in an ion-scattering simulation with a surface. There are three main modes of SAFARI:

     * Chain mode- computes straight line positions of the ion with the surface atoms.

     * Monte Carlo- computes trajectories for millions of particles that scatter for a surface and then computes how many 
     of these trajectories actually reach our detector.

      * Adaptive grid mode -subdivides the unit cell and creates the impact of the ion with the surface.
      in this mode the code it optimized to compute only the trajectories that reach the detector.
                --This is optimized for planar surfaces. Here the ion interacts with n nearest surface atoms at all times
 
The ion and surface atom trajectories were calculated by Hamilton’s equations of motion through the action of a conservative potential. which includes:
       -Interactions between surface atoms
       -Ion-surface atom couplings

Interaction potential= Repulsive term + attractive term:

![repulsiveequation](https://latex.codecogs.com/gif.latex?V_%7Brep%7D%28r%29%3D%20%5Csum_%7Bi%3D1%7D%5En%7BV_%7Bpair%7D%28r_i%29%7D)
Above is the repulsive potential term where the repulsive potential is the potentials of the surface atom pairs that interact near the ion that scatters off of the surface. Meanwhile the attractive term is given by the image charge the ion has near the surface via:

![attractiveequation](https://latex.codecogs.com/gif.latex?V_%7Battr%7D%28z%29%20%3D%20%5Cfrac%7B-e%5E2%7D%7B%5Csqrt%7B16%20%5Ccdot%20%28z-z_%7B0%7D%29%5E2%20&plus;%20%5Cfrac%7Be%5E4%7D%7BV_%7Bmin%7D%5E2%7D%7D%7D)

The angles in SAFARI:
𝜃 measured with respect to optical surface 
𝜙 measured with respect to the x-y coordinate system. 
Where 45^{𝑜} in SAFARI in x-y coordinate system is akin to 240^{𝑜} with respect to [2 ̅1 1]

-----------------------------------------------------------------------------------------------------------------
Where SAFARI got its name: Most likely source is the funny language in the code that talks about going a journey around the surface in the adaptive grid mode. That is, it's literally a SAFARI.
-----------------------------------------------------------------------------------------------------------------

D. Goodstein et al., Journal of Vacuum Science & Technology, 6, 703 (1988).

D. Goodstein, S. Langer, B. Cooper. “An efficient algorithm for the simulation of hyperthermal energy ion scattering.” Journal of Vacuum Science & Technology 1988; 6: 703-707. DOI = 10.1116/1.575158.

M. P. Ray et al., Physical Review B, 79, 155446-1, (2009).

M. P. Ray et al., Nuclear Instruments and Methods in Physics Research B., 267, 615,  (2009).

Sosolik, C.E., PhD thesis, Cornell University, (2001).
