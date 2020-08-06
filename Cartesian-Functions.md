## vector create method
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
vector2.new(0)
vector2:new()
vector:new()
vector4:new()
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

### table to matrix
```lua
print(table_to_matrix2({1,1, 2,2}) )                           -- matrix2
print(table_to_matrix3({1,1,1, 2,2,2, 3,3,3}) )                -- matrix3
print(table_to_matrix({1,1,1,1, 2,2,2,2, 3,3,3,3, 4,4,4,4}) )  -- matrix
```

