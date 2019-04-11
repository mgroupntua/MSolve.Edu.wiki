## `LinearAnalyzer`

This class makes the appropriate arrangements for the solution of linear systems of equations
```csharp
public class MSolve.Edu.Analyzers.LinearAnalyzer

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `StaticAnalyzer` | ParentAnalyzer | The parent analyzer that transforms the physical problem to a system of equations | 
| `SolverSkyline` | Solver | The solver instance that will solve the linear system of equations at hand | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Initialize() | Makes the proper solver-specific initializations before the solution of the linear system of equations. This method MUST be called before the actual solution of the aforementioned system | 
| `void` | Solve() | Solves the linear system of equations by calling the corresponding method of the specific solver attached during construction of the current instance | 


## `StaticAnalyzer`

This class constructs the system of equations to be solved and utilizes a child analyzer for handling the solution of these equations
```csharp
public class MSolve.Edu.Analyzers.StaticAnalyzer

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `LinearAnalyzer` | ChildAnalyzer | The analyzer that will solve the system of equations arising from the actual physical problem | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | BuildMatrices() | Builds the appropriate linear system matrix and updates the linear system instance used in the constructor | 
| `void` | Initialize() | Makes the proper solver-specific initializations before the solution of the linear system of equations. This method MUST be called before the actual solution of the aforementioned system | 
| `void` | Solve() | Solves the linear system of equations by calling the corresponding method of the specific solver attached during construction of the current instance | 


