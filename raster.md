The raster query function allows users to get data value at a given location on a raster.

##raster/query

**Usage Example**
    
    https://gws.gplates.org/raster/query?lon=-70&lat=34&raster_name=age_grid
    
**parameters:**

*mode* : String specifying the arrangement of domain points on which velocities are calculated. Can
         be 'random_points' for pseudo-random distribution generated using Marsaglia's method, 
         or 'healpix' for an equal area distribution on the sphere [default='random_points']

*N* : parameter controlling number of points. If *domain_type* is 'healpix', then this number specifies 
      the 'Nside' parameter of the healpix scheme, where Npix = 12 * Nside**2. The default value in this 
      case is 64.
      If *domain_type* is 'random_type', then the value of N is taken as the total number of points to be 
      generated across the entire sphere (defaults to 100000).

**returns:**

gpmlz file containing a multipoint feature 

---

