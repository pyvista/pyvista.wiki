Vector data can be added to a vtkInterface object and subsequently saved using ``AddPointScalars``.  For example:

```python
import numpy as np
import vtkInterface

x = np.arange(-10, 10, 0.25)
y = np.arange(-10, 10, 0.25)
z = 0
x, y, z = np.meshgrid(x, y, z)
data = np.column_stack((x.flatten(), y.flatten(), x.flatten()))
grid = vtkInterface.StructuredGrid(x, y, z)
grid.AddPointScalars(data, "data")
grid.Write("test.vts")

```
Notice that ``Array 0 name = my point data`` when printing the grid below.

```
>>> print(grid)
vtkStructuredGrid (0x2370610)
  Debug: Off
  Modified Time: 67169
  Reference Count: 1
  Registered Events: (none)
  Information: 0x225af90
  Data Released: False
  Global Release Data: Off
  UpdateTime: 0
  Field Data:
    Debug: Off
    Modified Time: 66494
    Reference Count: 1
    Registered Events: (none)
    Number Of Arrays: 0
    Number Of Components: 0
    Number Of Tuples: 0
  Number Of Points: 6400
  Number Of Cells: 6241
  Cell Data:
    Debug: Off
    Modified Time: 66497
    Reference Count: 1
    Registered Events: 
      Registered Observers:
        vtkObserver (0x1d9f1f0)
          Event: 33
          EventName: ModifiedEvent
          Command: 0x2269f90
          Priority: 0
          Tag: 1
    Number Of Arrays: 0
    Number Of Components: 0
    Number Of Tuples: 0
    Copy Tuple Flags: ( 1 1 1 1 1 0 1 1 )
    Interpolate Flags: ( 1 1 1 1 1 0 0 1 )
    Pass Through Flags: ( 1 1 1 1 1 1 1 1 )
    Scalars: (none)
    Vectors: (none)
    Normals: (none)
    TCoords: (none)
    Tensors: (none)
    GlobalIds: (none)
    PedigreeIds: (none)
    EdgeFlag: (none)
  Point Data:
    Debug: Off
    Modified Time: 67169
    Reference Count: 1
    Registered Events: 
      Registered Observers:
        vtkObserver (0x22abd60)
          Event: 33
          EventName: ModifiedEvent
          Command: 0x2269f90
          Priority: 0
          Tag: 1
    Number Of Arrays: 1
    Array 0 name = my point data
    Number Of Components: 3
    Number Of Tuples: 6400
    Copy Tuple Flags: ( 1 1 1 1 1 0 1 1 )
    Interpolate Flags: ( 1 1 1 1 1 0 0 1 )
    Pass Through Flags: ( 1 1 1 1 1 1 1 1 )
    Scalars: (none)
    Vectors: (none)
    Normals: (none)
    TCoords: (none)
    Tensors: (none)
    GlobalIds: (none)
    PedigreeIds: (none)
    EdgeFlag: (none)
  Bounds: 
    Xmin,Xmax: (-10, 9.75)
    Ymin,Ymax: (-10, 9.75)
    Zmin,Zmax: (0, 0)
  Compute Time: 67171
  Number Of Points: 6400
  Point Coordinates: 0x1bc2d10
  Locator: 0
  Dimensions: (80, 80, 1)
  Extent: 0, 79, 0, 79, 0, 0
)
```