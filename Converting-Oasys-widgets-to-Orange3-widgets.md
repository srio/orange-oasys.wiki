
Converting oasys widgets to orange3 widgets
===========================================

- Install orange-oasys addon on orange3
- Change ``import oasys*`` to  ``import orangeoasys*``
- Modify the inputs and outputs: 

```
#
# BEFORE
#
    inputs = [("Surface Data #1", object, "set_input_1"),
              ("Surface Data #2", object, "set_input_2"),
              ]

    outputs = [{"name": "PreProcessor_Data",
                "type": OasysPreProcessorData,
                "doc": "PreProcessor Data",
                "id": "PreProcessor_Data"},
               {"name": "Surface_Data",
                "type": OasysSurfaceData,
                "doc": "Surface Data",
                "id": "Surface_Data"}]

#
# NOW
#

from Orange.widgets.widget import Input, Output

class OWxxx(OWWidget):

...


    class Inputs:
        data1 = Input("Surface Data #1", object)
        data2 = Input("Surface Data #2", object)

    class Outputs:
        data_preprocessor = Output("PreProcessor_Data", OasysPreProcessorData)
        data_surface = Output("Surface Data", OasysSurfaceData)
...

```
- decorate input functions
```

    @Inputs.data1
    def set_input_1(self, data):
...
```
- and change send:
```
# BEFORE:
# self.send("Surface_Data", OasysSurfaceData(...))
# NOW:
self.Outputs.data_surface.send(OasysSurfaceData(...))
```
- Change imports PyQt5 to AnyQt [not yet done]
- Pay attention to ``category`` that is crucial to locate the widget in the appropriated menu




