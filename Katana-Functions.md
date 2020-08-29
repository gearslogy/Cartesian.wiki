> set current location type:polymesh
* ```settype("polymesh") ```

> get current location type
* ```gettype() ```
> get input 2 location type, 获取当前节点，第二个输入接口的节点里一个location的type属性
* ```gettype("/root/world/geo/primitive1",1) ```

> get current operator type
* ```getoptype()```

> get current input name
* ```getinputname()```

> get input location path
* ```getinputlocationpath()```

> get output location path
* ```getouputlocationpath()```

> create child named houdini for current cel
* ```createchild("houdini")```

> delete all children
* ```deletechildren()```


> delete child named houdini for current cel
* ```deletechild("houdini")```

> delete self for current cel
* ```deleteself()```

> rename child named "houdini" to "maya" for current cel
* ```renamechild("houdini","maya")```

> copy another location to current child 
* ```copylocation("houdini","/root/world/geo/primitive1",1)```

> stop cooking
* ```stop()```

> del an attrib
* ```deleteattrib("name")```

> clear all attribs
* ```clearattrib()```

> write mesh to disk
```lua
local m = geoself()
savemesh(m,"d:/test.off")
```

> read mesh to katana
```lua
settype("polymesh")
local m = mesh.new()
readmesh(m,"d:/test.off")
attachmesh(m)
```
