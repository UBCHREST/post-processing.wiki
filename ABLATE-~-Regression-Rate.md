This guide illustrates how to get center line RMS heat flux from ablate. It assumes that you ran ablate with the BoundarySolverMonitor for the sublimation boundary.

```yaml
monitors:
      - !ablate::monitors::BoundarySolverMonitor
```

1. Extract center line using VisIt
   1. Open the boundary solver monitor results in VisIt
   2. Draw a Pseudocolor of the regression rate
   3. Insert a single slice aligned down center of the wax
      - Z axis, 0 intersept
      - Make sure to project to 2D
   4. Add a scalar expression for x.  This allows that the cell center can be exported as well
      - `zone_centers(domain)[0]`
      <img src="https://user-images.githubusercontent.com/75279702/195192032-042b12a8-1298-48f1-aed8-f77e8f994a5c.jpg" width=50% height=50%>
   5. Export Data base as curve2D file
      - Select `Export all time states`
      - Change the format to `.%04d`
      - Add `x` as an extra output variable
   6. Select export and choose default options
      
      <img src="https://user-images.githubusercontent.com/75279702/195192591-41a1b184-51e7-4e55-9583-aa250630240b.jpg" width=30% height=50%>


