# API Reference
# !! JUST A TEMPLATE AT THE MOMENT
This page provides an overview of the main modules and functions available in the **hydro_glasses** project. Use this reference to understand the functionality provided by the codebase.

## Modules

### `spectra`
This module contains functions to compute hydrodynamical spectra for glasses.

#### Functions:
- `compute_spectrum(data: ndarray) -> ndarray`
  - **Description**: Computes the hydrodynamical spectrum for the given data.
  - **Parameters**:
    - `data` (ndarray): Input data for spectrum computation.
  - **Returns**: Computed spectrum as an ndarray.

---

### `lattice_dynamics`
This module provides tools to analyze the lattice dynamics of glasses.

#### Functions:
- `analyze_dynamics(structure: ndarray) -> dict`
  - **Description**: Analyzes the lattice dynamics of the given structure.
  - **Parameters**:
    - `structure` (ndarray): Input structure data.
  - **Returns**: A dictionary containing analysis results.

---

### `utils`
This module includes utility functions for data preprocessing and visualization.

#### Functions:
- `preprocess_data(raw_data: ndarray) -> ndarray`
  - **Description**: Preprocesses raw data for further analysis.
  - **Parameters**:
    - `raw_data` (ndarray): Raw input data.
  - **Returns**: Preprocessed data as an ndarray.

- `plot_spectrum(spectrum: ndarray) -> None`
  - **Description**: Plots the computed spectrum.
  - **Parameters**:
    - `spectrum` (ndarray): Spectrum data to be plotted.
  - **Returns**: None.

---

## Usage Examples

Refer to the [Examples](Examples) page for detailed usage examples of these functions and modules.

For further details, explore the source code or contact the maintainers.