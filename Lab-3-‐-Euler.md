# Describing an ODE
An Ordinary Differential Equation (ODE), as defined by Merriam-Webster's Dictionary, is a mathematical equation involving one or more unknown functions and their derivatives with respect to one independent variable. An ODE was made applicable in this lab by being used to describe how the number of surviving nuclei changes with time. This ODE can be seen below:
dN/dt = - N/tao

# Taylor Expansion
A Taylor Expansion is a way to represent a function as an infinite sum of terms each of which is derived from the function's derivatives at a particular point. Taylor expansion was useful in this lab because we utilized it to write a function for N(t), the number of surviving Uranium nuclei depending on t. The function can be seen below: N(t + deltat) = N(t) - (N/tao)*deltat

# Euler Method
The Euler method is used to solve ODEs with an initial value problem. It approximates the solution by using the derivative at a point to approximate the following point. This is very useful in complex functions where predictable patterns are not obvious. In this lab, we used the Euler Method to approximate how the number of Uranium atoms declines as a function of time. We started by creating a function called initialize populate two arrays with zeros, one for the time values, and another for the number of surviving nuclei. This function can be seen below:
'def initialize(N0,tau,tmax,dt):`
   `'''This function sets up the time and number arrays'''`

   `#Making sure nsteps is an integer`
   `nsteps = int(tmax/dt)`

   `#Making t and n_nuclei = to zero while defining the size`
   `t = np.zeros(nsteps)`
   `n_nuclei = np.zeros(nsteps)`


   `#Setting first value of n_nuclei = to zero`
   `n_nuclei[0] = N0`

   `return t, n_nuclei`

