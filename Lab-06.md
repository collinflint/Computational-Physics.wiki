**Goal**

The goal of this lab is to model the motion of a planet orbiting a star. This was done by writing code that could accurately model any 2 body system.

**Summary**

We started off the lab by writing a function called "initialize" that took in initial x and y positions, initial x and y velocities, total time, and time step values. Then, the function calculated the number of steps and created place holder arrays for position, velocity, and times using np.zeros. The code for this function can be seen below,

`def initialize(x0, y0, v0x, v0y, tmax, dt):`

  `'''Function that initially creates all arrays'''`

  `#Calculating nsteps`

  `nsteps = int(tmax/dt)`

  `#Creating arrays`

  `timeArr = np.zeros(nsteps)`

  `xArr = np.zeros(nsteps)`

  `yArr = np.zeros(nsteps)`

  `vxArr = np.zeros(nsteps)`

  `vyArr = np.zeros(nsteps)`

  `#Setting values`

  `xArr[0] = x0`

  `yArr[0] = y0`

  `vxArr[0] = v0x`

  `vyArr[0] = v0y`

  `return timeArr, xArr, yArr, vxArr, vyArr`

Next we wrote a simple function called distance that takes in x and y values and computes the distance the earth is away from the sun. To do that, the equation r = sqrt(x^2+y^2) was used. The code for this function can be seen below:

`# write your distance function here`

`def distance(x, y):`

  `'''Calculates the distance between the earth and sun'''`

  `r = np.sqrt(x**2 + y**2)`

  `return r`

Now that we had the initialize and distance functions, we were able to work on the "calculate" function. This function took in values of time, xy and z positions, time step, and a True or False conditional. This True or False conditional told the calculate function whether to use the plain Euler Method or the Euler Cromer method. The if statement within the function distinguished between the two. The code for this function can be seen below:

`def calculate(time, x, y, vx, vy, dt, cromer = True):`

  `'''Calculates the vx, vy, and time  and then using either cormer or euler method to calculate x and y'''`

  `#Calculating`

  `for i in range(1, len(vx)):`

    `vx[i] = vx[i-1] - (((4*np.pi**2)/distance(x[i-1],y[i-1])**3)*x[i-1])*dt`

    `vy[i] = vy[i-1] - (((4*np.pi**2)/distance(x[i-1],y[i-1])**3)*y[i-1])*dt`

    `time[i] = time[i-1] + dt`

    `if cromer == True:`

      `x[i] = x[i-1] + vx[i] * dt`

      `y[i] = y[i-1] + vy[i] * dt`

    `elif cromer == False:`

      `x[i] = x[i-1] + vx[i-1] * dt`

      `y[i] = y[i-1] + vy[i-1] * dt`

`return time, x, y, vx, vy`

As you can see, the calculate function returns arrays of time, x, y , vx, and vy values corresponding to the planets motion. 

We then created a function to streamline the plotting process. The function, called make_plots, took in the aforementioned results from the calculate function. Make_plots starts by initializing the size of the figure and then proceeds to make the subplots that are color coated using plt.colorbar. The first subplot contains the y vs. x plot. The second contains the x and y vs time and the third contains vx vy and the magnitude of the velocity vs. time. The code for this plotting function can be seen below. 

`def make_plots(time, x , y, vx, vy):`

  `'''Function to plot our calculated values'''`

  `plt.figure(figsize=(15,4))
  plt.subplot(1,3,1)
  plt.subplots_adjust(wspace=.35)`

  `plt.scatter(x,y,c=time,s=10)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')`


  `plt.subplot(1,3,2)
  r = np.sqrt(x**2+y**2)
  plt.plot(time,x, label = 'X Position vs Time')
  plt.plot(time,y, label = 'Y Position vs Time')
  plt.plot(time,r, label = 'R vs Time')
  plt.xlabel("Time")
  plt.ylabel("Position (m)")
  plt.legend()`


  `plt.subplot(1,3,3)
  v = np.sqrt(vx**2+vy**2)
  plt.plot(time, vx, label = 'Velocity X vs Time')
  plt.plot(time, vy, label = 'Velocity Y vs Time')
  plt.plot(time, v, label = '|v| vs Time')
  plt.xlabel("Time (s)")
  plt.ylabel("Velocity (m/s)")
  plt.legend()`

Next we wrote a function called main that wrapped up all the previous functions into one. It takes in all the same inputs as calculate but then calls initialize, calculate, and make_plot to do everything all at once. It returns the time, x, y, vx, and vy arrays. The code for this function can be seen below:

`def main(x0, y0, v0x, v0y, tmax, dt, cromer = True):`

  `'''Main function that calls previous functions and does all steps in one'''`

  `#Calling Initialize`
  `timeArr, xArr, yArr, vxArr, vyArr = initialize(x0, y0, v0x, v0y, tmax, dt)`

  `#Calling Calculate`
  `t, x, y, vx, vy = calculate(timeArr, xArr, yArr, vxArr, vyArr, dt, cromer = cromer)`

  `#Calling make_plots`
  `make_plots(t, x , y, vx, vy)`

  `return t, x, y, vx, vy`

Now for running the program (All specific questions asked were answered in the notebooks):

We first assigned values to all the inputs of the main function. These values can be seen below:

x0 = 1 # initial x position in AU

y0 = 0 # initial y position in AU

v0x = 0 # initial x velocity in AU/yr

v0y = 2*np.pi # initial y velocity in AU/yr

tmax = 1 # time in years

dt = 0.001 # time step in years

Then these values were input into the main function. The results can be seen under important figures, labeled "Initial Run"

Next we altered the code so that the initial velocity of earth suddenly increased. We did this by increasing the velocity in the x and y by 1 Au/yr. The results can be seen in important figures under "Modified Initial Velocity." The results show that the earth no longer travels in a perfect circle and the velocity and position with respect to time oscillates much faster.

Next we instead decreased the initial velocity by 1 Au/yr in both the x and y. The results can be seen in important figures under "Lowered Initial Velocity." The results show that the earth travels irregularly roughly in a circle and the velocity and position with respect to time oscillates much more randomly. 

We then altered the time by increasing it to 2, 3, and 4 years; using an initial velocity of 2pi. The results can be seen in important figures under "Increased Time." The results look nicely uniform and shows the earth traveling in a perfect circle with regularly oscillating velocity and position functions.

Next we set the max time to 4 years and made use of the Euler method. This resulted in a swirl pattern of travel for the planet. Also the Position appeared to have an increased amplitude while time increased and the opposite is true for velocity. These results can be seen under "Euler Method" in Important Figures

In the final part of the lab, we were tasked with modeling the motion of another planet. I chose Jupiter to model. I had to modify my initial make_plot function by adding 9.54 Au (The oribital radius of Jupiter) to my radius value. Then I ran everything like normal again and got results that looked very similar to my "Initial Run." The results can be seen under "Modeling Jupiter" in the Important Figures section.

**Important Figures**

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/5557974f-8cec-4506-8c9e-b6c35e1ae435)

Initial Run: These are the results from initial running of the main program. 

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/552c756d-f908-48f0-b965-63795a64c9b6)

Modified Initial Velocity: These are the results from increasing the velocity in the x and y by 1 Au/yr

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/a5b70e0f-314f-4700-98e2-8efe5d045070)

Lowered Initial Velocity: These are the results from decreasing the velocity in the x and y by 1 Au/yr

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/c0ceb8f8-bf1d-453f-a637-80f1c278dd77)

Increased Time: These are results from increasing the time

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/1361b55e-201f-43d0-8fa5-6139f7cb40df)

Euler Method: These are results from using the Euler method. 

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/9724caf6-5dc3-4d05-a046-288b664a66c5)

Modeling Jupiter: These are results from modeling Jupiter in the last part of the lab