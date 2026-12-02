Code developed to operate a Mueller Matrix Microscope, May 2026 - . 

Mueller matrices are a powerful tool for demonstrating how thin film materials affect the polarization states as light passes through the material. The programs are designed to be run in conjunction with an IDS camera, and assumes an optical setup described in the attached article by Oriol Arteaga, page 6.

Easy user setup contains all necessary code and functions to run and process a Mueller Matrix. Necessitates using IDS camera code as a backend (not included here). Is able to capture and calculate raw stokes vectors (using any number of capture angles), a flat field correction, background subtraction correction, Mueller Matrix (first three rows; restores the final row if the matrix is indicated to be nondepolarizing. Necessitates at least 4 angles for capture), and specific functions to see individual Mueller elements. Also calibrates the motor to a correct 0 degree position, and calculates the frequency dependent birefringence of the rotating quarter waveplate through a best-fit analysis.

All work done under the supervision of Professor Richard Douglas Robinson, Duffield College of Engineering, Cornell University.
