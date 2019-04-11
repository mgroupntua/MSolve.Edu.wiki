## `DOFType`

An enum containing all possible degrees of freedom that a node can have in the context of MSolve.
```csharp
public enum MSolve.Edu.FEM.Entities.DOFType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Unknown | Default value | 
| `1` | X | Displacement X | 
| `2` | Y | Displacement Y | 
| `3` | Z | Displacement Z | 
| `4` | RotZ | Rotation Z | 


## `Element`

An abstract Element class that defines the basic properties and methods of a finite element.
```csharp
public abstract class MSolve.Edu.FEM.Entities.Element

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `GenericDOFEnumerator` | DOFEnumerator | <inheritdoc cref="T:MSolve.Edu.FEM.GenericDOFEnumerator" /> | 
| `Int32[]` | DOFs | Gets or sets element DOFs. | 
| `Element` | ElementType | Gets or sets a concrete implementation the class. | 
| `Int32` | ID | Gets or sets the element ID. | 
| `IList<Node>` | INodes | Provides a list with the nodes of the element. | 
| `IList<Node>` | Nodes | Provides a list with the nodes of the element. | 
| `Dictionary<Int32, Node>` | NodesDictionary | A dictionary that contains the element nodes by IDs. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AddNode(`Node` node) | Adds a node the element node dictionary. | 
| `void` | AddNodes(`IList<Node>` nodes) | Adds a list of nodes to the element node dictionary. | 
| `IList<IList<DOFType>>` | GetElementDOFTypes(`Element` element) | A list with size equal to the number of nodes, each containing a list with the degrees of freedom of each node. | 
| `Matrix2D` | StiffnessMatrix(`Element` element) | Calculates the element stiffness matrix. | 


## `GaussLegendrePoint1D`

Defines an one-dimensional Gauss Legendre integration point.
```csharp
public class MSolve.Edu.FEM.Entities.GaussLegendrePoint1D

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | Coordinate | Gets or sets the parametric coordinate of the integration point. | 
| `Double` | WeightFactor | Gets or sets the weight of the integration point. | 


## `GaussLegendrePoint3D`

Defines a three-dimensional Gauss Legendre integration point.
```csharp
public class MSolve.Edu.FEM.Entities.GaussLegendrePoint3D

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double[,]` | DeformationMatrix |  | 
| `Double` | Eta |  | 
| `Double` | WeightFactor |  | 
| `Double` | Xi |  | 
| `Double` | Zeta |  | 


## `GaussQuadrature`

Provides one-dimensional Gauss-Legendre points and weights.  For more information on Gauss quadrature please refer to <see href="https://en.wikipedia.org/wiki/Gaussian_quadrature" />
```csharp
public class MSolve.Edu.FEM.Entities.GaussQuadrature

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `GaussLegendrePoint1D[]` | GetGaussLegendrePoints(`Int32` integrationDegree) |  | 


## `Load`

Defines a load for a specific degree of freedom of a node
```csharp
public class MSolve.Edu.FEM.Entities.Load

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | Amount | Gets or sets the magnitude of the load. | 
| `DOFType` | DOF | Gets or sets the DOFType the load will be applied to. | 
| `Node` | Node | Gets or sets the node of the load. | 


## `Model`

```csharp
public class MSolve.Edu.FEM.Entities.Model

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IList<Element>` | Elements | Return a list with the elements of the model. | 
| `Dictionary<Int32, Element>` | ElementsDictionary | Dictionary that contains all elements of the model. | 
| `Double[]` | Forces | Returns the force vector of the model. | 
| `IList<Load>` | Loads | Return a list with the Loads of the model. | 
| `Dictionary<Int32, Dictionary<DOFType, Int32>>` | NodalDOFsDictionary | Dictionary that links node.ID and DOFType with the equivalent global nodal dof number. | 
| `IList<Node>` | Nodes | Return a list with the nodes of the model. | 
| `Dictionary<Int32, Node>` | NodesDictionary | Dictionary that contains all dofs of the model. | 
| `Int32` | TotalDOFs | Gets the total dofs of the model. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AssignLoads() | Assigns the loads to the force vector. | 
| `void` | Clear() | Clears all model data. | 
| `void` | ConnectDataStructures() | Connects Elements, Nodes and Assign Loads. | 


## `Node`

```csharp
public class MSolve.Edu.FEM.Entities.Node

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `List<DOFType>` | Constraints | A list that contains all constrained `MSolve.Edu.FEM.Entities.DOFType` of a node. | 
| `Dictionary<Int32, Element>` | ElementsDictionary | A dictionary that contains all elements connected to this node. | 
| `Int32` | ID | Gets or sets the element ID. | 
| `Double` | X | Gets or sets the cartesian X coordinate of the node. | 
| `Double` | Y | Gets or sets the cartesian Y coordinate of the node. | 
| `Double` | Z | Gets or sets the cartesian Z coordinate of the node. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() | Converts to string. | 


