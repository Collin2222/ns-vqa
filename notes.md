# How processing works:

1, function-parameter focused rather than predicate logic
- First, the scene is loaded and all attributes are mapped
- attribute mapping looks similar to this:
```
[
    {"color": "blue", "shape": "cube", "size": "large", "material": "metal"},
    {"color": "red", "shape": "sphere", "size": "small", "material": "rubber"},
    {"color": "blue", "shape": "cylinder", "size": "small", "material": "metal"},
    {"color": "green", "shape": "cube", "size": "large", "material": "rubber"}
]
```
then functions are used to query more information:
for example, filter_color[blue] would shrink the list to be:
```
[
    {"color": "blue", "shape": "cube", "size": "large", "material": "metal"},
    {"color": "blue", "shape": "cylinder", "size": "small", "material": "metal"}
]
```

if the overall query is "how many blue cubes are there?"

something similar to this is what would happen:

```
# Program: [scene, filter_color[blue], filter_shape[cube], count]

# Step 1: scene
objects = [all_objects_in_scene]  

# Step 2: filter_color[blue] 
blue_objects = [blue_objects_only]  

# Step 3: filter_shape[cube]
blue_cubes = [blue_cubes_only] 

# Step 4: count
result = len(blue_cubes)  
```


