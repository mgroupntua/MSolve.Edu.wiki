## `Matrix2D`

This class represents two-dimensional matrices and the linear algebra operations that can be applied on them
```csharp
public class MSolve.Edu.LinearAlgebra.Matrix2D

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Columns | Number of columns of this matrix | 
| `Double[,]` | Data | Matrix data as it is stored internally | 
| `Double` | Item |  | 
| `Int32` | Rows | Number of rows of this matrix | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`Matrix2D` B) | Changes the data of this instance by adding another matrix to it | 
| `void` | AxpyIntoThis(`Matrix2D` matrix, `Double` scalar) | Changes the data of this matrix instance by making the addition of another matrix multiplied by a scalar (Axpy) | 
| `void` | Clear() | Fills the matrix with zeros | 
| `void` | LinearCombination(`List<Double>` coefficients, `List<Matrix2D>` matrices) | Changes the data of this instance by adding a linear combination of matrices | 
| `void` | Multiply(`Vector` vIn, `Double[]` vOut) | Multiplies this matrix with a vector and stores the result to a double array | 
| `void` | Multiply(`Double[]` vIn, `Double[]` vOut) | Multiplies this matrix with a vector and stores the result to a double array | 
| `void` | Scale(`Double` scale) | Changes the data of this instance by multiplying them with a scalar | 
| `Matrix2D` | Transpose() | Generates a new matrix instance with the same data, having juxtaposed the rows with the columns | 


## `SkylineMatrix2D`

This class represents two-dimensional symmetric sparse matrices which are stored in a skyline format and the linear algebra operations that can be applied on them
```csharp
public class MSolve.Edu.LinearAlgebra.SkylineMatrix2D

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Columns | The number of columns of this matrix | 
| `Double[]` | Data | Data of the matrix | 
| `Boolean` | IsFactorized | Is true if matrix has been factorized and is ready for forward and backward substitutions for solving linear systems | 
| `Double` | Item |  | 
| `Int32[]` | RowIndex | Index of diagonal elements inside the data double array | 
| `Int32` | Rows | The number of rows of this matrix | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Factorize(`Double` tolerance, `List<Vector>` nullSpace, `List<Int32>` nullSpaceCols) | Performs an in-place LDL factorization | 
| `void` | LinearCombination(`IList<Double>` coefficients, `IList<SkylineMatrix2D>` matrices) | Changes the data of this instance by adding a linear combination of matrices | 
| `void` | Multiply(`Vector` vIn, `Double[]` vOut, `Double` scaleFactor, `Int32` vInStartIndex, `Int32` vOutStartIndex, `Boolean` clearvOut) | Multiplies this matrix with vIn, starting from vInStartIndex, scaled by scaleFactor and stores it to vOut, starting from vOutStartIndex and clear vOut if clearvOut flag is true | 
| `void` | Multiply(`Vector` vIn, `Double[]` vOut) | Multiplies this matrix with vIn, starting from vInStartIndex, scaled by scaleFactor and stores it to vOut, starting from vOutStartIndex and clear vOut if clearvOut flag is true | 
| `void` | Scale(`Double` scaleFactor) | Scales all of the matrix data with the number scale | 
| `void` | Solve(`Vector` rhs, `Vector` result) | Performs forward and backward substitution for the solution of a linear system with rhs as its right-hand side. The Factorize method needs to be called prior to using this method | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `SkylineMatrix2D` | Empty(`Int32` rows) | Generates a new matrix instance with a specific number of rows with empty data | 


## `Vector`

This class represents one-dimensional vectors and the linear algebra operations that can be applied on them
```csharp
public class MSolve.Edu.LinearAlgebra.Vector

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double[]` | Data | The double array that the vector data is stored at | 
| `Double` | Item |  | 
| `Int32` | Length | The length of the array | 
| `Double` | Norm | Second order norm of this vector | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`Vector` v) | Changes the data of this instance by adding another vector to it | 
| `void` | Clear() | Clears the data | 
| `void` | CopyFrom(`Int32` startIndex, `Int32` length, `Vector` fromVector, `Int32` fromStartIndex) | Copies data from the fromVector, starting from fromIndex with length size to this vector, starting from startIndex | 
| `void` | CopyTo(`Array` array, `Int32` index) | Copies ALL the data from this vector to an array starting from index | 
| `Double` | DotProduct(`Vector` y) | Calculates the dot product of this vector with another vector | 
| `void` | Scale(`Double` scale) | Changes the data of this instance by multiplying them with a scalar | 
| `void` | Subtract(`Vector` v) | Changes the data of this instance by subtracting another vector from it | 


