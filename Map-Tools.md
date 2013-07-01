This is a collection of tools for processing the [workspace map](Maps).


## Locative Region Generation
* new_region = **regionBetween**( _region_A_, _region_B_ )
This function generates a new_region that is between the two given regions _region_A_ and _region_B_, as shown in the drawing below.

image here.

Note: Input _region_A_ and _region_B_ must be convex. The new_region does not include either _region_A_ or _region_B_.

* new_region = **regionNear**( _region_A_, _dist_ = 50 )
This function generates a new_region that represents the area near the given _region_A_ within a given distance _dist_ (in pixels), as shown in the drawing below.

image here.

Note: Input _region_A_ must be convex. The new_region includes _region_A_.