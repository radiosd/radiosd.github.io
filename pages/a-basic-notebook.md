---
title: A Basic Notebook
tags:
- Python
layout: single
classes: wide
sidebar:
-  title: Jupyter Lite
   text: This is a live Jupyter notebook.<br>The initial view shows the results from the last time, nothing has actually been executed.<br> See also [help](../using-jupyter-notebook) for more information.
-  title: Starting
   text: Press *Run `|` Run All Cells*<br>This runs things in the correct sequence once, producing all initial results correctly.  Note that the first run can take a little time to execute because it has to load all the libraries.<br>But after that it is more responsive.
- title: Experiment
  text:  You can edit cells and re-run to explore the code given.<br>Use shift+enter to execute any new cell and observe the changes.<br><br>Try changing to y = x^3<br>Try adding a line *plt.grid()*<br>Or uncomment the plot title command
---
<iframe
  src="{{ '/j_lab/notebooks/index.html?path=BasicJupyterNB.ipynb&reset' | relative_url }}"
  width="100%"
  height="750px"
  style="border: 1px solid #d0d7de; border-radius: 6px;"
  loading="lazy">
</iframe>
