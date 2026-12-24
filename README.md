# Interference Patterns and Gaussian-Beam Propagation

![Python](https://img.shields.io/badge/Python-3.14.7-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-2.5.5-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.11.2-11557C?style=for-the-badge&logo=matplotlib&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-3DA639?style=for-the-badge)

## Project Overview

This project presents a computational study of optical interference, diffraction, and Gaussian-beam propagation using Python.

The simulations are based on the physical principles of wave superposition, Young's double-slit experiment, single-slit diffraction, and Gaussian-beam optics.

## Project Objectives

- Simulate Young's double-slit interference patterns.
- Investigate the effects of wavelength and slit separation on fringe spacing.
- Study the influence of a single-slit diffraction envelope.
- Visualize Gaussian-beam propagation using two-dimensional intensity maps.
- Compare Gaussian beams with different initial beam waists.

## Tools and Libraries

- Python
- NumPy
- Matplotlib
- Jupyter Notebook

## 1. Physical Background and Governing Equations

### 1.1. Wave Superposition and Phase Difference

Light can be described as an electromagnetic wave. When two or more coherent waves overlap, the resulting electric field is determined by the principle of superposition. The total field is obtained by adding the individual electric fields.

For a monochromatic plane wave, the electric field can be expressed as

$$
E(x,t)=E_0\sin(kx-\omega t+\phi),
$$

where:

- $E_0$ is the electric-field amplitude.
- $k=2\pi/\lambda$ is the wave number.
- $\omega=2\pi f$ is the angular frequency.
- $\lambda$ is the wavelength.
- $f$ is the frequency.
- $\phi$ is the initial phase.

For two overlapping waves, the total electric field is

$$
E_{\mathrm{total}}=E_1+E_2.
$$

The resulting intensity depends on the phase difference between the waves. For coherent waves with equal amplitudes, constructive interference occurs when their phase difference is an integer multiple of $2\pi$, while destructive interference occurs when the phase difference is an odd multiple of $\pi$.

Since optical intensity is proportional to the time-averaged square of the electric-field amplitude,

$$
I\propto \left\langle E_{\mathrm{total}}^2\right\rangle,
$$

the interference pattern is determined by the relative phase of the contributing waves.

### 1.2. Young's Double-Slit Interference

Young's double-slit experiment demonstrates the interference of light passing through two narrow, coherent slits separated by a distance $d$.

For a screen located at a distance $L$ from the slits, the path difference between the two waves at a transverse screen coordinate $y$ is approximately

$$
\Delta r \approx d\sin\theta \approx \frac{dy}{L},
$$

where the paraxial approximation ($y\ll L$) has been used.

The corresponding phase difference is

$$
\Delta\phi=\frac{2\pi}{\lambda}\Delta r
=\frac{2\pi dy}{\lambda L}.
$$

For two identical coherent slits, assuming $I_0$ represents the intensity contributed by each individual slit, the resulting interference intensity is

$$
I(y)=4I_0\cos^2\left(\frac{\pi dy}{\lambda L}\right).
$$

The positions of the bright fringes are given by

$$
y_m=m\frac{\lambda L}{d},
\qquad m=0,\pm1,\pm2,\ldots
$$

Consequently, the fringe spacing is

$$
\boxed{\Delta y=\frac{\lambda L}{d}}.
$$

This relation shows that the fringe spacing increases linearly with wavelength and screen distance, while it decreases as the slit separation increases.

### 1.3. Single-Slit Diffraction Envelope

When the slits have a finite width $a$, diffraction modifies the ideal double-slit interference pattern. Each slit produces a single-slit diffraction envelope that determines the overall intensity distribution.

The normalized single-slit diffraction envelope is

$$
\left(\frac{\sin\beta}{\beta}\right)^2,
$$

where

$$
\beta=\frac{\pi a\sin\theta}{\lambda}
\approx\frac{\pi ay}{\lambda L}.
$$

Combining the diffraction envelope with the double-slit interference term gives

$$
I(y)=4I_0
\left(\frac{\sin\beta}{\beta}\right)^2
\cos^2\alpha,
$$

with

$$
\alpha=\frac{\pi dy}{\lambda L}.
$$

At $\beta=0$, the ratio $\sin\beta/\beta$ is defined by its limiting value of 1.

The resulting intensity pattern consists of closely spaced interference fringes whose amplitudes are modulated by a broader diffraction envelope. This model therefore provides a more realistic description of two finite-width slits than the ideal double-slit interference model.

### 1.4. Gaussian Beam Propagation

A Gaussian beam is a fundamental solution of the paraxial wave equation and provides an important model for describing the propagation of laser beams.

At the beam waist, located at $z=0$, the transverse intensity distribution is

$$
I(x,0)=I_0\exp\left(-\frac{2x^2}{w_0^2}\right),
$$

where $w_0$ is the beam waist radius and $I_0$ is the peak intensity at the waist.

As the beam propagates along the longitudinal coordinate $z$, its radius changes according to

$$
w(z)=w_0\sqrt{1+\left(\frac{z}{z_R}\right)^2},
$$

where the Rayleigh range is defined as

$$
z_R=\frac{\pi w_0^2}{\lambda}.
$$

At the Rayleigh range, the beam radius becomes

$$
w(z_R)=\sqrt{2}\,w_0.
$$

The two-dimensional intensity distribution during propagation is described by

$$
I(x,z)=I_0
\left(\frac{w_0}{w(z)}\right)^2
\exp\left(-\frac{2x^2}{w^2(z)}\right).
$$

Here, $x$ is the transverse coordinate and $z$ is the propagation distance. The beam radius $w(z)$ corresponds to the transverse distance at which the intensity decreases to $1/e^2$ of its on-axis value at the same propagation plane.

The Rayleigh range is proportional to the square of the initial beam waist:

$$
z_R\propto w_0^2.
$$

Therefore, beams with larger initial waist radii have longer Rayleigh ranges and exhibit slower relative divergence during propagation.

---

## 2. Numerical Methodology

The physical models introduced above are implemented numerically using Python. NumPy is used for array-based calculations and evaluation of the intensity distributions, while Matplotlib is used to generate and save the resulting figures.

The simulations are organized into four main computational tasks:

1. Ideal Young's double-slit interference.
2. Parameter sweeps involving wavelength and slit separation.
3. Double-slit interference modified by a finite-width diffraction envelope.
4. Two-dimensional Gaussian-beam propagation for different initial beam waist radii.

All physical parameters are defined in SI units during the calculations. For graphical presentation, transverse distances and beam radii are converted to millimeters where appropriate.

## 3. Project Structure

The project is organized into a simple and modular directory structure to keep the numerical implementation, simulation results, and supporting files clearly separated.

```text
optics-interference-diffraction/
│
├── notebooks/
│   └── optics_simulation.ipynb
│
├── results/
│   └── figures/
│       ├── young_double_slit.png
│       ├── wavelength_comparison.png
│       ├── slit_separation_comparison.png
│       ├── interference_with_diffraction.png
│       ├── gaussian_beam_intensity_maps.png
│       └── gaussian_beam_radius_comparison.png
│
├── src/
│
├── requirements.txt
└── README.md
```

### Directory and File Descriptions

| File or Directory | Description |
|---||---|

| `notebooks/` | Contains the main Jupyter Notebook used for the physical explanations, numerical calculations, simulations, and analysis. |
| `optics_simulation.ipynb` | The main computational notebook containing all four simulation tasks and their physical interpretations. |
| `results/` | Stores the outputs generated by the simulations. |
| `results/figures/` | Contains all figures produced during the numerical analysis. |
| `src/` | Reserved for reusable Python source code and additional modules. |
| `requirements.txt` | Lists the Python packages and their versions required to run the project. |
| `README.md` | Provides the project overview, theoretical background, computational methodology, and execution instructions. |

The main simulation workflow is implemented in a single Jupyter Notebook. The generated figures are stored separately to keep the results organized and make them easier to reference in the documentation.

The virtual environment directory (`.venv/`) is used for local development and is not required to be included when sharing the project. It can be recreated by installing the packages listed in `requirements.txt`.

## 4. Simulation Results and Figures

This section presents the numerical results obtained from the simulations. Each figure illustrates a specific physical phenomenon and demonstrates how the relevant system parameters influence the resulting intensity distributions.

### 4.1 Young's Double-Slit Interference

The first simulation investigates the interference pattern produced by two identical, coherent slits.

The intensity distribution on the observation screen is calculated using

$$
I(y)=4I_0\cos^2\left(\frac{\pi d y}{\lambda L}\right).
$$

For the selected parameters,

- Wavelength: $\lambda=500\,\mathrm{nm}$
- Slit separation: $d=0.25\,\mathrm{mm}$
- Screen distance: $L=2\,\mathrm{m}$
- Single-slit intensity parameter: $I_0=1$

the theoretical fringe spacing is

$$
\Delta y=\frac{\lambda L}{d}
=4.00\,\mathrm{mm}.
$$

The resulting intensity distribution exhibits regularly spaced bright and dark fringes. The central maximum reaches an intensity of $4I_0$, consistent with the constructive interference of two coherent waves with equal amplitudes.

![Young's double-slit interference pattern](results/figures/young_double_slit.png)

### 4.2 Wavelength Dependence

The dependence of the interference pattern on wavelength is investigated by comparing three different wavelengths while keeping the slit separation and screen distance constant.

The selected wavelengths are

$$
\lambda=450,\ 550,\ 650\,\mathrm{nm}.
$$

According to the theoretical relationship

$$
\Delta y=\frac{\lambda L}{d},
$$

the fringe spacing increases linearly with wavelength.

The numerical results are summarized below:

| Wavelength ($\mathrm{nm}$) | Fringe spacing ($\mathrm{mm}$) |
| :---: | :---: |
| 450 | 3.60 |
| 550 | 4.40 |
| 650 | 5.20 |

As the wavelength increases, the interference fringes become more widely separated. This behavior agrees with the theoretical prediction for Young's double-slit experiment.

![Wavelength comparison](results/figures/wavelength_comparison.png)

### 4.3 Slit-Separation Dependence

The effect of slit separation on the interference pattern is examined by considering three different values of $d$:

$$
d=0.20,\ 0.25,\ 0.30\,\mathrm{mm}.
$$

For a fixed wavelength and screen distance, the fringe spacing is inversely proportional to the slit separation:

$$
\Delta y\propto\frac{1}{d}.
$$

The calculated fringe spacings are

| Slit separation ($\mathrm{mm}$) | Fringe spacing ($\mathrm{mm}$) |
| :---: | :---: |
| 0.20 | 5.00 |
| 0.25 | 4.00 |
| 0.30 | 3.33 |

The results demonstrate that increasing the distance between the slits reduces the fringe spacing. Consequently, the interference fringes become more closely spaced.

![Slit separation comparison](results/figures/slit_separation_comparison.png)

### 4.4 Interference with a Finite-Width Diffraction Envelope

The ideal double-slit model is extended by taking into account the finite width of each slit.

The resulting intensity distribution is described by the product of the two-slit interference term and the single-slit diffraction envelope:

$$
I(y)=4I_0
\left(\frac{\sin\beta}{\beta}\right)^2
\cos^2\alpha,
$$

where

$$
\beta=\frac{\pi ay}{\lambda L},
\qquad
\alpha=\frac{\pi dy}{\lambda L}.
$$

Here, $a$ represents the width of each slit, while $d$ denotes the separation between their centers.

For this simulation, the slit width is

$$
a=0.05\,\mathrm{mm},
$$

and the slit separation is

$$
d=0.25\,\mathrm{mm}.
$$

Unlike the ideal double-slit pattern, the interference fringes are now modulated by a broader diffraction envelope. As a result, the intensity of the fringes decreases away from the central maximum.

The first zero of the single-slit diffraction envelope occurs at

$$
y_{\mathrm{min}}=\frac{\lambda L}{a}
=20\,\mathrm{mm}.
$$

Since the displayed observation range is limited to approximately $\pm15\,\mathrm{mm}$, the first diffraction minimum lies outside the plotted region. Nevertheless, the gradual reduction in fringe intensity due to the diffraction envelope is visible.

![Interference with diffraction envelope](results/figures/interference_with_diffraction.png)

### 4.5 Two-Dimensional Gaussian-Beam Intensity Distributions

The propagation of a Gaussian beam is investigated by calculating its transverse intensity distribution at different propagation distances.

The intensity profile is given by

$$
I(x,z)=I_0
\left(\frac{w_0}{w(z)}\right)^2
\exp\left(-\frac{2x^2}{w^2(z)}\right),
$$

where the beam radius evolves according to

$$
w(z)=w_0\sqrt{1+\left(\frac{z}{z_R}\right)^2},
$$

and the Rayleigh range is

$$
z_R=\frac{\pi w_0^2}{\lambda}.
$$

Two different beam waist values are considered:

$$
w_0=0.5\,\mathrm{mm},
\qquad
w_0=1.0\,\mathrm{mm}.
$$

For a wavelength of $\lambda=500\,\mathrm{nm}$, the corresponding Rayleigh ranges are

| Beam waist ($\mathrm{mm}$) | Rayleigh range ($\mathrm{m}$) |
| :---: | :---: |
| 0.5 | 1.571 |
| 1.0 | 6.283 |

The two-dimensional intensity maps illustrate the spatial evolution of the beams during propagation. A larger initial beam waist produces a broader transverse intensity distribution and a longer Rayleigh range.

![Gaussian beam intensity maps](results/figures/gaussian_beam_intensity_maps.png)

### 4.6 Gaussian Beam Radius Comparison

The final simulation compares the evolution of the beam radius $w(z)$ for the two selected initial waist values.

The results demonstrate that the beam with the larger initial waist maintains a broader transverse profile over the propagation range. It also has a longer Rayleigh range, indicating slower relative divergence.

This behavior follows directly from

$$
z_R\propto w_0^2.
$$

Therefore, doubling the initial beam waist increases the Rayleigh range by a factor of four.

The comparison provides a direct numerical illustration of the relationship between the initial beam geometry and its propagation characteristics.

![Gaussian beam radius comparison](results/figures/gaussian_beam_radius_comparison.png)

## 5. Reproducibility and Installation

The project is implemented in Python and uses standard scientific computing libraries for numerical calculations and visualization. The following instructions describe how to set up the development environment and reproduce the simulation results.

### 5.1 Requirements

The project was developed and tested using the following environment:

- Python 3.14.7
- NumPy 2.5.5
- Matplotlib 3.11.2
- Jupyter Notebook 1.1.1
- ipykernel 7.4.0

All required Python packages are listed in `requirements.txt`.

### 5.2 Clone the Repository

First, clone the project repository:

```bash
git clone <repository-url>
```

Then, navigate to the project directory:

```bash
cd optics-interference-diffraction
```

Replace `<repository-url>` with the actual URL of the GitHub repository.

### 5.3 Create a Virtual Environment

It is recommended to use a separate virtual environment to keep the project dependencies isolated from other Python installations.

Create the environment using:

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.\.venv\Scripts\Activate.ps1
```

### 5.4 Install Dependencies

After activating the virtual environment, install the required packages:

```bash
python -m pip install -r requirements.txt
```

This command installs the dependencies specified in `requirements.txt`.

### 5.5 Run the Jupyter Notebook

Start Jupyter Notebook from the project root directory:

```bash
jupyter notebook
```

Open the following file:

```text
notebooks/optics_simulation.ipynb
```

Select the appropriate Python kernel and execute the notebook cells.

For reproducible results, it is recommended to run all cells sequentially using the **Restart Kernel and Run All Cells** option.

### 5.6 Running the Project in Visual Studio Code

The notebook can also be opened and executed directly in Visual Studio Code.

1. Open the project folder in Visual Studio Code.
2. Open `notebooks/optics_simulation.ipynb`.
3. Select the Python interpreter associated with the project's `.venv` environment.
4. Select the corresponding Jupyter kernel.
5. Execute all notebook cells.

The simulation figures are automatically saved in the following directory:

```text
results/figures/
```

This directory contains the six figures generated by the numerical simulations.

Following these steps allows users to reproduce the computational results and visualizations presented in this project.

## 6. Model Assumptions and Limitations

The numerical simulations presented in this project are based on simplified physical models. These models capture the main features of optical interference, diffraction, and Gaussian-beam propagation while neglecting several effects that may become important in more realistic experimental systems.

The main assumptions and limitations are summarized below.

### 6.1 Ideal Coherent Illumination

The double-slit simulations assume that both slits are illuminated by coherent, monochromatic light with equal intensities.

Under this assumption, the relative phase between the two waves remains well-defined, allowing a stable interference pattern to form.

In practical experiments, finite temporal and spatial coherence, fluctuations in the light source, and unequal illumination of the slits may reduce the visibility of the interference fringes.

### 6.2 Simplified Optical Geometry

The interference and diffraction models assume an idealized geometry with perfectly aligned slits and a distant observation screen.

The calculations use the standard far-field approximation, under which the observation distance is much larger than the characteristic dimensions of the slit arrangement and the transverse observation region.

Effects such as slit imperfections, alignment errors, nonuniform illumination, and deviations from ideal geometrical conditions are not included.

### 6.3 Ideal Gaussian-Beam Model

The Gaussian-beam simulation uses the ideal paraxial Gaussian-beam approximation.

The model assumes a beam with a Gaussian transverse intensity profile and neglects nonparaxial corrections, optical aberrations, and distortions caused by imperfect optical components.

It also does not include absorption, scattering, or other propagation effects associated with realistic optical media.

### 6.4 Numerical Discretization

The continuous physical intensity distributions are evaluated on finite numerical grids.

Consequently, the exact positions of theoretical maxima and minima may not always coincide with grid points. Small numerical differences, such as a minimum intensity that is not exactly zero, can therefore appear in the plotted results.

These differences arise from numerical sampling rather than a failure of the underlying physical model.

### 6.5 Scope of the Model

Despite these simplifications, the models are sufficient to demonstrate the principal physical relationships investigated in this project:

- The dependence of double-slit fringe spacing on wavelength and slit separation.
- The modulation of interference fringes by a single-slit diffraction envelope.
- The dependence of Gaussian-beam divergence and Rayleigh range on the initial beam waist.

The simulations should therefore be interpreted as idealized numerical descriptions of fundamental optical phenomena rather than complete models of experimental optical systems.

## 7. Conclusion

In this project, several fundamental optical phenomena were investigated through numerical simulations implemented in Python. The main objectives were to study Young's double-slit interference, examine the influence of system parameters on interference patterns, incorporate the effect of finite slit width, and investigate Gaussian-beam propagation.

The double-slit simulations demonstrated the expected dependence of fringe spacing on wavelength and slit separation. Increasing the wavelength resulted in wider fringe spacing, whereas increasing the distance between the slits produced more closely spaced fringes. These numerical observations were consistent with the theoretical relationship $\Delta y=\lambda L/d$.

By introducing a finite slit width, the ideal interference pattern was extended to include a single-slit diffraction envelope. The resulting intensity distribution showed how diffraction modulates the visibility and intensity of interference fringes away from the central maximum.

The Gaussian-beam simulations illustrated the evolution of the transverse intensity profile during propagation. Comparing two different beam waist values demonstrated that a larger initial waist corresponds to a broader beam and a longer Rayleigh range, consistent with the theoretical dependence $z_R=\pi w_0^2/\lambda$.

Overall, the project connects analytical descriptions of optical phenomena with numerical implementation and visualization. The results demonstrate how computational methods can be used to investigate physical relationships, compare theoretical predictions with numerical outcomes, and develop a clearer understanding of wave optics.
