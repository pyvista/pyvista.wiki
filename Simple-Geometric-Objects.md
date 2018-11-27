Simple geometric objects can be plotted using vtkInterface

```python
import vtki
cylinder = vtki.Cylinder([10, 10, 0], [1, 1, 1], 1, 5)
cylinder.plot()

arrow = vtki.Arrow([0, 0, 0], [1, 1, 1])
arrow.plot()
```

See help(vtki.geometric_objects) for available objects and their parameters.