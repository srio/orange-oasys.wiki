Pros:
-----
- working with any python
- packs well using pyproject.toml
- installs with condaforge. I did:
```
conda install anaconda::pyqt
pip install silx orange3
```


Cons:
-----
- Orange3 includes all widgets. Should be separeted before cloning and modifiying the canvas for Oasys.
- Downgrades numpy from 2.x to 1.x
- It does not install correctly with pip, problems with Qt WebEngine.
- Downloads 


Converting oasys widgets to orange3 widgets
-------------------------------------------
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
- modify input functions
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




