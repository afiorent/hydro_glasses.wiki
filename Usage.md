# 📖 Usage Guide

## Overview

**Hydro_glasses** computes the **Vibrational Dynamical Structure Factor (VDSF)** and related quantities from atomistic inputs, with a focus on disordered systems such as glasses. The tool supports both **direct diagonalization** and the **Haydock-Lanczos iterative method**, enabling efficient analysis of large systems.

---

## 🔧 Required Inputs

To use `Hydro_glasses`, the following inputs are required:

### 1. Atomic Configurations
- Format: [`ase.Atoms`](https://wiki.fysik.dtu.dk/ase/ase/atoms.html) object
- Describes the atomic structure of the system (e.g., a supercell of a glass or crystal)

### 2. Second Interatomic Force Constants (IFC2)
- Format: 3D array or sparse matrix
- Defines the harmonic interactions between atoms

> 💡 **Tip:** For large systems, it is strongly recommended to provide the **dynamical matrix** (`dynmat`) as a **sparse function** to significantly accelerate the calculations.

### 3. (Optional) Anharmonic Linewidths
- Format: Frequency-dependent linewidths per vibrational mode
- Used for **quasi-harmonic corrections** in spectral and thermal conductivity calculations

---

## 📊 VDSF Calculation

The **Vibrational Dynamical Structure Factor (VDSF)** characterizes the vibrational spectrum in reciprocal space. Two methods are available:

### ✅ 1. Direct Diagonalization
- Suitable for small to medium-sized systems
- Computes exact vibrational modes and frequencies

### 🚀 2. Haydock-Lanczos Algorithm *(Recommended for Large Systems)*
- Iterative method that avoids full diagonalization
- Scales efficiently with system size
- Provides an accurate approximation of the VDSF

> 📌 For large supercells or glassy systems, the **Haydock-Lanczos method** is strongly recommended for performance and scalability.

---
> Important:
As explained in the main reference (DOI: 10.1103/PhysRevB.109.224202), the **Haydock-Lanczos method** returns $\frac{2\pi}{|\omega|}[S_b(\omega,Q)+S_b(-\omega,Q)]$, where S_b is the VDSF for polarization b as computed from the direct diagonalization. To directly obtain the linewidth from this spectrum, the 'DHO' fitting function is suggested instead of the 'Lorentzian' one. The compatibility between the two methods is showcased in the examples.

## 🌡️ Hydrodynamic Extrapolation

The computed VDSF can be used to evaluate the **Quasi-Harmonic Green-Kubo Lattice Thermal Conductivity** through **hydrodynamic extrapolation** methods. This enables:

- Estimation of thermal conductivity in the long-wavelength limit
- Effective modeling of complex or disordered vibrational spectra

---