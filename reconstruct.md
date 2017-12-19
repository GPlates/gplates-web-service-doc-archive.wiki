The 'reconstruct' functions provide the basic reconstruction functionality familiar from the GPlates GUI. These include the ability to 
* return standard reconstructed features (e.g. coastlines, isochrons, tectonic block outlines) from one of the reconstruction models available from the web service)
* reconstruct point coordinates provided as part of the http request
* generate features that track the reconstructed motion of plates through time

---
## reconstruct/reconstruct_points

http GET request to reconstruct points

**usage**
    
    http-address-to-gws/reconstruct/reconstruct_points/points=*points*&plate_id=*anchor_plate_id*&time=*reconstruction_time*&model=*reconstruction_model*
    
**parameters:**

*points* : list of points long,lat comma separated coordinates of points to be reconstructed [Required]

*anchor_plate_id* : integer value for reconstruction anchor plate id [default=0]

*time* : time for reconstruction [required]

*model* : name for reconstruction model [defaults to default model from web service settings]

**returns:**

json list of long,lat reconstructed coordinates

---
## reconstruct/coastlines

http GET request to retrieve reconstructed coastline polygons

**usage**
    
    http-address-to-gws/reconstruct/coastlines/plate_id=*anchor_plate_id*&time=*reconstruction_time*&model=*reconstruction_model*
    
**parameters:**

*anchor_plate_id* : integer value for reconstruction anchor plate id [default=0]

*time* : time for reconstruction [required]

*model* : name for reconstruction model [defaults to default model from web service settings]

**returns:**

json containing reconstructed coastline features

---
## reconstruct/static_polygons

http GET request to retrieve reconstructed static polygons

**usage**
    
    http-address-to-gws/reconstruct/static_polygons/plate_id=*anchor_plate_id*&time=*reconstruction_time*&model=*reconstruction_model*
    
**parameters:**

*anchor_plate_id* : integer value for reconstruction anchor plate id [default=0]

*time* : time for reconstruction [required]

*model* : name for reconstruction model [defaults to default model from web service settings]

**returns:**

json containing reconstructed coastline features

---
## reconstruct/motion_path

http GET request to retrieve reconstructed static polygons

**usage**
    
    http-address-to-gws>/reconstruct/motion_path/seedpoints=*points*&timespec=*time_list*&fixplate=*fixed_plate_id*&movplate=*moving_plate_id*&time=*reconstruction_time*&model=*reconstruction_model*
    
*seedpoints* : integer value for reconstruction anchor plate id [required]

*timespec* : specification for times for motion path construction, in format 'mintime,maxtime,increment' [defaults to '0,100,10']

*time* : time for reconstruction [default=0]

*fixplate* : integer plate id for fixed plate [default=0]

*movplate* : integer plate id for moving plate [required]

*model* : name for reconstruction model [defaults to default model from web service settings]

**returns:**  

json containing reconstructed motion path features
    
---
## reconstruct/reconstruct_feature_collection

http GET request to reconstruct a geojson feature. Each feature will be assigned a plate id and moved back in time using the given reconstruction model. Input must be specified as geojson in the http string, and reconstructed features will be returned in GeoJSON format.

[TODO - currently the 'time' parameter is actually specified as 'geologicage', need to make consistent with other apps]

**usage**
    
    http-address-to-gws>/reconstruct/reconstruct_feature_collection/?time=*reconstruction_time*&feature_collection=*geojson*&idfield=*id_field_name*

**parameters:**

*points* : geojson feature collection to be reconstructed [Required]

*anchor_plate_id* : integer value for reconstruction anchor plate id [default=0]

*geologicage* : time for reconstruction [required]

*model* : name for reconstruction model [defaults to default model from web service settings]

**returns:** 

reconstructed geojson feature collection