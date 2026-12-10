---
title: Try Jupyter
tags:
- Python
layout: single
classes: wide
---
<<<<<<< HEAD
This is quite recent innovation, (visit [try-jupyter](https://jupyter.org/try-jupyter/lab/)), providing an online environment to work with jupyter notebooks.  It comes with the most common scientific libraries pre-installed, notably numpy, pandas, scipy, pillow and matplotlib.  You can easily cut and paste code from others to here or drag and drop local files into the web page.

Provided the code demonstrations are not too computationally intensive it is quite responsive.  I think that it is a great way to share notebooks that I use in training classes and via the blog here.  For more complex requirements, you can also install other pure python libraries using the %pip *magic* command.
# Web interface
=======

>>>>>>> Jupyter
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

<<<<<<< HEAD
![y = x squared plot](../assets/images/SimplePlotExample.png)
# Notebook import and export
The notebook files are sandboxed by the browser and are buried in obscure browser and OS specific locations. This makes it quite difficult to share files between devices or other people.

However local notebooks can be dragged and dropped into the file navigator area and run from there.  Similarly notebooks can saved using the download menu item, that either goes directly to the  downloads folder or optionally to a folder of choice, depending on your browser settings.

While this is fine for individual files, working on multiple files can be rather cumbersome.  Fortunately it is simple to zip them together using your OS file manager, drag and drop the single zip file into the file navigation area and expand the zip from there.  Python has the necessary libraries to help.
- To access the files, unzip them by running a cell containing the code
```python
import zipfile; zipfile.ZipFile('project.zip').extractall('.')
```
- Then to save the files re-zip them using
```python
import shutil; shutil.make_archive('workspace_backup', 'zip', '.')
```
  and download the zip in the usual way and un-zip using the OS file manager
=======
![y = x squared plot](../assets/images/SimplePlotExample.png)
>>>>>>> Jupyter
