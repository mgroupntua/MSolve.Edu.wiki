## `ElasticMaterial2D`

Defines a two-dimensional elastic material with plane-strain or plane stress state.  For further information on 2D stress state please refer to <see href="http://www.unife.it/ing/lm.civile/insegnamenti/meccanica-delle-strutture/materiale-didattico/materiale-integrativo/planestates_zienkiewicz.pdf" />
```csharp
public class MSolve.Edu.FEM.Material.ElasticMaterial2D

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Matrix2D` | ConstitutiveMatrix | Gets the constitutive matrix . | 
| `Double[]` | Coordinates | Gets or sets the coordinates of the material instance. | 
| `Double` | PoissonRatio | Poisson Ration of the material. Must be set during instantiation of the material. | 
| `Vector` | Stresses | Gets stresses of the material. | 
| `StressState2D` | StressState | Gets the stress state of the material. | 
| `Double` | YoungModulus | Gets or sets the young modulus of the material. Must be set during instantiation of the material. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ElasticMaterial2D` | Clone() | Clones this instance. | 
| `void` | UpdateMaterial(`Vector` strains) | Given a strain vector updates the material state. | 


## `StressState2D`

Enum that defines two-dimensional stress state of the `MSolve.Edu.FEM.Material.ElasticMaterial2D`
```csharp
public enum MSolve.Edu.FEM.Material.StressState2D
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | PlaneStress |  | 
| `1` | PlaneStrain |  | 


