# Colors & Colorbars
On this page are examples of how QOL.plots can help you deal with colors & colorbars:
- Create a nice colorbar (default)
- Create a well-labeled colorbar for discrete data
- Create a discrete colormap
- Determine the Nth color (e.g. in default plot color cycle)
- Show all available colormap options

Before running any of the following examples, make sure to do:
```python
import matplotlib.pyplot as plt
import numpy as np
import QOL.plots as pqol
```












## Create a nice colorbar
In its most basic form, this is accomplished by:  
```python
pqol.colorbar()
```

For comparison, below are images showing matplotlib's default colorbar and PlotQOL's default colorbar.

<div align="center">
<img src="https://user-images.githubusercontent.com/47793072/82252454-05491b80-991d-11ea-92f9-c54132d3fa16.png" width=300px/>
<img src="https://user-images.githubusercontent.com/47793072/83171569-51961780-a0e4-11ea-8d20-600266a76ff0.png" width=300px/>
</div>

```python
plt.imshow((np.arange(64).reshape(8,8) - 32)**2)
plt.title("Matplotlib's Default Colorbar")
plt.colorbar()
plt.show()

plt.imshow((np.arange(64).reshape(8,8) - 32)**2)
plt.title("PythonQOL's Default Colorbar")
pqol.colorbar() #Note it is pqol.colorbar(), not plt.colorbar().
plt.show()
```











## Create a well-labeled colorbar for discrete data
In its most basic form, this is accomplished by:
```python
data = ... #your data goes here
pqol.discrete_imshow(data, colorbar=True)
```

Below are some examples of using `pqol.discrete_imshow`, and matplotlib's imshow for comparison.

<div align="center">
<img src="https://user-images.githubusercontent.com/47793072/83172250-4d1e2e80-a0e5-11ea-9b78-d17014645b34.png" width=300px/>
<img src="https://user-images.githubusercontent.com/47793072/83172251-4d1e2e80-a0e5-11ea-9bb1-49a3447f2676.png" width=300px/>
</div>

```python
image_data = np.array([[-8,-4],[0,4],[8,12]])

## Default matplotlib imshow ##
plt.imshow(image_data)
plt.title("Default imshow")
plt.colorbar()
plt.show()

## Default PlotQOL discrete_imshow ##
pqol.discrete_imshow(image_data, do_colorbar=True)
plt.title("discrete_imshow (default)")
plt.show()
```

<div align="center">
<img src="https://user-images.githubusercontent.com/47793072/83172247-4d1e2e80-a0e5-11ea-898d-2032f738b073.png" width=300px/>
<img src="https://user-images.githubusercontent.com/47793072/83172249-4d1e2e80-a0e5-11ea-884d-fae648f8ee3c.png" width=300px/>
</div>

```python
image_data = np.array([[-8,-4],[0,4],[8,12]]) #same data in prior example

## PlotQOL discrete_imshow, custom 1 ##
colormap = 'BuPu'        #colormap. first 2 plots were 'viridis' by default.
cgrid=dict(color='gold', #gridlines of colorbar - color.
           linewidth=3 ) #gridlines of colorbar - linewidth.
stepsize = 2             #discrete step size. == 1 by default.
pqol.discrete_imshow(image_data, base_cmap=colormap, step=stepsize,
                     do_colorbar=True, cgrid_params=cgrid)
plt.title("discrete_imshow, custom 1")
plt.show()

## PlotQOL discrete_imshow, custom 2 ##
colormap = 'BuPu'      #colormap. first 2 plots were 'viridis' by default.
cgrid=dict(grid=False) #gridlines of colorbar - removed.
stepsize = 4           #discrete step size. == 1 by default.
pqol.discrete_imshow(image_data, base_cmap=colormap, step=stepsize,
                     do_colorbar=True, cgrid_params=cgrid)
plt.title("discrete_imshow, custom 2")
plt.show()
```

For further customization consider combining the `pqol.colorbar(discrete=True)` and `pqol.discrete_cmap()` functions.












## Create a discrete colormap
At the heart of the `discrete_imshow` and `Nth_color` examples above is the `discrete_cmap` function. Most users will not need to use this function direction, but rather may prefer to call the functions from the previous examples.

In its most basic form, creating a discrete colormap is accomplished by:
```python
pqol.discrete_cmap(N, cmap) #N=number of colors, cmap = colormap object, string, or None
```
This will create a discrete colormap with `N` colors, interpolated based on the colormap represented by `cmap`:
- If `cmap` is `None`, uses the default colormap (`plt.cm.get_cmap(None)`, likely `'viridis'`).
- If `cmap` is a string, uses matplotlib's colormap represented by that string. \*
- If `cmap` is a colormap, uses cmap itself. 
 
\*See the "Show all available colormap options" example, below.

## Show all available colormap options
Matplotlib has many default colormap options, but no default way to view all the options available, as far as I know. In the documentation there is [a page with an image containing all the default colormaps](https://matplotlib.org/3.1.0/tutorials/colors/colormaps.html), but it can get annoying to go to that page every time you want to check the available options. `QOL/plots` solves this by adapting the example from that page, to let you reproduce the image of all the colormap options.

In its simplest form, showing all available colormap options is accomplished by:
```python
pqol.colormaps()
```
This will print all the default colormaps available, as per the example in matplotlib's online documentation.

For more advanced usage, you may enter any keywords that are accepted by `plt.imshow`. For example, to see what all the colormaps look like when mostly transparent, you could do `pqol.colormaps(alpha=0.3)`


##TODO: update page with these examples
- Determine the Nth color (e.g. in default plot color cycle)