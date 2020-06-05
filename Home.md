# Welcome to the PythonQOL wiki!

The wiki is a place for sharing examples of the many things PythonQOL makes easier.  
_(To get started with downloading & using the code, check out the [README](https://github.com/Sevans711/PythonQOL/blob/master/README.md) and/or the [PythonQOL repository homepage](https://github.com/Sevans711/PythonQOL).)_

PythonQOL is intended to tackle the many small and tedious things that can frequently slow you down while coding in Python, and provide simple calls for things the computer "should just know how to do!"

## PythonQOL is split into three parts:

### 1) QOL.plots
Assists in use of matplotlib.pyplot. The goal of this code is to turn intuitively simple tasks into simple, well-documented, single-function calls that do something sensible by default, and can be customized via optional parameters. Examples include:
- [Annotation:](https://github.com/Sevans711/PythonQOL/wiki/Annotation)
  - [Create a horizontal or vertical line and label it with text](https://github.com/Sevans711/PythonQOL/wiki/Annotation#create-a-horizontal-or-vertical-line-and-label-it-with-text)
  - Find the "least bad" spot on a plot for annotation, and...
    - [...put a textbox there](https://github.com/Sevans711/PythonQOL/wiki/Annotation#find-the-emptiest-spot-on-the-plot-and-put-a-textbox-there)
    - ...put a legend there
    - [...show visually the "badness" grid for annotation placement](https://github.com/Sevans711/PythonQOL/wiki/Annotation#choose-badness-by-visual-inspection)
- [Colors & Colorbars:](https://github.com/Sevans711/PythonQOL/wiki/Colors-&-Colorbars)
  - [Determine the Nth color...](https://github.com/Sevans711/PythonQOL/wiki/Colors-&-Colorbars#determine-the-nth-color)
    - [...in default plot color cycle](https://github.com/Sevans711/PythonQOL/wiki/Colors-&-Colorbars#nth-color-in-default-plot-color-cycle)
    - [...for a custom plot color cycle](https://github.com/Sevans711/PythonQOL/wiki/Colors-&-Colorbars#nth-color-in-custom-color-cycle)
  - [Create a nice colorbar (default)](https://github.com/Sevans711/PythonQOL/wiki/Colors-&-Colorbars#create-a-nice-colorbar)
  - [Create a well-labeled colorbar for discrete data](https://github.com/Sevans711/PythonQOL/wiki/Colors-&-Colorbars#create-a-well-labeled-colorbar-for-discrete-data)
  - [Create a discrete colormap](https://github.com/Sevans711/PythonQOL/wiki/Colors-&-Colorbars#create-a-discrete-colormap)
  - [Show all available colormap options](https://github.com/Sevans711/PythonQOL/wiki/Colors-&-Colorbars#show-all-available-colormap-options)
- save your plot without worrying about overwriting an existing file.
- set ylim based on custom-picked xlim and the data shown in the plot.
- plot all variables in a dict() and labeling each plot by keys.
### 2) QOL.files
Assists in storing your data via h5py. The goal of this code is to allow for single-line calls to store and read information, without requiring the user to navigate through tiers of directories. The main quality of life improvements from this code are:
  - a default save-location for your h5 files saved via this module.
  - write data by just choosing a filename (without worrying about folders/paths).
  - read data by just choosing a filename (without worrying about folders/paths).
  - write or read a dictionary (possibly whose elements are dictionaries) object into/from h5 format.
### 3) QOL.codes
Assists with other miscellaneous bits of code. Some functions here are just short snippets of code that are quick to reproduce but easy to forget. Other functions perform miscellaneous helpful tasks. Examples include:
  - remove one 'layer' from a list of lists.
  - list attributes of a class.
  - determine if two strings match, allowing for leading and/or trailing asterisks as wildcards.

### Please use the sidebar for navigation to further documentation, description, and examples.