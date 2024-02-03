**GOAL**
The primary goal of this lab was to strengthen our understanding of plotting in python using matlab importation.

**Overview**
We started off the lab by "warming up" with functions. We created a function that takes in a number and discerns whether it is odd or even. The code can be seen below:
`def oddeven(integer):
'''This function determines if the input value is odd, even, or neither'''
if (integer % 2)>0:
print("that's odd")
elif (integer % 2)==0:
print("even steven")
elif type(integer) != int:
print('please enter an integer')`

We then practiced reading data and manipulating it to be plotted. This allowed us to extra information from the data and notice trends. The code for such a plot can be seen below along with the figure:
`plt.figure(figsize=(7,6))
plt.plot(temp,mag, 'b*',alpha=0.2)
plt.xlim(0,13000)
plt.ylim(-5,20)
ax = plt.gca()
ax.invert_xaxis()
ax.invert_yaxis()
plt.xlabel('Temperature')
plt.ylabel('Magnitude')
plt.text(12000,18,'The white dwarfs are in the lower left')
plt.text(5000,0,"The giants are located around T=5000 and magnitude=0")`
![download](https://github.com/collinflint/Computational-Physics/assets/156853956/7b42a571-a912-4aa7-8405-7fbda4de9459)

Next, we made use of Polar Plots to create a line plot representing 200 points in a range of 0 to 2pi. This code and graph can be seen below:
`r=np.linspace(0,2,200)
theta=(2*np.pi*r)
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
ax.set_rticks([0.5, 1, 1.5, 2])  # Less radial ticks
ax.set_rlabel_position(-22.5)  # Move radial labels away from plotted line
ax.grid(True)
ax.set_title("A line plot on a polar axis", va='bottom')
plt.show()`
![download](https://github.com/collinflint/Computational-Physics/assets/156853956/5e2d54b4-830a-4fa1-9dc9-72a8eddb32a7)

We then used !wget to download an image from the web and display it using image.imread. This proved to be simple code. The code can be seen below:

`!wget http://www.envisionarchitects.com/files/9615/5017/1251/Siena_Obs_3.jpg`
`myimage = image.imread("Siena_Obs_3.jpg")`
`plt.imshow(myimage)`

To further practice our plotting skills we created a plot fitting a straight line to imported data. The code was much similar to the previous plots except we created the plotted line using linspace to define 100 points. For this reason, I wont provide the code below.

Following the line plot, we practiced creating a histogram out of provided data. Additionally, we created axis lines at the average standard deviations by using plt.axvline. Histograms can be very useful in analyzing concentrated data. The code for this can be seen below:
`plt.figure(figsize=(8,6))
gauss_values = np.random.normal(size=1000)
plt.hist(gauss_values)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))
avgval = np.mean(gauss_values)
plt.axvline(avgval,color='red')
stdVal = np.std(gauss_values)
plt.axvline(stdVal,color='orange',linestyle='--')
plt.axvline(-stdVal,color='orange',linestyle='--')`

After creating a histogram we practiced using subplots by plotting trig functions individually and then all together on one plot. The code was very similar to previous plots except we divided each plot with plt.subplot(). For this reason I wont provide the code below.

Perhaps the most interesting plot we created was the 3D plot which plotted a spiral in 3D space(x,y,z). The biggest change in code was that plt.plot took in 3 values instead of two. The code and plot for this can be seen below.
`ax = plt.axes(projection = '3d')
time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time)
plt.title("Position graph of gumball exiting gumball machine")`

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/61dbaffb-677e-40c4-bdeb-116e0ec4b873)

Finally, we finished the lab with a plot of our choice which we grabbed directly from matplotlibs website. I chose a stacked bar plot which can seperate data below and above a specified threshold. The code and plot of this can be seen below:
`species = (
"Adelie\n $\\mu=$3700.66g",
"Chinstrap\n $\\mu=$3733.09g",
"Gentoo\n $\\mu=5076.02g$",
)
weight_counts = {
"Below": np.array([70, 31, 58]),
"Above": np.array([82, 37, 66]),
}
width = 0.5
fig, ax = plt.subplots()
bottom = np.zeros(3)
for boolean, weight_count in weight_counts.items():
p = ax.bar(species, weight_count, width, label=boolean, bottom=bottom)
bottom += weight_count
ax.set_title("Number of penguins with above average body mass")
ax.legend(loc="upper right")
plt.show()`

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/c379296f-fb1e-49dc-9844-649fd13a9390)


**I displayed the important figures below their respective code**
