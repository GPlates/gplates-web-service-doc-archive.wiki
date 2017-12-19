The topology functions can be used with a subset of the available reconstruction models, specifically those that are constructed following the 'continuously closing plates' methodology made possible within the GPlates GUI. The returned plate configurations can be returned either as polygons, or as boundary segments with different boundary types (subduction zone, mid-ocean ridge) defined.
  
---  
## topology/plate_polygons

http GET request to retrieve reconstructed topological plate polygons

**usage**
    
    <http-address-to-gws>/topology/plate_polygons/time=*reconstruction_time*&model=*reconstruction_model*
    
**parameters:**

*time* : time for reconstruction [default=0]

*model* : name for reconstruction model [defaults to default model from web service settings]

**returns:**

json containing reconstructed plate polygon features
  
---
## topology/plate_boundaries

http GET request to retrieve reconstructed topological plate polygons

**usage**
    
    <http-address-to-gws>/topology/plate_boundaries/time=*reconstruction_time*&model=*reconstruction_model*
    
**parameters:**

*time* : time for reconstruction [default=0]

*model* : name for reconstruction model [defaults to default model from web service settings]

**returns:**

json containing reconstructed plate boundary features