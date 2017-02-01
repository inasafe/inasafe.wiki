We can use this code to launch in impact function : 
```
from qgis.utils import iface
from inasafe.safe.gui.analysis_utilities import add_impact_layers_to_canvas, add_debug_layers_to_canvas
from inasafe.safe.impact_function.impact_function import ImpactFunction
from inasafe.safe.test.utilities import load_layer

path = "/Users/etienne/dev/inasafe/data.inasafe.org/West Sumatera"
layer_exp, _ = load_layer(path+"/02 Exposure Data/Sumatera_Population_WGS84.tif")
layer_haz, _ = load_layer(path+"/01 Hazard Data/Padang_EQ_2009_WGS84.tif")
layer_agg = None  # no aggregation
layer_agg, _ = load_layer(path+"/03 Aggregation Data/Padang_Village_Boundary_WGS84.shp")

impact_function = ImpactFunction()
impact_function.hazard = layer_haz
impact_function.exposure = layer_exp
impact_function.aggregation = layer_agg
impact_function.debug_mode = True
result, message = impact_function.prepare()
print result
print message
if False:
    result, message = impact_function.run()
    print result
    print message
else:
    try:
        result, message = impact_function.run()
        print result
        print message
    except Exception:
        pass

add_debug_layers_to_canvas(impact_function)
```