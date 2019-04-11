## `ElementStructuralStiffnessProvider`

Responsible for providing elemental stiffness matrix for the global matrix assembly.
```csharp
public class MSolve.Edu.FEM.ElementStructuralStiffnessProvider

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Matrix2D` | Matrix(`Element` element) | Retrieves the element stiffness matrix. | 


## `GenericDOFEnumerator`

Retrieves element connectivity data required for matrix assembly.
```csharp
public class MSolve.Edu.FEM.GenericDOFEnumerator

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IList<IList<DOFType>>` | GetDOFTypes(`Element` element) | Retrieves the dof types of each node. | 
| `IList<IList<DOFType>>` | GetDOFTypesForDOFEnumeration(`Element` element) | Retrieves the dof types of each node. | 
| `IList<Node>` | GetNodesForMatrixAssembly(`Element` element) | Retrieves the element nodes. | 
| `Double[]` | GetTransformedDisplacementsVector(`Double[]` vector) | Retrieves displacements transformed from local to global coordinate system. | 
| `Double[]` | GetTransformedForcesVector(`Double[]` vector) | Retrieves displacements transformed from local to global coordinate system. | 
| `Matrix2D` | GetTransformedMatrix(`Matrix2D` matrix) | Retrieves matrix transformed from local to global coordinate system. | 


## `GlobalMatrixAssemblerSkyline`

Assembles the global stiffness matrix.
```csharp
public static class MSolve.Edu.FEM.GlobalMatrixAssemblerSkyline

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `SkylineMatrix2D` | CalculateGlobalMatrix(`Model` model, `Dictionary<Int32, Dictionary<DOFType, Int32>>` nodalDOFsDictionary, `ElementStructuralStiffnessProvider` elementProvider) | Calculates the global stiffness matrix. | 
| `SkylineMatrix2D` | CalculateGlobalMatrix(`Model` model, `ElementStructuralStiffnessProvider` elementProvider) | Calculates the global stiffness matrix. | 


## `ProblemStructural`

Responsible for the assembly of the global stiffness matrix.
```csharp
public class MSolve.Edu.FEM.ProblemStructural

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | CalculateMatrix(`SkylineLinearSystem` linearSystem) | Builds the global stiffness matrix. | 


