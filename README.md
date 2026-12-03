# Num_alg_practice
Semester 3 numerical algorithm project

Project Title: Non-Linear RLC Circuit

Name: Eszter Nagy (CSNXNB) & Erik Balogh (VA5SWG)




    Goal:

To introduce the physical difference between a linear and a non-linear RLC circuit.
To compare two difference algorithms ODEs solvers (Euler method and Runge-Kutte 4th Order method) and see which one is more accurate to handle the characteristics of a chaotic system.




    Description:

The project starts with the introduction of a normal, linear RLC electronic circuit, and then replace the capacitor with a non-linear component, a varactor diode.

The behaviour of a standard RLC circuit can be described by a second order linear ordinary differential equation:
    L*(d^2q)/(dt^2) + R(dq/dt)+ 1/C*q = V(t), 
,where L is the inductance factor of the coil, R is the resistance of the resistor, C is the capacitance of the capacitor. V(t) is the time dependent input voltage, we will consider a sinusoidal input voltage. 

By defining current as I=dq/dt, we can convert this into a system of two first-order ODEs, to be able to calculate the capacitor voltage and inductor current over time.
    One equation is simply: I= dq/dt => the first derivative of the charge is the current
The other equation using the original equation and substituting the I=dq/dt relation into it: 
    L*(dI/dt) + R*I + 1/C*q = V(t) = Vo*cos(ωt) => The first derivative of the current is: dI/dt = 1/L * (V(t) - RI- 1/C q)
The phyton loop will track 2 variables q & I.


The non-linear RLC circuit can be set up changing the linear component capacitor with a non-linear component. In our system this non-linear characteristic is caused by a varactor diode.
In this case the voltage drop at the diode is not simply V = q/C, but V = aq + bq^3
Substituting it into the original ODE: 
    L*(d^2q)/(dt^2) + R(dq/dt)+ aq + bq^3 = V(t) = Vo*cos(ωt)
Again we split it into 2 first order ODEs:
    I= dq/dt
    dI/dt = 1/L*(Vo*cos⁡(ωt)-RI-aq-bq^3)
The parameters are defined in the beginning and used in the whole notebook.

With Fourier transform the data are transformed from time domain into frequency domain to plot the frequency spectrum to see the resonance frequency/frequencies.
With another root-finding method the location of the frequency jump points will be determined.


    Methods:

Euler Method: Calculates the slope of the curve at the current position and draws a straight line forward by dt to guess the next position.Because the curves bend, this straight-line guess inherently overshoots or undershoots the true value.
y_n+1 = y_n + f(t_n, y_n)*dt

Runge_Kutta 4th Order (RK4): Instead of using 1 slope, RK4 samples the slope at 4 different points within the dt window
k1: Slope at the beginning of the step
k2: Slope halfway through the step, usingk1 to estimate the midpoint
k3: Another slope at halfway point, using k2
k4: Slope at the end of the step, using k3. Takes a weighted avergae of these 4 slopes to calculate the next point

Fast Fouries Transform: The FFT is an algorithm that tranlsates data from the time domain into frequency domain. 
The theoritical background: Every complex waveform can be decomposed into dozens of simple, pure sine or cosine waves of different freuqencies ad amplitudes. The Fourier Transform do the job to separetaa single chaotic wave of cicruit current into its individual pure frequency components.
In the code: the RK4 generates a array of current values over time. The scipy library has functions named rfft and rfftfreq. The output is plotted with Frequency (Hz) on the x-axis and Amplitude on the y-axis, allowing us to see the resonance.


Newton-Raphson Method:

    Plots:

Linear RLC:
The current in the function of time for both Euler and RK4 methods to see the simulation error. The Euler method fails after a couple of second.
The amplitude in the function of frequency to determine the resonance frequency (the result is slightly different from the theoretical resonance frequency (1/sqrt(LC)) due to the error of the used methods).

Non-linear RLC:
the charge and the current in the function of time to see the chaituc behaviour. It is truly chaotic in the first couple of second. After a time, the system is stabilized and shows an interesting periodic changing.
Phase Space: Current against the charge to visualize the chaotic dynamics.
Amplitude against frequency (using Fourier Transformation) to show the multiple harmonic frequency peaks. The Liner RLC circuit has only one resonance frequency.
The peak amplitude against the driving frequency(ω) to see the exact resonance curve and to show the discontinuous amplitude jumps.



    Libraries:
So far the following libraries are going to be used:
numpy
spicy
matplotlib
PIL
IPython