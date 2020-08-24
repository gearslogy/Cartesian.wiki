## Simple : create a mesh and add a float attribute
```lua
local m = mesh.new();
local pt0 = addpoint(m, {0,0,0} );
local pt1 = addpoint(m, {1,0,0} );
local pt2 = addpoint(m, {1,1,0} );
addface(m,pt0,pt1,pt2)

print("current mesh have points num:", npoints(m) )

print("------- Debug current attrib names -------------")
local pnt_attrib_names = pointattribnames(m)
for k,v in ipairs(pnt_attrib_names) do
    print(v)
end
print("------- now add float attrib:foo  -------------")
add_float_pointattrib(m,"foo", 0.0)

print("------- after add attrib:foo -----------")
local pnt_attrib_names = pointattribnames(m)
for k,v in ipairs(pnt_attrib_names) do
    print(v)
end

print("------- change id=0 point attrib value -----------");
set_float_pointattrib(m,"foo",0,100.0); 

for k=1,npoints(m) do
    local id = k-1
    local foo_att_value = get_float_pointattrib(m,"foo",id)
    print("id:",k, "foo:",foo_att_value );
end
```
Console:
```
current mesh have points num:   3
------- Debug current attrib names -------------
v:connectivity
v:point
v:removed
------- now add float attrib:foo  -------------
------- after add attrib:foo -----------
v:connectivity
v:point
v:removed
foo
------- change id=0 point attrib value -----------
id:     1       foo:    100
id:     2       foo:    0
id:     3       foo:    0

```
## change point position 修改点位置
```lua
local m = mesh.new();
local pt0 = addpoint(m, {0,0,0} );
local pt1 = addpoint(m, {1,0,0} );
local pt2 = addpoint(m, {1,1,0} );
addface(m,pt0,pt1,pt2)

-- set ptnum == 1 position
setpos(m,1,set(4,4,4))
print( getpos(m,1) )  -- print ptnum == 1 position

-- set strings position data
local pos_data = { {1,2,3},{4,5,6},{7,8,9} }
print(pos_data)
setposvalues(m,  pos_data)

-- loop and print the position data
for i,d in ipairs( getposvalues(m) ) do
    io.write("ptnum:", i, " ")
    for k,v in ipairs(d) do
        io.write(v," ")
    end
    io.write("\n")
end
```
console:
```
---------- Position test ---------------------
4.000000,4.000000,4.000000
table: 0x0063b730
ptnum:1 pos:1 2 3
ptnum:2 pos:4 5 6
ptnum:3 pos:7 8 9
```




## functions
#### add a point attrib:"foo", default value is "default"，success will return true . 添加一个点foo属性，默认值是"default":
* add_string_pointattrib(mesh, "foo", "default")   

#### set point value of id= 0 . 设置0号点属性foo的值是"master":
* set_string_pointattrib(mesh, "foo", 0 , "master")

#### int attribute operation:
* add_int_pointattrib(mesh, "foo", 100)   
* set_int_pointattrib(mesh, "foo", 0 , 1000)

#### float attribute operation:
* add_float_pointattrib(mesh, "foo", 100.0)   
* set_float_pointattrib(mesh, "foo", 0 , 111.0)

#### get point attribute values,return lua table,获取点属性的值，返回table
* get_string_pointattribvalues(m,"foo");
```lua
local m = mesh.new();
local pt0 = addpoint(m, {0,0,0} );
local pt1 = addpoint(m, {1,0,0} );
local pt2 = addpoint(m, {1,1,0} );
addface(m,pt0,pt1,pt2)
print("----------------add a string attrib, name: foo------------------")
add_string_pointattrib(m,"foo", "default")      -- add the "foo string attrib", default value:"default"
set_string_pointattrib(m,"foo", 0 ,"Master");   -- change first vertex value = "Master"
local getfoovalues = get_string_pointattribvalues(m,"foo");

for k=1,#getfoovalues do
	print(getfoovalues[k]) 
end
```
console output:
```
----------------add a string attrib, name: foo------------------
Master
default
default
```
#### get int tables of attribute "foo",获取点上面的int属性"foo",返回table
* get_int_pointattribvalues(m,"foo");

#### get float tables of attribute "foo"获取点上面的float属性"foo",返回table
* get_float_pointattribvalues(m,"foo");
