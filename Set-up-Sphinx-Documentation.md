Sphinx is a tool that makes it easy to create intelligent and beautiful documentation. It is widely used in almost every open source package in python. Here are the steps to set up the Sphinx Documentation for your project.

## 1. Install

> (condaenv) Music-Recommender|⇒ conda install sphinx

## 2. Setting up the documentation sources

In command line, go to the root directory of your project 

> (condaenv) Music-Recommender|⇒ sphinx-quickstart

## 3. Defining document structure

After finishing `sphinx-quickstart`, under the project directory, it will have a folder named `docs`.
In which you can find the following files and folers

    ├── _build
    │
    ├── _static
    │    
    ├── _templates
    │    
    ├── conf.py
    │    
    ├── index.rst
    │    
    ├── Makefile

We will need to edit `conf.py` and `index.rst`.

1. In `conf.py`: add the sys.path of the folders containing the scripts that we want to show in the documentation

```
# If extensions (or modules to document with autodoc) are in another directory,
# add these directories to sys.path here. If the directory is relative to the
# documentation root, use os.path.abspath to make it absolute, like shown here.
import os
import sys
sys.path.insert(0, os.path.abspath('../src/models/'))
sys.path.insert(0, os.path.abspath('../src/database/'))

```

2. In `index.rst`: add the name of the folder so that the main html can have hyperlink linking to the documentation of each folder

```
Welcome to Music Recommender's documentation!
=============================================

.. toctree::
   :maxdepth: 2
   :caption: Contents:
   
   models
   database
```

3. For each folder, we need to create separate `.rst` file in the same level of `index.rst`, which is under the `docs` folder. In other words, the number of `.rst` we need to create depend on how many folder have the scripts that we want to show in the documentation. In our case, we have two folders. Therefore, we'll need to create two separate `.rst` containing the information shown as below

`models.rst`
```
Recommender Models
=============================

A recommender system using Singular Value Decomposition Method

.. automodule:: svd
   :members:

```

`database.rst`
```
Database
=============================

Database related functions and classes

.. automodule:: schema
   :members:

.. automodule:: insert_data
   :members:

```


## 4. Running the build
To automatically create the documentation html files.

> (condaenv) Music-Recommender|⇒ cd docs

> (condaenv) docs|⇒ make html

The created html documentation files will be in the folder `docs/_build/html`

---
Reference

* [Sphinx Tutorial](http://www.sphinx-doc.org/en/stable/tutorial.html)

