This is a collection of tools for processing the [workspace map](Maps).


## Locative Region Generation
* new_region = **regionBetween**( _region_A_, _region_B_ )
This function generates a new_region that is between the two given regions _region_A_ and _region_B_, as shown in the drawing below.

![Drawing shows new_region between region_A and region_B](http://jimjing.cheesecakepark.net/wikiImage/between.svg)

Note: Input _region_A_ and _region_B_ must be convex. The new_region does not include either _region_A_ or _region_B_. The new_region will be named as: _between_region_A_name_and_region_B_name

* new_region = **regionNear**( _region_A_, _dist_ = 50 )
This function generates a new_region that represents the area near the given _region_A_ within a given distance _dist_ (in pixels), as shown in the drawing below.

![Drawing shows new_region near region_A](http://jimjing.cheesecakepark.net/wikiImage/near.svg)

Note: Input _region_A_ must be convex. The new_region includes _region_A_. The new_region will be named as: _near_region_A_name_dist




## Overlapping region resolution
* new_map = **checkOverlapping**( _map_ )
This function splits up any overlapping regions in a given _map_. _map_ is a list of region objects. Any regions that overlap with others will be split into smaller subregions. Subregions have references to original regions. As shown in the drawing below, region_A and region_B are split into three subregions p_1, p_2, and p_3. p_1 and p_3 have reference to region_A. p_2 and p_3 have reference to region_B. 

![Drawing shows splitting overlapping regions](http://jimjing.cheesecakepark.net/wikiImage/overlap.svg)

## Convex decomposition algorithm
* new_map = **decompose**( _map_ )
This function breaks up any concave regions in a given _map_ into convex subregions, using the MP5 algorithm). Subregions have references to original regions. As shown in the drawing below, region_A and region_B are split into five subregions p_1, p_2, p_3, p_4, and p_5. p_1 and p_2 have reference to region_A. p_3, p_4 and p_5 have reference to region_B.

![Drawing shows decomposing concave regions](http://jimjing.cheesecakepark.net/wikiImage/decomp.svg)