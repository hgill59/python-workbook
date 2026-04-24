# Modularization and functions

## Reading Material
- [Chapter 18 - Getting started with Django*](https://learning.oreilly.com/library/view/python-crash-course/9781098156664/c18.xhtml#h1-502703c18-0001)
- Chapter 18 - Getting started with Django*
  - creating a virtual environment
  - activating the virtual environment
  - installing django

### Flask Readings
- [(Flask Web Development) Chapter 2 - Basic Application Structure](https://learning.oreilly.com/library/view/flask-web-development/9781491991725/ch02.html#idm140583870814208)

### Pandas Readings
- [(Python for )Chapter 5 - Getting started with pandas](https://learning.oreilly.com/library/view/python-for-data/9781491957653/ch05.html)

### Pygame Readings (optional)
- [Chapter 13 - Aliens! (Pygame)](https://learning.oreilly.com/library/view/python-crash-course/9781098156664/c13.xhtml#h1-502703c13-0001)

## Lesson Plan 1 - Lesson - Introduction to Package managers and Virtual Environments

*Lesson Objective* - Create virtual environments and demonstrate install packages with a package manager.
- Go over [some notes](slide_builds/packages_and_virtualenv_1-export.pdf)

- Go over [pip introduction example](first_pypi_example_start/README.md)
  - creating virtual environments
  - activating/deactivating virtual environments
  - installing packages with pip
  - reading package documentation
- Get them to do an exercise (todo)

## Lesson Plan 2 - Lesson - Using Popular Packages in a Project

*Lesson Objective* - Demonstrate how to use popular packages in a custom project.

- Review the [slides and notes](slides_builds/packages_and_virtualenv_1-export.pdf) from last class
- Finish [pip introduction example](first_pypi_example_start/README.md) if not completed last class.
- Go over [second pypi example start](second_pypi_example_start/README.md)
  - try to get them to read the docs and figure out how to use the package as well.

## Lesson Plan 3 - Lesson - Introduction to Pandas

*Lesson Objective* - Demonstrate how to use Pandas and Matplotlib to visualize data.
- Go over [some notes](slide_builds/packages_and_virtualenv_2_jupyter_and_pandas_fundamentals-export.pdf)

- Go over [fundamental jupyter and pandas example](jupyter_pandas_fundamentals_start/)

  - Get them to do an exercise in the README of the above example

- ideas for future reference:
  - Notes
    - [docs here](https://pandas.pydata.org/docs/user_guide/10min.html)
    - talk about jupyter notebooks and google colab
    - talk about popular libraries to manipulate data
    - talk about why folks use this (keep large model loaded and execute successive cells)
    - talk about where you use this: AI, datascience
      - this is the first step
  - Exmaple ideas
    - get them to load a csv
      - difference between series and dataframe
    - talk about selecting data
      - (optional) loc and iloc (if time permits.)
    - misc
      - indices

## Lesson Plan 4 - Lesson - Introduction to Pandas and Matplotlib

*Lesson Objective* - Same as above.
- go over [some notes](slide_builds/packages_and_virtualenv_3_jupyter_matplotlib_fundamentals-export.pdf):
  - [docs here](https://pandas.pydata.org/pandas-docs/version/0.13.1/visualization.html)
  - talk about how
- Review the example from last class
- Go over [jupyter, pandas, and charts example](jupyter_pandas_matplotlib_example_start): use some potential charts you can use with matplotlib
  - Get them to do an exercise in the README of the above example

- ideas for future reference:
  - example ideas
    - scatter plot

## Lesson Plan 5 - Lesson - Introduction to Flask

*Lession Objective* - Demonstrate how to use Flask to create a simple web application.

- Go over [some notes](slide_builds/packages_and_virtualenv_4_flask-export.pdf):
  - [docs here](https://flask.palletsprojects.com/en/2.3.x/)
  - talk about web development with python
  - why flask is popular
- Go over [flask fundamentals start](flask_fundamentals_start/README.md)
  - Get them to do an exercise in the README of the above example

## Lesson Plan 6 - Lesson - Introduction to Flask Continued

*Lesson Objective* - Same as above.
- Go over [some notes](slide_builds/packages_and_virtualenv_5_flask-export.pdf):
  - [docs here](https://flask.palletsprojects.com/en/2.3.x/)
  - talk about query parameters and how to post data to a flask application
- Go over [flask using query parameters](flask_using_query_parameters_start/README.md)
  - Get them to do an exercise in the README of the above example

## Lesson Plan 7 - Lesson - Introduction to Pygame

*Lesson Objective* - Demonstrate how to use Pygame to create a simple game.

## Lesson Plan 8 - Lesson - Introduction to Pygame Continued

*Lesson Objective* - Same as above.


## Topics to cover
- why packages make programming better
- what is a package registry
- creating/activating/deactivating virtual environemnts
- installing packages.
- reading documentation and where to find it.

- talk about specific packages
  - pygame
    - (Todo)
