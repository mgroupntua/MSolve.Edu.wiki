## `SkylineLinearSystem`

This class represents a linear system as a collection of a skyline matrix and a right-hand side vector
```csharp
public class MSolve.Edu.Solvers.SkylineLinearSystem

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `SkylineMatrix2D` | Matrix | The matrix of the linear system in skyline format | 
| `Vector` | RHS | The right-hand side of the linear system | 
| `Vector` | Solution | The solution of the linear system, updated by a SkylineSolver | 


## `SolverSkyline`

This class manipulates a skyline linear system for its solution
```csharp
public class MSolve.Edu.Solvers.SolverSkyline

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Initialize() | Makes the proper initialization before the solution of the linear system of equations. This method MUST be called before the actual solution of the aforementioned system | 
| `void` | Solve() | Solves the linear system of this solver | 


