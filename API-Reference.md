# API Reference

This page provides detailed documentation for the three main modules in the hydro_glasses package.


1. hydro_glasses.amorphous_tools: generation of acoustic-like plane-wave vectors and computation Vibrational Dynamical Structure Factor (VDSF) from direct diagonalization of the disordered dynamical matrix. 
2. hydro_glasses.lanczos: computation of the VDSF using the iterative Haydock-Lanczos algorithm. No diagonalization needed.
3. hydro_glasses.hydrodynamic: extrapolation of the speed of sound and acoustic attenuation from the VDSF. Computation of the hydrodynamic contribution to thermal conductivity.

## hydro_glasses.amorphous_tools

Module for computing vibrational density of states functions (VDSF) and dynamic structure factors from direct diagonalization of amorphous systems. This module generates plane wave vectors with longitudinal and transverse polarizations for analyzing disordered materials.

### Core Functions

#### `compute_SQomega(Q_list, eigval, eigvec, positions, reciprocal_cell, **kwargs)`

Computes the dynamic structure factor from direct diagonalization.

**Parameters:**
- `Q_list` (list): List of triplets of integers corresponding to Q-points in reciprocal space
- `eigval` (ndarray): Eigenvalues from harmonic diagonalization
- `eigvec` (ndarray): Eigenvectors from harmonic diagonalization  
- `positions` (ndarray): Atomic positions array of shape (T, natm, 3)
- `reciprocal_cell` (ndarray): 3x3 reciprocal cell matrix
- `cutoff` (float, optional): Frequency cutoff in THz
- `nomega` (int, optional): Number of frequency points. Default is 1000
- `use_soft` (bool, optional): Include soft modes. Default is True
- `domega` (float, optional): Frequency broadening parameter. Default is 0.01
- `is_anharmonic` (bool, optional): Use anharmonic linewidths. Default is False
- `gammas` (ndarray, optional): Anharmonic linewidths array
- `vectorize` (bool, optional): Use vectorized computation. Default is True
- `print_timing` (bool, optional): Print timing information. Default is False

**Returns:**
- `tuple`: (Q, omega_domain, SQ)
  - `Q` (ndarray): Q-vectors in Cartesian coordinates
  - `omega_domain` (ndarray): Angular frequency array
  - `SQ` (dict): Dynamic structure factor with keys 'L' (longitudinal) and 'T' (transverse)

#### `compute_phi_Q(Q_list, reciprocal_cell, pos, fix_eperp=None, cell_sym=False)`

Computes pseudo-plane-wave states with longitudinal and transverse polarizations.

**Parameters:**
- `Q_list` (list): List of triplets of integers for Q-points in reciprocal space
- `reciprocal_cell` (ndarray): 3x3 reciprocal cell matrix
- `pos` (ndarray): Atomic positions array
- `fix_eperp` (ndarray, optional): Fixed perpendicular polarization vectors
- `cell_sym` (bool, optional): Use cell symmetry for polarizations. Default is False

**Returns:**
- `tuple`: (exp_i_Q_dot_R_L, exp_i_Q_dot_R_T)
  - Longitudinal and transverse plane wave components

## hydro_glasses.lanczos

Module implementing Lanczos algorithms for computing vibrational spectra.

### Spectrum Computation

#### `spectrum(A, v, k, omega_array, eta, return_chain=False, use_ortho=False, norm_A=1)`

Computes spectrum using Lanczos method.

**Parameters:**
- `A` (ndarray): Symmetric matrix of shape (n, n)
- `v` (ndarray): Initial vector of shape (n,)
- `k` (int): Number of Lanczos iterations
- `omega_array` (ndarray): Array of angular frequencies
- `eta` (float): Imaginary part of z = omega + i*eta
- `return_chain` (bool, optional): If True, returns alpha and beta arrays. Default is False
- `use_ortho` (bool, optional): If True, uses orthogonalized algorithm. Default is False
- `norm_A` (float, optional): Normalization factor for A. Default is 1

**Returns:**
- `ndarray` or `tuple`: Spectrum, or (spectrum, alpha, beta) if return_chain=True


### Core Lanczos Functions

#### `lanczos_cheap(A, v, k, last2=False)`

Memory-efficient Lanczos algorithm.

**Parameters:**
- `A` (ndarray): Symmetric matrix of shape (n, n)
- `v` (ndarray): Initial vector of shape (n,)
- `k` (int): Number of iterations
- `last2` (bool, optional): If True, returns last two vectors. Default is False

**Returns:**
- `tuple`: (alpha_array, beta_array) or (alpha_array, beta_array, v, v_minus) if last2=True

#### `lanczos_ortho(A, u_in, nsteps)`

Orthogonalized Lanczos algorithm.

**Parameters:**
- `A` (ndarray): Symmetric matrix of shape (n, n)
- `u_in` (ndarray): Initial vector of shape (n,)
- `nsteps` (int): Number of iterations

**Returns:**
- `tuple`: (T, U)
  - `T` (ndarray): Tridiagonal matrix of shape (nsteps, nsteps)
  - `U` (ndarray): Orthonormal basis vectors of shape (n, nsteps)

### Utility Functions

#### `continued_fraction(a_coefficients, b_coefficients)`

Computes continued fraction value.

**Parameters:**
- `a_coefficients` (list or ndarray): 'a' coefficients of continued fraction
- `b_coefficients` (list or ndarray): 'b' coefficients of continued fraction

**Returns:**
- `float` or `complex`: Value of continued fraction

#### `recompute_spectrum(alpha, beta, z2)`

Recomputes spectrum using continued fraction method.

**Parameters:**
- `alpha` (ndarray): Alpha coefficients from Lanczos algorithm
- `beta` (ndarray): Beta coefficients from Lanczos algorithm
- `z2` (ndarray): Array of squared complex frequencies

**Returns:**
- `ndarray`: Imaginary part of spectrum







## hydro_glasses.hydrodynamic

Module for analyzing hydrodynamic properties and thermal conductivity in glasses.

### Main Functions

#### `compute_disorder_widths(spectrum, qmax=1, qmax_c=0.4, fit_func='DHO', eta=0)`

Computes disorder linewidths from spectrum peak fitting.

**Parameters:**
- `spectrum` (dict): Dictionary containing the spectrum data
- `qmax` (float, optional): Maximum wavevector for analysis. Default is 1
- `qmax_c` (float, optional): Maximum wavevector for sound velocity fitting. Default is 0.4
- `fit_func` (str, optional): Fitting function ('DHO', 'lorentzian', 'gaussian'). Default is 'DHO'
- `eta` (float, optional): Broadening parameter. Default is 0

**Returns:**
- `dict`: Dictionary with keys 'q', 'Gamma', 'Gamma_std', 'omega', 'c_sound'

#### `fit_disorder_widths(fit_dict, qmax=0.5, power=2, eta=0)`

Fits disorder widths with power law dependence.

**Parameters:**
- `fit_dict` (dict): Dictionary from `compute_disorder_widths`
- `qmax` (float, optional): Maximum wavevector for fitting. Default is 0.5
- `power` (int, optional): Power law exponent. Default is 2
- `eta` (float, optional): Broadening parameter. Default is 0

**Returns:**
- `dict`: Dictionary with fitted coefficients for each branch

#### `hydrodynamic_contribution(spectrum, T, q_max=None, omega_max=None, **kwargs)`

Computes the hydrodynamic contribution to thermal conductivity.

**Parameters:**
- `spectrum` (dict): Dictionary with dynamic structure factors
- `T` (float): Temperature in Kelvin
- `q_max` (float, optional): Cutoff wavevector for propagons
- `omega_max` (float or dict, optional): Cutoff frequency for propagons
- `omega_min` (float, optional): Minimum frequency. Default is 0
- `is_interpolate` (str, optional): Interpolation method ('spline', 'square', '2&4'). Default is 'spline'
- `harmonic_eta` (float, optional): Harmonic broadening parameter
- `boundary_thickness` (float, optional): Sample thickness for boundary scattering
- `anharmonic_gamma` (function, optional): Anharmonic linewidth function
- `linear_dispersion` (bool, optional): Use linear dispersion relation. Default is True
- `fit_func_Gamma` (str, optional): Function for Gamma fitting. Default is 'lorentzian'
- `first_omega_max` (float, optional): Intermediate cutoff for some interpolation methods

**Returns:**
- `tuple`: (integT, integL, total, debug_dict)
  - `integT` (float): Transverse hydrodynamic contribution
  - `integL` (float): Longitudinal hydrodynamic contribution  
  - `total` (float): Total hydrodynamic contribution
  - `debug_dict` (dict): Dictionary with intermediate quantities for debugging

#### `compute_hydro_integral(omega_T, omega_L, gamma_T, gamma_L, c_sound, T)`

Computes hydrodynamic integral with given parameters.

**Parameters:**
- `omega_T` (ndarray): Transverse frequency array
- `omega_L` (ndarray): Longitudinal frequency array
- `gamma_T` (ndarray): Transverse linewidth array
- `gamma_L` (ndarray): Longitudinal linewidth array
- `c_sound` (dict): Sound velocities with keys 'T' and 'L'
- `T` (float): Temperature in Kelvin

**Returns:**
- `tuple`: (integT, integL) - transverse and longitudinal contributions

### Utility Functions

#### `calculate_heat_capacity(omega, temp)`

Calculates the heat capacity per mode.

**Parameters:**
- `omega` (ndarray): Angular frequency array
- `temp` (float): Temperature in Kelvin

**Returns:**
- `ndarray`: Heat capacity per mode in J/K

#### `dos_omega_T(omega, cT)` / `dos_omega_L(omega, cL)`

Compute density of states for transverse/longitudinal modes in Debye model.

**Parameters:**
- `omega` (ndarray): Angular frequency array
- `cT`/`cL` (float): Transverse/longitudinal sound velocity

**Returns:**
- `ndarray`: Density of states

