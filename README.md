# Num_alg_practice
Semester 3 numerical algorithm project

**Project Title:** Non-Linear RLC Circuit

**Name:** Eszter Nagy (CSNXNB) & Erik Balogh (VA5SWG)




## Goal:

* To introduce the physical difference between a linear and a non-linear RLC circuit.
* To compare two different ODE solver algorithms (Forward Euler method and Runge-Kutte 4th Order method) in terms of stability and numerical convergence.
* To analyze non-linear phenomena including higher harmonics, frequency hysteresis, jump points, and deterministic chaos.



## Description:

The project starts with the introduction of a standard, linear RLC electronic circuit, and then replace linear component (the capacitor) with a non-linear component, a **varactor diode**.

### Linear RLC:
The behaviour of a standard RLC circuit can be described by a second order linear ordinary differential equation:
    $$L\frac{d^2q}{dt^2} + R\frac{dq}{dt} + \frac{1}{C}q = V(t)$$
where $L$ is the inductance of the coil, $R$ is the resistance of the resistor, $C$ is the capacitance of the capacitor, and $V(t) = V_0\cos(\omega t)$ is the sinusoidal driving voltage.

By defining current as $I = \frac{dq}{dt}$, we can convert this into a system of two first-order ODEs,to track charge ($q$) and current ($I$) over time:
    One equation is simply: $$\frac{dq}{dt} = I$$ => the first derivative of the charge is the current
The other equation using the original equation and substituting the $$\frac{dq}{dt} = I$$ relation into it: 
    $$\frac{dI}{dt} = \frac{1}{L}\left(V_0\cos(\omega t) - RI - \frac{1}{C}q\right)$$
The phyton loop will track 2 variables q & I.

### Non Linear RLC
The non-linear RLC circuit can be set up changing the linear component capacitor with a non-linear component. In our system this non-linear characteristic is caused by a varactor diode.
In this case the voltage drop at the diode is changed from $V = q/C$ to $V = aq + bq^3$
Substituting it into the original ODE: 
    $$L\frac{d^2q}{dt^2} + R\frac{dq}{dt} + aq + bq^3 = V_0\cos(\omega t)$$
Again we split it into 2 first order ODEs:
    $$\frac{dq}{dt} = I$$
    $$\frac{dI}{dt} = \frac{1}{L}\left(V_0\cos(\omega t) - RI - aq - bq^3\right)$$
The core parameters are defined in the beginning and used in the whole notebook.

With Fourier transform the data are transformed from time domain into frequency domain to plot the frequency spectrum to see the resonance frequency/frequencies.
With another root-finding method the location of the frequency jump points will be determined.


## Methods:

* **Forward Euler Method:** Calculates the slope of the curve at the current position and draws a straight line forward by dt to guess the next position.Because the curves bend, this straight-line guess inherently overshoots or undershoots the true value. 
$\Delta t$:
  $$y_{n+1} = y_n + f(t_n, y_n)\Delta t$$

* **4th-Order Runge-Kutta (RK4):** Instead of using 1 slope, RK4 samples the slope at 4 different points within the $\Delta t$ wndow:
  * $k_1$: Slope at the beginning of the step.
  * $k_2$: Slope halfway through the step using $k_1$ to estimate the midpoint.
  * $k_3$: Slope at the midpoint using $k_2$.
  * $k_4$: Slope at the end of the step using $k_3$. Takes the weighted average of these 4 slopes to calculate the next point. Accuracy is 4th order.
  

* **Fast Fourier Transform (FFT):** Algorithm that translates time-domain current data into the frequency domain using `scipy.fft.rfft` and `rfftfreq`. Any periodic or complex waveform can be decomposed into pure sinusoidal components, allowing us to identify the fundamental frequency and higher harmonics. The Fourier Transform do the job to separete the single chaotic wave of cicruit current into its individual pure frequency components.
In the code: the RK4 generates a array of current values over time. The scipy library has functions named rfft and rfftfreq. The output is plotted with Frequency (Hz) on the x-axis and Amplitude on the y-axis, allowing us to see the resonance.

* **Newton-Raphson Method:** An iterative root-finding algorithm ($x_{n+1} = x_n - f(x_n)/f'(x_n)$) applied to the analytical Harmonic Balance polynomial $P(u) = 0$ (derived from $d\omega/dA = 0$) to pinpoint the exact jump-up and jump-down frequencies of the hysteresis loop.

* **Chaos Diagnostics & Curve Fitting:** Uses a stroboscopic Poincaré section (sampling every driving period $T$) and Benettin's renormalization method to compute the Largest Lyapunov Exponent ($\lambda_{\max}$), as well as `scipy.optimize.curve_fit` to verify the exponential damping envelope $\gamma = R/(2L)$.


## Plots:

### Linear RLC:
* Charge and current vs. time: The current in the function of time for both Euler and RK4 methods to see the simulation error. The Euler method fails after a couple of second.
* Convergence analysis (log-log): Compares the maximum numerical error against the exact analytical solution for shrinking $\Delta t$, confirming theoretical convergence orders ($\approx 1$ for Euler, $\approx 4$ for RK4).
* Underdamped Exponential Decay Fit: Fits the peak envelope of the undriven circuit to verify the theoretical damping rate $R/(2L)$.

### Non-linear RLC:
* Charge and current vs. time: Shows the irregular initial transient before the system settles into a periodic steady state.
* Phase Space (current vs. charge): Visualizes the transition from the initial transient to a closed steady-state limit cycle
* Amplitude against frequency (using Fourier Transformation): Compares the single peak of the linear circuit (theoretical resonance $f_0 = \frac{1}{2\pi\sqrt{LC}}$) against the multiple odd harmonic peaks generated by the non-linear $q^3$ term.
* Hysteresis curve and jump points: Plots peak charge amplitude against driving frequency ($\omega$) for upward and downward sweeps, overlaid with the exact Newton-Raphson jump points.
* Poincaré section and lyapunov exponent: Visualizes the chaotic Ueda attractor and confirms deterministic chaos with $\lambda_{\max} > 0$.



## Libraries:

Following libraries are used:
* numpy
* scipy
* matplotlib
* PIL
* IPython