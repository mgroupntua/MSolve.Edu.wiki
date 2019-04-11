## `EulerBeam2D`

Represents a two-dimensional beam finite element with the typical Euler-Bernoulli formulation.  For further information about the Euler-Bernoulli beam theory used for this element  please refer to https://en.wikipedia.org/wiki/Euler%E2%80%93Bernoulli_beam_theory
```csharp
public class MSolve.Edu.FEM.Elements.EulerBeam2D
    : Element

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | Density | Density of the material used in `MSolve.Edu.FEM.Elements.EulerBeam2D` | 
| `GenericDOFEnumerator` | DOFEnumerator | <inheritdoc cref="T:MSolve.Edu.FEM.GenericDOFEnumerator" /> | 
| `Double` | MomentOfInertia | Moment of Inertia of a cross-section of the beam element.  Constant throughout the length of the element.  Must be initialized at the instantiation of a `MSolve.Edu.FEM.Elements.EulerBeam2D` element,  otherwise will result in zero-element of the stiffness matrix. | 
| `Double` | SectionArea | Cross-section area A, of the Euler-Bernoulli beam formulation.  Constant throughout the length of the beam element.  Must be initialized at the instantiation of a `MSolve.Edu.FEM.Elements.EulerBeam2D` element,  otherwise will result in zero-element of the stiffness matrix. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IList<IList<DOFType>>` | GetElementDOFTypes(`Element` element) | A list with size equal to the number of nodes, each containing a list with the degrees of freedom of each node. | 
| `IList<Node>` | GetNodesForMatrixAssembly(`Element` element) | A list with the nodes of the `MSolve.Edu.FEM.Elements.EulerBeam2D` element. | 
| `Matrix2D` | StiffnessMatrix(`Element` element) | Method that calculates the stiffness matrix of an Euler-Bernoulli beam element, with constant Young Modulus, E, Section Area A and Moment of Inertia I. | 


## `Quad4`

Represents a quadrilateral two-dimensional element with four nodes. Can be used with either plane stress or plane strain materials.  For further information on the isoparametric quadrilateral elements please refer to http://kis.tu.kielce.pl/mo/COLORADO_FEM/colorado/IFEM.Ch17.pdf
```csharp
public class MSolve.Edu.FEM.Elements.Quad4
    : Element

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | Density | Density of the material used in `MSolve.Edu.FEM.Elements.Quad4` | 
| `GenericDOFEnumerator` | DOFEnumerator | <inheritdoc cref="T:MSolve.Edu.FEM.GenericDOFEnumerator" /> | 
| `Double` | Thickness | Thickness t, of the isoparametric four-noded quadrilateral.  Constant throught the element.  Must be initialized at the instantiation of a `MSolve.Edu.FEM.Elements.Quad4` element,  otherwise will result in a zero stiffness matrix. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double[]` | CalculateForces(`Element` element, `Double[]` localTotalDisplacements, `Double[]` localdDisplacements) |  | 
| `Tuple<Double[], Double[]>` | CalculateStresses(`Element` element, `Double[]` localDisplacements, `Double[]` localdDisplacements) | Calculates and returns the strains and stresses of a gauss point of the `MSolve.Edu.FEM.Elements.Quad4` element. | 
| `IList<IList<DOFType>>` | GetElementDOFTypes(`Element` element) | A list with size equal to the number of nodes, each containing a list with the degrees of freedom of each node. | 
| `IList<Node>` | GetNodesForMatrixAssembly(`Element` element) | A list with the nodes of the `MSolve.Edu.FEM.Elements.Quad4` element. | 
| `Matrix2D` | StiffnessMatrix(`Element` element) | Method that calculates the stiffness matrix of an isoparametric four-noded quadrilateral element, with constant thickness. | 


## `Truss2D`

Represents a two-dimensional truss element. For further information about the theory used for this element  please refer to <see href="http://www.unm.edu/~bgreen/ME360/Finite%20Element%20Truss.pdf" />
```csharp
public class MSolve.Edu.FEM.Elements.Truss2D
    : Element

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | Density | Density of the material used in `MSolve.Edu.FEM.Elements.Truss2D` | 
| `GenericDOFEnumerator` | DOFEnumerator | <inheritdoc cref="T:MSolve.Edu.FEM.GenericDOFEnumerator" /> | 
| `Double` | SectionArea | Cross-section area A, of the Euler-Bernoulli beam formulation.  Constant throughout the length of the beam element.  Must be initialized at the instantiation of a `MSolve.Edu.FEM.Elements.Truss2D` element,  otherwise will result in zero-element of the stiffness matrix. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | CalculateAxialStress(`Element` element, `Double[]` localDisplacements, `Double[]` local_d_Displacements) | Calculates the axial stress of a `MSolve.Edu.FEM.Elements.Truss2D` element. | 
| `Double[]` | CalculateForces(`Element` element, `Double[]` localDisplacements, `Double[]` localdDisplacements) |  | 
| `Tuple<Double[], Double[]>` | CalculateStresses(`Element` element, `Double[]` local_Displacements, `Double[]` local_d_Displacements) | Calculates and returns the strains and stresses of an section of the `MSolve.Edu.FEM.Elements.Truss2D` element. | 
| `IList<IList<DOFType>>` | GetElementDOFTypes(`Element` element) | A list with size equal to the number of nodes, each containing a list with the degrees of freedom of each node. | 
| `IList<Node>` | GetNodesForMatrixAssembly(`Element` element) | A list with the nodes of the `MSolve.Edu.FEM.Elements.Truss2D` element. | 
| `Matrix2D` | StiffnessMatrix(`Element` element) | Method that calculates the stiffness matrix of an Euler-Bernoulli beam element, with constant Young Modulus E and Section Area A. | 
| `Matrix2D` | TransformationMatrix(`Element` element) | Calculates the transformation matrix of the `MSolve.Edu.FEM.Elements.Truss2D` element. | 


