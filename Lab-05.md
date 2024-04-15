**Goal of the Lab**

The goal of lab 5 was to model and analyze simple harmonic motion. This was done by creating a simple harmonic oscillator with a spring and metal weight. We took data on the weight oscillating using a sensor and then uploaded the data. We then modeled the data.


**Overview**
We began our set up by attaching the spring to the metal tower. We then aligned the sensor with the spring and connected the sensor to the software. Next we attached the 100g weight to the spring and pulled it slightly to cause oscillation. Simultaneously we ran the software which provided us with a data set of the oscillation.

We then uploaded the data into google colab using the following code, 

`from google.colab import files`

`uploaded = files.upload()`

`for fn in uploaded.keys():`

  `print('User uploaded file "{name}" with length {length} bytes'.format(
      name=fn, length=len(uploaded[fn])))`

`from astropy.table import Table`

`data = Table.read('csv-export.csv')`

`print(data)`

Next we separated the time and position data so we could utilize it later. This was done with the following code, 

`# save the time and position data`

`time = data['Data Set 1:Time(s)']`

`position = data['Data Set 1:Position(m)']`

`# subtract the mean of the position from the position`

`import numpy as np`

`positionNew = position - np.mean(position)`

We then plotted the position vs time which you can see under the Important figures section.

Next we estimated values for amplitude and period by looking at our previously plotted graph and calculated omega from the period with the following code below

`omega = (2*np.pi)/(T)`

We then created a function called "pos" which takes in A, omega, phi, and t and calculates the positon over a given time. The code for this function can be seen below, 

`def pos(A,omega,phi,t):`

  `'''This function calculates the position of the SHO'''`

  `position = A*np.cos(omega*t-phi)`

  `return position`


`phi = np.pi`

`positionOscillator = pos(A,omega,phi,time)`

We then utilized the function to create a plot of the data which can be seen under the important figures section.

Next we calculated the spring constant based off the data. The calculation can be seen below,

`m = 0.1`

`k = omega**2*m`

We then determined the initial x position by grabbing the first value in the position array.

Finally we calculated the initial velocity using the following code,

`v0 = (position[1]-position[0])/(time[1]-time[0])`

In part 2 of the lab, we started by writing a function that utilizes Hooke's law to calculate the acceleration. The function took in the mass, spring constant, and dx (step size). The code for this can be seen below,

`def acceleration(k,m,dx):`

  `"""`
  `description: Calculates acceleration using Hooke's Law`

  `parameters: Spring Constant (k), mass (m), displacement (dx)`

  `return: Acceleration`


  `"""`

  `# your code here`

  `a = (-k/m)*dx`

  `return a`

Next we wrote a function to create and initialize position and velocity arrays. The function took in initial position, initial velocity, total time, an dt. The function works by calculating the number of steps and then creating the poisition and velocity arrays accordingly (Setting the first values in each array to x0, and v0 respecitvly). The code for this function can be seen below.

`def initialize(x0,v0,tmax,dt):`

  `"""`
  `description: Calculates the number if time steos and creates arrays for time and position`

  `parameters: Initial Position (x0), Initial velocity (V0), time (tmax), and time steps (dt)`

  `return: Time array, Position Array, Velocity Array`
`"""`

  `nsteps = int(tmax/dt)`

  `position = np.zeros(nsteps)`

  `velocity = np.zeros(nsteps)`

  `time = np.zeros(nsteps)`

  `position[0] = x0`

  `velocity[0] = v0`

  `return time, position, velocity`

Next we wrote a function called "calculate" to calculate the position and velocity as a function of time using the Euler method. The function took in time, position, velocity, spring constant, mass, and time step. The code for this can be seen below.

`def calculate(time, pos, velo, m, k, dt):`

  `"""`
  `description: Calculates time, position, and velocity and returns values in arrays`

  `parameters: Time (s), Position (m), velocity (m/s), spring constant (k), time steos (dt), mass (kg)`

  `return: Time, position, and velocity`
  `"""`

  `for i in range(1, len(pos)):`

    `pos[i] = pos[i-1]+velo[i-1]*dt`

    `velo[i] = velo[i-1]+acceleration(k,m,pos[i-1])*dt`

    `time[i] = time[i-1] + dt`

  `return time, pos, velo`

We then wrote our main program. We started by establishing our initial values and utilizing our aformentioned functions. The code for this can be seen below,

`x0 = -0.1`

`vx0 = -0.07`

`# set the amplitude, mass and spring constant to the values from Part 1`

`A = 0.1`

`m = 0.1`

`k = 2.4`

`# Enter the period you determined from Part 1`

`T = 1.28`

`# set the time step to a small fraction of the period`

`dt = T/100`

`# set tmax to 5x the period`

`tmax = 5*T`


`# call initialize`

`time, pos, velo = initialize(x0,vx0,tmax,dt)`


`# call calculate`

`calcTime, posCalc, veloCalc = calculate(time,pos,velo,m,k,dt)`

Next, we plotted our calculate time vs. position. Additionally, we overplotted the analytical solution. This plot can be seen under important figures.

In the next part, we calculated the total energy of the mass moving on the spring. The equation for that can be seen below.

`E = ((1/2)*m*velo**2) + ((1/2)*k*pos**2)`

We then plotted this against the time for our Euler solution. The resulting graph can be seen under important figures. The graph shows us that the Euler solution does not conserve energy. However, it is still a good approach for modeling oscillatory motion.

The next part of the lab had us utilize the Euler-Cromer solution by adjusting our previous code to calculate theta using omega. Euler Cromer is different from Euler because the time is used to calculate the derivative at the next time step. The euler cromer solution conserves energy. The graphs for the euler cromer method can be seen under the important figures section.


**Important Figures**

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/58e3a547-2afc-49cf-b870-8443603d5674)
This is the plot of the position vs time

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/ea09129b-7dd3-438c-b667-67c3371c2348)
This is the plot containing the analytic solution

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/6fd4a48f-3624-4e66-8786-894b4aba6732)
This is the calculated euler method plot from part 2

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/f46b178d-826e-4e42-a4c3-c86e0fa2c9c6)
Total Energy vs. Euler Time graph.

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/ad3b727c-9078-43a6-a172-a907ab5a1122)
This is the graph of the Euler-Cromer position vs. time

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/f19451c0-71ff-413e-8e91-3693f6725fbb)
This is the graph of the Euler-Cromer Velocity vs. time
