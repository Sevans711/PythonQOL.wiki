# Nice Colorbars
On this page are examples of how PlotQOL can help you make nice colorbars.
- Creating a nice colorbar (default)
- Creating a well-labeled colorbar for discrete data

## Creating a nice colorbar
In its most basic form, this is accomplished by:  
```python
pqol.colorbar()
```

For comparison, below are images showing matplotlib's default colorbar and PlotQOL's default colorbar.

<img src="https://user-images.githubusercontent.com/47793072/82252454-05491b80-991d-11ea-92f9-c54132d3fa16.png" width="300"/>
<img src="https://user-images.githubusercontent.com/47793072/82252455-05491b80-991d-11ea-97f4-b04aa9d7dce6.png" width="300"/>

```python
plt.imshow((np.arange(64).reshape(8,8) - 32)**2)
plt.title("Matplotlib's Default Colorbar")
plt.colorbar()
plt.show()

plt.imshow((np.arange(64).reshape(8,8) - 32)**2)
plt.title("PlotQOL's Default Colorbar")
pqol.colorbar() #Note it is pqol.colorbar(), not plt.colorbar().
plt.show()
```

## Creating a well-labeled colorbar for discrete data