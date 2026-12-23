---
title: Using Jupyter Notebook
tags:
- Python
layout: single
classes: wide
sidebar:
- title: "See Also:"
  text: A basic [notebook](../a-basic-notebook)
---
Each Jupyter notebook is a python script that helps illustrate some idea. It is broken down into cells containing useful logical blocks of code that encapsulate key concepts.  This grouping enables experimentation, changing variables or specific calculation steps, that helps understand the underlying principles.
# Page interaction
When a notebook first loads it simply displays the status of execution when last saved.  It does **not** initially run any cells. Also, while cells can be executed in any order, since cells generally depend on the results from previous ones, it is necessary to first run all cells to get things properly initialised.  
 - Press *Run `|` Run all cells*

Once that is done the experimentation and discovery can begin.
- All cells display an output that is the result of the last statement in the cell
  - Remember all python statements return a result or None; which outputs nothing
- Only one cell is selected at any one time, highlighted by a blue bar on the left hand edge  
- Clicking in the cell allows the content to be edited
  - keystrokes are then entered into the cell and the blue bar changes to orange
  - use the tab key to trigger code completion tips 
  - clicking on another cell shift the selection to that without execution
- contol+enter or shift+enter ends the edit and executes the cell showing the new result
   - control+enter executes the cell retaining the selection
   - shift+enter executes and moves the selection to the next cell
   - useful when any observed changes require calculations covering more than one cell
- The effect of every cell execution is cumulative
   - this is usually useful, but can be lead to confusion
   - e.g. if you change a variable name the old variable name will persist with the old value
   - any subsequent cell retaining the old name will then give an unexpected result
- You can reset all by selecting *Kernel `|` Restart Kernel and Run All Cells*

# Working with notebooks
Notebooks are kept locally in a browser sandbox, and any edits are saves there for that session.  You can revert to the website original using the **Reset / Revert** icon in the notebook toolbar.

You can also use the toolbar to safely download the notebook  via **File `|` Download**. 