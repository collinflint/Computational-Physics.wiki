# Describing an ODE
An Ordinary Differential Equation (ODE), as defined by Merriam-Webster's Dictionary, is a mathematical equation involving one or more unknown functions and their derivatives with respect to one independent variable. An ODE was made applicable in this lab by being used to describe how the number of surviving nuclei changes with time. This ODE can be seen below:
dN/dt = - N/tao

# Taylor Expansion
A Taylor Expansion is a way to represent a function as an infinite sum of terms each of which is derived from the function's derivatives at a particular point. Taylor expansion was useful in this lab because we utilized it to write a function for N(t), the number of surviving Uranium nuclei depending on t. The function can be seen below: N(t + deltat) = N(t) - (N/tao)*deltat

# Euler Method
The Euler method is used to solve ODEs with an initial value problem. It approximates the solution by using the derivative at a point to approximate the following point. This is very useful in complex functions where predictable patterns are not obvious. In this lab, we used the Euler Method to approximate how the number of Uranium atoms declines as a function of time. We started by creating a function called initialize populate two arrays with zeros, one for the time values, and another for the number of surviving nuclei. This function can be seen below:

`'def initialize(N0,tau,tmax,dt):`

   `'''This function sets up the time and number arrays'''`

   `#Making sure nsteps is an integer`

   `nsteps = int(tmax/dt)`

   `#Making t and n_nuclei = to zero while defining the size`

   `t = np.zeros(nsteps)`

   `n_nuclei = np.zeros(nsteps)`

   `#Setting first value of n_nuclei = to zero`

   `n_nuclei[0] = N0`

   `return t, n_nuclei`

Then we implemented Euler calculation by creating a function called calculate that takes in time, number of nuclei, dt, and tau values. This function loops over the number of nuclei and time arrays and performs the following calculations:

n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt

t[i] = t[i-1] + dt

The code for this function can be seen below:

`def calculate(t, n_nuclei, dt, tau):`

  `'''Implementing Euler Method'''`

  `#For loop to implement Euler Method`

  `for i in range(1, len(t)):`

    `n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt`

    `t[i] = t[i-1] + dt`

  `return t, n_nuclei`

Next we plugged in the following values into our initialize and calculate functions, N0 = 100, tau = 1, tmax = 5, and dt = 0.05. We then visualized the results by plotting both the analytical solution and the number of nuclei vs. time for comparison. The resulting graphs can be seen below:

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/0818a1c5-1b5d-424c-8685-75719ee60a7e)

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/37327314-929d-4576-9ddd-ff4a4a77e643)

Notice that the two graphs are very similar which shows the accuracy of the Euler Method. 

Finally, we analyzed how changing the dt (time stamps) affected the results. We chose values of 0.05, 0.2, and 0.5. We then substituted the values back into the aforementioned functions and plotted the results. The graph containing all curves, including the analytical solution, can be seen below.

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/62e8c998-ab5b-4485-819e-ec2c18cc1536)

By increasing the interval of the time stamps, the result becomes less accurate. The error of the Euler method is proportional to the size of the time step. Increasing the time step leads to an accumulation of errors.



