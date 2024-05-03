**Goal** 

The primary goal of this lab was to analyze the seismic activity of earthquakes in Mexcio City in 1985 and determine dominant frequencies in the fourier transforms. With these dominant frequencies, we could then compare them to the natural frequencies of buildings between 6 and 15 stories in the Mexico City area.

**Overview**

This lab examines earthquakes between 1984-1986 with magnitudes of 2.5 or greater. To start we visualized the data and then later the distribution of magnitudes. We then pulled the data from a seismograph that was located in Mexico City and plotted the amplitude of acceleration, velocity, and displacement versus time. Finally, we calculated the frequency spectrum and plotted it.


In the first section of the lab, we pulled in the earthquake data with the !wget function. This data was on earthquakes between 1984-1986 above a magnitude of 2.5. To read in the data we used the "Table" function from the astropy.table library. The code for this can be seen below:

```Python
# your code here to pull file with wget
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/earthquakes-1984-1986.csv
from astropy.table import Table
equakes = Table.read('earthquakes-1984-1986.csv')
print(equakes['mag'])
```

We then made a plot of the latitude vs. longitude data utilizing matlab's scatter function. The data points were then scaled by their magnitude with greater magnitudes resulting in larger points. The code for this along with the plot can be seen below:

```Python
# your code here
plt.scatter(equakes['longitude'],equakes['latitude'], s = equakes['mag'] )
plt.xlabel('longitude')
plt.ylabel('latitude')
plt.title("Longitude vs. Latitude")
```
![download](https://github.com/collinflint/Computational-Physics/assets/156853956/035e05bd-198a-4475-a767-5693c045c8dc)

This data demonstrates that the majority of the earthquakes, especially the high magnitude ones, occur near the tectonic plate boundaries where shifting occurs. They appear to be evenly distributed along these boundaries.

To be able to visualize the magnitudes better, we created a histogram of the magnitudes data. The magnitudes ranged from 2 to 8.5 and increased by steps of 0.5. We scaled the y axis by using matplots yscale command. The code for this along with the plot can be seen below:

```Python 
# plot histogram of magnitudes
mybins = np.arange(2,9,0.5)

plt.hist(equakes['mag'], bins = mybins)
plt.yscale('log')
plt.xlabel("Scale of Earthquake")
plt.ylabel("Number of earthquakes")
```
![download](https://github.com/collinflint/Computational-Physics/assets/156853956/ea2a5d78-43af-455b-9d5c-9fdbc983f034)

This histogram shows that a majority of the earthquakes have a magnitude between 2.5 and 7 with very few reaching 8. There were only 3 earthquakes that had a magnitude of 8 which shows how uncommon it is.

**Part 2**

In this section we were provided with a .csv file containing data from a seismograph in Mexico City. It has five columns containing the following data:

n = measurement number

time of measurement

acceleration

velocity

displacement

We downloaded this data by using the !wget and then read it in using the table function from the python library. The code for this can be seen below:

```Python
# your code to grab the file using wget
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/mex1985_waveform.csv
# your code to read in the file use Table.read
seismic = Table.read('mex1985_waveform.csv')
# print the table so you can see the names of the columns
print(seismic)
```

We then plotted the amplitude of the acceleration, velocity, and displacement against time. The code for this can be seen below along with the three graphs. 

```Python
# plot the amplitude of acceleration, velocity, and displacement versus time
plt.subplot(3,1,1)
plt.plot(seismic['time'],seismic['accel'])
plt.xlabel("Time (s)")
plt.ylabel('Acceleration (m/s^2)')

plt.subplot(3,1,2)
plt.plot(seismic['time'],seismic['vel'])
plt.xlabel("Time (s)")
plt.ylabel('Velocity (m/s)')

plt.subplot(3,1,3)
plt.plot(seismic['time'],seismic['displ'])
plt.xlabel("Time (s)")
plt.ylabel('Displacement')
```

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/3663901b-8ab2-46d0-9edd-67ca0ed0b713)

The oscillations in all 3 graphs are evident. The period of the oscillations appears to be about 0.3 seconds. 

Next, we determined the frequency spectrum of the Seismic data. To do this, we plotted the fourier transform of the acceleration, velocity, and displacement data using the fft function from the numpy fourier transform library. This was visualized by creating subplots for each fourier transform. One version of the plot focuses in on the dominant frequencies while the other extends the axis to the nyquist frequency. The code for this along with all of the plots can be seen below:

```Python
# your code to calculate fft here
accelFourier = np.fft.rfft(seismic['accel'])

velFourier = np.fft.rfft(seismic['vel'])

displFourier = np.fft.rfft(seismic['displ'])

n = len(seismic['time'])

f = np.arange(int(n/2)+1) * (1/((seismic['time'][1]-seismic['time'][0])*(n-1)))

# your code to plot the results here for frequencies up to the Nyquist frequency
plt.subplot(3,1,1)
plt.plot(f,accelFourier)
plt.ylabel('Acceleration (m/s^2)')

plt.subplot(3,1,2)
plt.plot(f,velFourier)
plt.ylabel('Velocity (m/s)')

plt.subplot(3,1,3)
plt.plot(f,displFourier)
plt.ylabel('Displacement')
plt.xlabel("Frequency (hz)")
```
![download](https://github.com/collinflint/Computational-Physics/assets/156853956/4b918cf5-0a6c-49aa-9f8b-ee6297ee4d68)

![download](https://github.com/collinflint/Computational-Physics/assets/156853956/34c38713-d3cd-43a6-a144-e5ed6aac9cde)

From these graphs, we can see the amplitude is at a maximum when the frequency is 0.5. From 0 to 0.5 is where the highest amplitudes can be seen. The Acceleration and velocity frequencies are relatively similar due to increasing amplitudes up to 0.5. However, the displacement frequencies are fairly large.

**Reccomended Changes in Building Codes**

Buildings in the range of 6 to 15 stories were the most damaged due to their period of their frequencies. In our lab, we calculated the period of the earthquakes to be about 0.3 seconds and the frequency was 3.3. When we scale the relationship between the frequency and number of stories, we can see the buildings that would survive. The equation for this can be seen below:

f_0 = 10/N_stories

T_0 = 0.1N_stories

As the number of stories increases, we see that the number gets closer to our resonate value. At 3 stories, the frequency values are the same. If I were writing the building codes, I would limit the buildings to 3 stories due to the high number of earthquakes in the area. Mexico City is located between two plate boundaries making it a terrible spot for buildings over 3 stories. Setting a cap of 3 stories is the ideal way to limit earthquake damage. 