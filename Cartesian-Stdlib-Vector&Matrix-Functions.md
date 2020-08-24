## vector create use set() function
```lua
set(const &float,const &float)                                  --- return vector2 type
set(const &float,const &float, const &float)                    --- return vector type
set(const &float,const &float, const &float, const &float)      --- return vector4 type 
set(vector2,vector2)                                            --- return matrix2 type 
set(const vector&,const vector&, const vector&)                 --- return matrix3 type 
set(const vector4&,const vector4&, const vector4&, const vector&,)  --- return matrix type 
```
## OOP create method
```lua
p1 = vector2.new(1,1)
p1 = vector2:new(1,1)
p2 = vector:new(1,1,1)
p3 = vector4:new(1,1,1,1)

p1.x = 0
p1.y = 0

p2.x = 0
p2.y = 0
p2.z = 0

p3.x = 0
p3.y = 0
p3.z = 0
p4.w = 1

```

## normalize(),dot(),cross(),length(),distance()
```lua
p1 = vector.new(1,1,1)                              -- OOP create a vector3
print("p1 lua:",p1.x, p1.y, p1.z)
p2 = vector.new(1,1,1)
p3 = p1 + p2;
p3 = p3 + 1;
print("p3 lua:",p3.x, p3.y, p3.z)
print(p3)
p4 = set(1,0,1)
print(p4)
print("-------------- cross ------------------")
print(cross(   {1,0,0},      {0,1,0})   )            -- cross(table,    table)
print(cross(   set(1,0,0),   {0,1,0})   )            -- cross(vector,   table)
print(cross(   vector.new(1,0,0),   {0,1,0})   )     -- cross(vector,   table)
print(cross(   {1,0,0}  ,set(0,1,0) ))               -- cross(table,   vector)

print('--------- normalize() ----------------')
print(normalize(1,2,0) )                             -- normalize(float,float,float) return vector
print(normalize({1,2,0}) )                           -- normalize(table) return vector
print(normalize(vector2.new(1,2)) )                  -- normalize(vector2) return vector2
print(normalize(vector.new(1,2,1)) )                 -- normalize(vector)  return vector
print(normalize(set(1,2,1) ) )                       -- normalize(vector)  return vector

print('------------length() --------------------')
print(length(set(0,2,0)) )
print(length({0,2,0}) )                                      -- length a table vector
print(length({0,2,0,3,4,5,6,7,8}) )                          -- length a table vector

print('------------distance()-------------------')
print(distance(set(0,0,2), set(0,3,0) ));
print(distance({0,0,1},{0,1,0} ));
```

## matrix from set() function
```lua
print(set( set(1,0),    set(0,1) )    )                    -------- matrix2
print(set( set(1,0,0),  set(0,1,0),  set(0,0,1) )   )      -------- matrix3 set() is a overload function
print(set({1,0},{0,1}))                                    -------- matrix2 with lua table
print(set({1,0,0},{0,1,0},{0,0,1}) )                       -------- matrix3 with lua table
```
## matrix from OOP
```lua
local mat2 = matrix2.new(1)
local mat3 = matrix3.new(1)
local mat4 = matrix.new(1)
print(mat2)
print(mat3)
print(mat4)
```
## change matrix value
```lua
setmatrix2(mat2,0,0,1000)
setmatrix3(mat3,0,0,1000)
setmatrix(mat4,0,0,1000)
```
## matrix function 
* ```transform(const matrix4&, const vector3 &)```,but only support matrix4,overloaded function.oop imp. return matrix4 type。返回44矩阵.
* ```transform(const table&, const table&)```,but only support matrix4,overloaded function.args is table imp. return matrix4 type。返回44矩阵。但是参数是lua_table
* ```scale(const matrix4&, const vector3 &)```,but only support matrix4, return matrix4
* ```scale(const table&, const table&)```,but only support matrix4,args are table,return matrix4
* ```rotate(const matrix4&, const vector3 &)```,but only support matrix4,return matrix4
* ```rotate(const table&, const table&)```,but only support matrix4,args are tablereturn matrix4
```lua
print("-----transform Matrix only support matrix4--------")
local mat4 = matrix.new(1.0)
mat4 = transform(mat4,set(0,1,0))
print(mat4)

print("-----Scale Matrix only support matrix4--------")
local mat4 = matrix.new(1.0)
mat4 = scale(mat4,set(0.5,0.5,0.2))
print(mat4)

print("-----Rotate Matrix only support matrix4--------")
local col1 = set(1,0,0,0)
local col2 = set(0,1,0,0)
local col3 = set(0,0,1,0)
local col4 = set(0,0,0,1)
local mat4 = set(col1,col2,col3,col4)    --- matrix4  --- also can create mat4 with : matrix.new(1.0) or matrix:new(1.0)
local mat4_rot = rotate(mat4,radians(60),set(0,1,0) )
print(mat4_rot)

print("-----Rotate Matrix only support matrix4,but use table--------")
local mat4_rot = rotate({1,0,0,0, 0,1,0,0, 0,0,1,0, 0,0,0,1},radians(60), {0,1,0})
print(mat4_rot)
```
### determinant() funciton,return float
求矩阵的行列式值,是个重载函数,返回float
* ```determinant(matrix2)```
* ```determinant(matrix3)```
* ```determinant(matrix)```
* ```determinant(table)``` : get a table det, table length must be 4(mat22),9(mat33),16(mat44)

### ident* matrix:
Returns the identity matrix
* ```ident3()``` return matrix3
* ```ident()``` return matrix
* ```ident2()```return  matrix2
### table_ident3()
Returns the identity matrix, return table of identity matrix
* ```table_ident3()``` return matrix3 table
* ```table_ident()``` return matrix table
* ```table_ident2()```return  matrix2 table

### inverse() matrix,overloaded function, 求矩阵的逆，是个重载函数
* ```inverse(const matrix2& )```
* ```inverse(const matrix3& )```
* ```inverse(const matrix& )```
```lua
local mat2_inverse = invert(mat2)
local mat3_inverse = invert(mat3)
local mat4_inverse = invert(mat4)
print(mat2_inverse)
print(mat3_inverse)
print(mat4_inverse)
```
### lookat() return matrix4,used to world space to camera space
创建一个从世界空间到摄像机空间矩阵
```lua
lookat(vector &eye, vector &target , vector &up)
lookat(table &eye, table &target , table &up)
```

### persp() return perspective matrix4 
返回一个投射矩阵
```
persp(float fov, float aspect, float nearplane, float farplane);
```

### transpose() matrix，转置矩阵函数
```lua
transpose(mat4)
```

## matrix from a flat table &&table to matrix 
* ```t_matrix2_mul_matrix2(matrixtable,matrixtable)```  : return matrix2 table , matrix2 table * matrix2 table，矩阵table*矩阵table，返回table类型

* ```t_matrix3_mul_matrix3(matrixtable,matrixtable)```  : return matrix3 table , matrix3 table * matrix3 table，矩阵table*矩阵table，返回table类型

* ```t_matrix_mul_matrix(matrixtable,matrixtable)```    : return matrix table , matrix table * matrix table，矩阵table*矩阵table，返回table类型

* ```table_to_matrix2(matrixtable)```     : convert matrix table to matrix2 type and return matrix2,把矩阵table转换成真正的matrix2类型。返回matrix2

* ```table_to_matrix3(matrixtable)```     : convert matrix table to matrix3 type and return matrix3,把矩阵table转换成真正的matrix3类型。返回matrix3

* ```table_to_matrix(matrixtable)```      : convert matrix table to matrix4 type and return matrix,把矩阵table转换成真正的matrix类型。返回matrix

```lua
print(table_to_matrix2({1,1, 2,2}) )                           --- matrix2
print(table_to_matrix3({1,1,1, 2,2,2, 3,3,3}) )                --- matrix3
print(table_to_matrix({1,1,1,1, 2,2,2,2, 3,3,3,3, 4,4,4,4}) )  --- matrix

print("----- table mat*mat ----")
local table_mat22 = t_matrix2_mul_matrix2({1,2, 3,4},{4,2, 3,1})  -- 22 table matrix * 22 table matrix
local mat22 = table_to_matrix2(table_mat22)                       --- convert to normal matrix2


local table_mat33 = t_matrix3_mul_matrix3({1,2,3, 1,21,31, 21,10,13},{12,1,33, 15,0.8,25, 10,5,7})                                            -- 33 table matrix * 33 table matrix
local mat33 = table_to_matrix3(table_mat33)          -- convert to normal matrix3

local table_mat44 = t_matrix_mul_matrix({1,2,3,4, 1,21,31,13, 123,21,10,13, 76,3,1,5},{12,1,33,56, 15,0.8,10,25, 32,1,323,16, 12,1,323,16})   -- 44 table matrix * 44 table matrix
local mat44 = table_to_matrix(table_mat44)                   --convert to normal matrix


print(mat22)
print(mat33)
print(mat44)

```

### Matrix * vector = vector 
matrix  *  vector , but all of that are table!  用lua table操作矩阵，也就是table就是矩阵，table就是向量
* ```t_matrix_mul_vector4(matrixtable,vectortable)``` :matrix4 table * vector4 table,return vector4 table,矩阵乘以向量，都是用table实现，返回table
* ```t_matrix3_mul_vector(matrixtable,vectortable)``` :matrix3 table * vector table,return vector3 table，矩阵乘以向量，都是用table实现，返回table
* ```t_matrix2_mul_vector2(matrixtable,vectortable)```:matrix2 table * vector2 table,return vector2 table，矩阵乘以向量，都是用table实现，返回table
* ```table_to_vector4(table)``` : return a vector4 type，把table转换成vector4类型，注意这个函数没做类型安全。
* ```table_to_vector(table)``` : return a vector type ，把table转换成vector类型，这个函数没做类型安全。
* ```table_to_vector2(table)``` : return a vector type ，把table转换成vector2类型，这个函数没做类型安全。
```lua
print("------ mat table * vec table -------------")
local vec4_table = t_matrix_mul_vector4({1,2,3,4, 1,21,31,13, 123,21,10,13, 76,3,1,5},{12,1,33,56, 15,0.8,10,25, 32,1,323,16, 12,1,323,16} , {1,2,3,4})    -- 44 table matrix * vec4 table; return table
local vec3_table = t_matrix3_mul_vector({1,2,3, 1,21,31, 21,10,13},{12,1,33, 15,0.8,25, 10,5,7},{1,2,3})                                                   -- 33 table matrix * vec3 table; return table
local vec2_table = t_matrix2_mul_vector2({1,2, 3,4}, {1,2})                                                                                                -- 22 table matrix * vec2 table; return table

local vec4 = table_to_vector4(vec4_table)    --- return vector4 type
local vec3 = table_to_vector(vec3_table)     --- return vector type
local vec2 = table_to_vector2(vec2_table)    --- return vector2 type

print(vec4)
print(vec3)
print(vec2)
```





## astable() 
convert vector vector2 vector4 , matrix2 matrix3 matrix4 type to lua table
```lua
local vec2 = vector2.new(1,1)
local vec3 = vector.new(2,2,2)
local vec4 = vector4.new(1,1,1,1)
astable(vec2)
astable(vec3)
astable(vec4)

local mat2 = matrix2.new(1.0)
local mat3 = matrix3.new(1.0)
local mat4 = matrix.new(1.0)
astable(mat2)
astable(mat3)
astable(mat4)
```
