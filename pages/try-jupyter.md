---
title: Try Jupyter
tags:
- Python
layout: single
classes: wide
---

You access try-jupyter via your web browser; the GUI has essentially 2 sections, 
- a left hand file navigator, where you can select a notebook to work on; or right click to manipulate the list, create new notebooks etc
- and a larger right hand active notebook section, that also has a tabbed view so that you can work on more that one notebook at a time.  The plus (+) symbol opens a new tab, where you select Pyodide to start a new interactive python notebook.  

Notebooks are stored locally; and the location is platform and browser specific, so  quite hard to work with directly.  However, files can be uploaded from the native file system using drag and drop, or the up arrow 'upload' button in the file list window.  Then, when finished saved to the native file system using the 'File `|` Save and Export' on the menu bar.  Note that there is a download option in the file list, right click menu, but that only navigates to a browser specific location, so the menu bar option is the more convenient.

As a starter, launch [try-jupyter](https://jupyter.org/try-jupyter/lab/) then copy and paste these two blocks of code into 2 cells of a new notebook. Then press run all.
```python
import numpy as np
import matplotlib.pylab as plt
```
```python
x = np.array(range(10))
y = x*x
plt.title('A simple Plot')
plt.plot(x, y, '-o')
```
You should then see a nice simple $y = x^2$ plot.

![y = x squared plot](../assets/images/SimplePlotExample.png)