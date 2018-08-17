Simple geometric objects can be plotted using vtkInterface

```python
import vtkInterface as vtki
cylinder = vtki.Cylinder([10, 10, 0], [1, 1, 1], 1, 5)
cylinder.Plot()

arrow = vtki.Arrow([0, 0, 0], [1, 1, 1])
arrow.Plot()
```

See help(vtki.geometric_objects) for available objects and their parameters.