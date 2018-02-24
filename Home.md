# xformArrayNodes
Utility nodes for performing calculations on arrays of transform components.

## Description
Maya has plenty of math nodes for performing calculations on transform component. However, these nodes are atomic, only operating on a single transform component. Using transform component arrays, repeated node graphs can be collapsed into a single node graph.

## Plugin Contents
### Commands
- [getArrayAttr](https://github.com/yantor3d/xformArrayNodes/wiki/Get-Array-Attr-Command)

### Data
- [angleArray](https://github.com/yantor3d/xformArrayNodes/wiki/Angle-Array-Data)
- [eulerArray](https://github.com/yantor3d/xformArrayNodes/wiki/Euler-Array-Data)
- [quatArray](https://github.com/yantor3d/xformArrayNodes/wiki/Quaternion-Array-Data)

### Nodes
##### Angle Array Nodes
- [angleArrayCtor](https://github.com/yantor3d/xformArrayNodes/wiki/Angle-Array-Constructor)
- [angleArrayIter](https://github.com/yantor3d/xformArrayNodes/wiki/Angle-Array-Iteration)
- [angleToDoubleArray](https://github.com/yantor3d/xformArrayNodes/wiki/Angle-To-Double-Array)
- [doubleToAngleArray](https://github.com/yantor3d/xformArrayNodes/wiki/Double-To-Angle-Array)
##### Euler Rotation Array Nodes
- [packEulerArray](https://github.com/yantor3d/xformArrayNodes/wiki/Pack-Euler-Array)
- [unpackEulerArray](https://github.com/yantor3d/xformArrayNodes/wiki/Unpack-Euler-Array)
##### Matrix Array Nodes
- [composeMatrixArray](https://github.com/yantor3d/xformArrayNodes/wiki/Compose-Matrix-Array)
- [decomposeMatrixArray](https://github.com/yantor3d/xformArrayNodes/wiki/Decompose-Matrix-Array)
- [matrixArrayOp](https://github.com/yantor3d/xformArrayNodes/wiki/Matrix-Array-Op)
- [packMatrixArray](https://github.com/yantor3d/xformArrayNodes/wiki/Pack-Matrix-Array)
- [unpackMatrixArray](https://github.com/yantor3d/xformArrayNodes/wiki/Unpack-Matrix-Array)
##### Quaternion Array Nodes
- [eulerToQuatArray](https://github.com/yantor3d/xformArrayNodes/wiki/Euler-To-Quaternion-Array)
- [packQuatArray](https://github.com/yantor3d/xformArrayNodes/wiki/Pack-Quaternion-Array)
- [quatArrayBinaryOp](https://github.com/yantor3d/xformArrayNodes/wiki/Quaternion-Array-Binary-Operator)
- [quatArrayUnaryOp](https://github.com/yantor3d/xformArrayNodes/wiki/Quaternion-Array-Unary-Operator)
- [quatToEulerArray](https://github.com/yantor3d/xformArrayNodes/wiki/Quaternion-To-Euler-Array)
- [slerpQuatArray](https://github.com/yantor3d/xformArrayNodes/wiki/Slerp-Quaternion-Arrays)
- [unpackQuatArray](https://github.com/yantor3d/xformArrayNodes/wiki/Unpack-Quaternion-Array)
##### Vector Array Nodes
- [lerpVectorArray](https://github.com/yantor3d/xformArrayNodes/wiki/Lerp-Vector-Arrays)
- [packVectorArray](https://github.com/yantor3d/xformArrayNodes/wiki/Pack-Vector-Array)
- [pointToVectorArray](https://github.com/yantor3d/xformArrayNodes/wiki/Point-To-Vector-Array)
- [rotateVectorArray](https://github.com/yantor3d/xformArrayNodes/wiki/Rotate-Vector-Array)
- [unpackVectorArray](https://github.com/yantor3d/xformArrayNodes/wiki/Unpack-Vector-Array)
- [vectorArrayBinaryOp](https://github.com/yantor3d/xformArrayNodes/wiki/Vector-Array-Binary-Operator)
- [vectorArrayMatrixOp](https://github.com/yantor3d/xformArrayNodes/wiki/Vector-Array-Matrix-Operator)
- [vectorArrayScalarOp](https://github.com/yantor3d/xformArrayNodes/wiki/Vector-Array-Scalar-Operator)
- [vectorArrayToDoubleOp](https://github.com/yantor3d/xformArrayNodes/wiki/Vector-Array-To-Double-Operator)
- [vectorArrayUnaryOp](https://github.com/yantor3d/xformArrayNodes/wiki/Vector-Array-Unary-Operator)
- [vectorToPointArray](https://github.com/yantor3d/xformArrayNodes/wiki/Vector-To-Point-Array)