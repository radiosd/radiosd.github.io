---
title: Jupyter Notebooks
layout: single
classes: wide
tags:
  - Python
---
Jupyter is a spin off from the original iPython (interactive Python) and hence the ‘py’ spelling and .ipynb notebook file extension. It leveraged the immediate, interpretive nature of Python to provide an interactive, electronic, notebook like computing environment. Since then, the Jupyter project has embraced other programming languages, but for me the primary focus is still Python. 
# Notebooks
Jupyter notebooks are a great way to demonstrate and share technical ideas and there are 2 recent innovations that are interesting.
- **Jupyter Lite** provides a way to embed notebooks into a web page
- **Try Jupyter** is a website providing virtual access to notebooks

Both allow you to view, work and edit Jupyter notebooks without the need for locally installed Python, Jupyter or any of the dependencies. They also come with the most common scientific libraries pre-installed, notably numpy, pandas, scipy, pillow and matplotlib. Provided the code demonstrations are not too computationally intensive it is quite responsive. See using [jupyter notebooks](../pages/using-jupyter-notebook.md). 

Unfortunately it is not regarded as safe to share, via a direct download, a jupyter notebook.  This is sensible as they contain code that you are encouraged to run and as such could be malicious.  This caution is the key difference between to two ideas
- Jupyter Lite allows embedding notebooks into a web page so that a visitor can see and run the code in a safe sand boxed environment using the local browser.
	- I have used this idea to share my notebooks, see [help](../pages/jupyter-lite.md) for more information and this [list](../pages/jupyter-notebooks.md) of available notebooks
- Try Jupyter uses the same mechanism but, users create or upload notebooks to a separate web server and interact with them remotely.
	- See using [try jupyter](../pages/try-jupyter.md)

Also note that using Jupyter Lite to share notebook pages from this website gives great flexibility; since you can save them locally using the Jupyter Lite menu commands and then have the flexibility to investigate further either in a local Jupyter context or using the Try Jupyter remote version.  
