install python packages using pip
```
pip install shapely
```
```
pip install pyproj
```
create a python file 'calculate_area.py'
```
import pyproj 
import shapely.ops as ops
from shapely.geometry.polygon import Polygon
from functools import partial

geom = Polygon([(76.96291252970695, 11.026296040373847), (76.96407124400139,11.02212582332563), (76.96119926869869,11.023387886255694), (76.96119926869869,11.02576785564238), (76.96291252970695, 11.026296040373847)])
geom_area = ops.transform(
    partial(
        pyproj.transform,
        pyproj.Proj(init='EPSG:4326'),
        pyproj.Proj(
            proj='aea',
            lat1=geom.bounds[1],
            lat2=geom.bounds[3])),
    geom)

# Print the area in m^2
print geom_area.area
```

run that python file
```
python calculate_area.py
```