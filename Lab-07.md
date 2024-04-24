**Goals**

In this lab, we learned to utilize the trapezoid method of integration to solve numerical problems. There were several physical situations where we created functions to calculate the integral. Finally, we compared our written function to the built-in integrators in python.

**Overview**

We started off the lab writing a function to implement the Trapezoid Integration method. We called the function trap and it took in an array of x values and y values. It then iterated through the x values summing the product of the sum of a x value and its previous x value and y value and its previous y value. The code for this function can be seen below:

```Python
def trap(x,y):

  '''This function integrates a region using the trapezoid method'''

  area = 0

  for i in range(1,len(x)):

    area += (1/2)*(y[i]+y[i-1])*(x[i]-x[i-1])

  return area
```

In part 2 of the lab we created functions to calculate the area under a half-circle. The general equation for a half circle is r^2 = x^2 + y^2. We created a function called "mycircle" that takes in x values and an r value (Default set to 2) then utilizes the aforementioned equation to solve for y. The code for this function can be seen below:

```Python
def mycircle(x, r=2):

  '''Function to calculate the radius of a half circle'''

  y = np.sqrt(r**2 - x**2)

  return y
```

Next we actually calculated the area under a half circle by utilizing our trap and my circle function. We created 100 x values ranging from -2 to 2 and created our y values by utilizing our my circle function. Then we plugged the x and y values into the trap function to get the area under the circle. This resulted in a value of 6.28. The code for this can be seen below:

```Python
x = np.linspace(-2,2,100)

y = mycircle(x)

area = trap(x,y)

print(f"This is the area of the half circle using the triangle method, {area:.5f}")
```

We then compared our results to the actual value calculated by python. To do this we used the formula for area of a half circle, 1/2 * pi * r^2, and calculated the area by plugging in 2 for the radius. Then we calculated the percent error between the result of this and our calculated value utilizing the trapezoid function. This is done by subtracting the area from the actual and dividing by the actual and then multiplying by 100. We achieved a percent error value of 0.1% meaning they were very close to being the same.

Next we tried the trapezoid method with 1000 points and repeated the same aforementioned steps. We calculated a percent error of 0.0034% meaning that the more points you have, the closer it is to the actual. This makes sense as there is less room for "Unintended Space" being accounted for when utilizing the trapezoid method.

In part 3 of the lab we started by created creating a function called "mygauss" that computes the gaussian distribution. The formula for this can be seen below:

![gauss](https://github.com/collinflint/Computational-Physics/assets/156853956/2016c809-4837-46ad-84aa-0164b008c4b3)

"mygauss" takes in x (The average of the distribution), the mean, and sigma (the standard deviation of the distribution. It then utilizes the aforementioned formula to calculate and return the gaussian distribution. 

Now that we had created a function to calculate the integral of the gaussian distribution, we now tested it out. To do this, we assigned 1 as the value for sigma and then created 100 values for x ranginging from -1 to 1. Additionally, this means the mean value is zero. We then plugged these variables into the "mygauss" function giving us our function. With this, we were then able to plug it in, along with the x values, into the trap function. This yielded a value of 0.682. Finally we calculated a percent error value of 0.0987%. The code for these steps can be seen below:

```Python
sigma = 1
mean = 0
x = np.linspace(-sigma, sigma, 100)

fx = mygauss(x,mean,sigma)
gauss1 = trap(x,fx)
print(gauss1)

err = abs(0.682-gauss1)/0.682 * 100
print(f"This is my percent error, {err:.4f}")
```

We then repeated these steps for x values ranging from -2 to 2. This yielded a gaussian distribution value of 0.954 and a percent error of 0.0493%.

Finally we repeated it for x values ranging from -3 to 3. This yielded a gaussian distribution value of 0.997 and a percent error of 0.0293%.

In part 4 of the lab, we tested python's built in function to complete integration. This function is in the scipy library and is called integrate.trapezoid. To start we created 100 x values ranging from -2 to 2 and utilized the mycircle function create the y values. We then plugged in these values into the scipy function which gave us a value of 6.276 which is very close to the expected value of 6.283. The code for this can be seen below:

```Python
# import scipy.integrate.trapezoid
import scipy as sp

# set up x and y arrays for the half circle
x = np.linspace(-2,2,100)
y = mycircle(x,2)

# call scipy.integrate.trapezoid to perform the integration
trapVal = sp.integrate.trapezoid(y,x)
# print your result and the expected answer in a formatted print statement
print(f"This is our result, {trapVal}, and this is our expected value, {actual}")
```

We then repeated this for 100 x values ranging from -3 to 3. This gave us a value of 0.9972 which is incredibly close to the expected value of 0.997.

In part 5 of the lab, we calculated the area using the monte carlo method. To start, we developed pseudo code to calculate the area of a half circle on the white board. Now with a grasp on what needed to be done, we then began to develop a function called "mcintegrate." This function takes in values for a radius, number of points, and most importantly a conditional True or False Visualize option. When set to True, visualize creates a graph depicting a half circle with points being highlighted blue if they fall below the half circle line and red if they fall above. 

When creating the function, we started by creating the x and y points by utilizing numpys random.uniform function. The x points ranged from the -radius input to positive radius input and the amount of points depends on the input for num. The y points ranged from 0 to radius and also contained the same amount of points as x. Then to determine if the uniform points lied above or below the line of the half circle, we wrote the code that can be seen below:

```Python
  ptBelow = ypt <= mycircle(xpt,radius)
  ptAbove = ypt > mycircle(xpt,radius)
```

This code shows that the point is determined to be below if the y pt is less than or equal to the calculated y value from the "mycircle" function. Similarly, the point is determined to be above if the y pt is greater than or equal to the calculated y value from the "mycircle" function.

The area is then calculated by taking all the points that lie below the line and summing them up. Then dividing the sum by the number of points times 2 times the radius squared. The function returns this value.

The final part of the function is an if statement for when visualize is set to be "True." This if statement creates a scatter plot visualizing the half circle with all of the points lying above and below the line of the half circle. 

Here is the code of "mcintegrate":

```Python
def mcintegrate(radius = 1, num = 1000, visualize = False):

  xpt = np.random.uniform(-radius, radius, num)
  ypt = np.random.uniform(0, radius, num)

  ptBelow = ypt <= mycircle(xpt,radius)
  ptAbove = ypt > mycircle(xpt,radius)

  areaCircle = np.sum(ptBelow) / num * (2 * radius ** 2)

  if visualize == True:
    plt.figure(figsize=(8, 8))

    # Plot the half circle
    x = np.linspace(-radius, radius, 100)
    plt.plot(x, mycircle(x), 'k-', label='Half Circle')

    # Plot points below and above the half circle
    plt.scatter(xpt[ptBelow], ypt[ptBelow], color='blue', label='Points Below')
    plt.scatter(xpt[ptAbove], ypt[ptAbove], color='red', label='Points Above')

  return areaCircle
```

Finally, we tested the mcintegrate function by creating 1000 x values ranging from -2 to 2. Then we created y values by plugging the x values into the "mycircle" function. Next we calculated our area value by plugging in these x and y values into our trap function. Then we calculated the area value utilizing the Monte Carlo method using our newly created "mcintegrate" function. 

The trap function yielded a value of 6.283 while the mcintegrate function yielded a value of 6.344. Additionally, the visualization of the half circle can be seen under the important figures section.

**Important Figures**

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/5f17ce55-9023-47f7-b715-5af7654a0299)

Visualization of the Monte Carlo integration function of a half circle of radius 2.