Pros:
-----
- working with any python
- packs well using pyproject.toml
- accepts addons pip-packeted as recommended in PEP 625
- installs well with condaforge (I used python 3.12.8). To install it, after installing miniforge, I did:
```
conda install anaconda::pyqt
pip install orange3
```


Cons:
-----
- Orange3 includes all widgets. Should be separeted before cloning and modifiying the canvas for Oasys.
- Downgrades numpy from 2.x to 1.x
- It does not install correctly with pip, problems with Qt WebEngine.

