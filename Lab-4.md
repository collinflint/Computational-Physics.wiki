**Goal**

The goal of this lab was to model two-dimensional motion being affected with air resistance by using the Euler method. This can be done by stepping forward in time using tiny time-intervals. 

**Overview**

We started off the lab by warming up with a simple function that calculates your course grade based off a list of weights. This allowed us to practice for loops within functions which is later utilized in the lab. The code for this function can be seen below.

`def gpa(grades, weight):`

  `cat_grade = grades * weight`

  `course_grade = 0`

  `for i in cat_grade:`

    `course_grade += i`
  
`return course_grade`

Next we applied the Euler method to model 2D projectile motion with air resistance. We first had to determine the coefficient of air resistance, B2. This was done with the following equation.

`myB2 = C*ro*np.pi*(r**2)`

Where C is 0.5 and ro is 1.225

We then wrote our vertical acceleration function which calculated acceleration in the y. The code to do that can be seen below:

`def accel_y(vy, B2, m):`

  `'''Function calculate acceleration in the y direction'''`

  `#Defining gravity`
  
  `g = 9.8`

  `#If statement to determine if a is positive or negative`

  `if vy < 0:`

    `ay = -g + (B2/m)*vy**2`

  `else:

    `ay = -g - (B2/m)*vy**2`

  `return ay`

Next we wrote our horizontal acceleration function. The code for this can be seen below.

`def accel_x(vx, B2, m):`

  `ax = -(B2/m)*vx**2`

  `return ax`

Next, we wrote a function called calculate to calculate the velocity in the x, y , the position in the x, y and the time and returned an array of values for them. We used a while loop in the function which allowed us to stop the calculation when y=0 which meant that the projectile hit the ground. The code for this function can be seen below:

'def calculate(x0, y0, v0x, v0y, dt, B2, m):

  vx = [v0x]

  vy = [v0y]

  x = [x0]

  y = [y0]

  t = [0]

  i = 1

  while y[i-1] >= 0:

    #Euler

    t.append(t[i-1] + dt)

    y.append(y[i-1] + vy[i-1]*dt)

    x.append(x[i-1] + vx[i-1]*dt)

    vx.append(vx[i-1] + accel_x(vx[i-1],B2,m)*dt)

    vy.append(vy[i-1] + accel_y(vy[i-1],B2,m)*dt)

    i = i + 1

    return vx, vy, x, y, t'

We then plotted the results which can be seen under the important figures section.

Finally, we analyzed the data after changing the initial starting angle. We created a range of angles and looped through them to calculate different values. The code for this can be seen below and the graphs can be seen under the important figures section.

  `theta0_deg = np.arange(15,90,15)`

  `plt.figure()`

  `for theta in theta0_deg:`

  `theta01 = np.radians(theta)`

  `v0x = v0*np.cos(theta01)`
  `v0y = v0*np.sin(theta01)`

  `v_x, v_y, x, y, t = calculate(x0,y0,v0x,v0y,dt,myB2,m)`

  `plt.plot(x,y, label = r"$\theta={}^\circ$".format(theta))`
  `plt.xlabel('x position (m)')`
  `plt.ylabel('y position (m)')`
  `plt.legend()`

**Important Figures**
![download](https://github.com/collinflint/Computational-Physics/assets/156853956/5a30a3af-8725-4fc4-9e80-daff0f357144)

The figure above is the result of the original air resistance problem.

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/20911640-ffec-427f-b019-05eddc53d9d4)

The graph above is the result after changing the initial angles. 

