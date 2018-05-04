Quad Mesh Example
-----------------
This brief example creates a simple surface mesh using quadrilateral faces.

```python
import vtkInterface as vtki
import numpy as np

points = np.array([[0., 0., 0.],
                   [4., 0., 0.],
                   [4., 4., 0.],
                   [0., 4., 0.],
                   [2., 0., 0.],
                   [4., 2., 0.],
                   [2., 4., 0.],
                   [0., 2., 0.],
                   [2., 2., 0.]])

faces = np.array([[4, 0, 4, 8, 7],
                  [4, 7, 8, 6, 3],
                  [4, 4, 1, 5, 8],
                  [4, 8, 5, 2, 6]])

mesh = vtki.PolyData(points, faces)
mesh.Plot()
```