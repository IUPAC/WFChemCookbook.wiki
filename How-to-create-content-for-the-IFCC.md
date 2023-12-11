So you use the Cookbook all the time but have found an important topic missing and realize that you are perfect to author a new contribution to the Cookbook.  If this is you, here is how to submit a contribution to the IFCC and what you will get out of your time and effort.

## Criteria for a Contribution
* Focused on topics relative to the chemical sciences.
* Focused on how to improve the FAIRness of chemical data, data processing, descriptive metadata, or chemical data access.
* Topic cannot be a duplicate of an existing Cookbook resource, however, you may submit a different type of resource on the same topic as long as it expands or extends the educational impact of the Cookbook.
* Must fall in one of the following categories (using Cooking as a metaphor for making data FAIRer)
  * _Ingredients_: Data that we can work with, either to supplement research data or integrate with research data (aggregate analyses)
  * _Menus_: Workflows of multiple processing steps making data more FAIR
  * _Recipes_: Single data processing steps that make data more FAIR
  * _(Culinary) School_: Background information on chemical data, chemical representation, for the non-chemist OR background data science, technology stacks, etc. for non-data professionals
  * _Plating (Standards)_: Metadata or data standards, guidelines on how to make standards more FAIR
  * _Techniques_: Fundamental techniques of how you can improve the FAIRness of data, files, websites, etc.
  * _Utensils_: Tools you can use to help you be more FAIR
* Available with an open license (preferably CC BY-SA), so be aware of the license of any resource(s) you might redevelop for a contribution as those licenses must also be open.

## Format of a Contribution
The IFCC has been developed using the [Jupyter Book](https://jupyterbook.org/) (JB) Python package and administered [on GitHub as an open repository](https://github.com/IUPAC/WFChemCookbook).  More details on the development of the Cookbook website can be found here, but the consequence of using JB is that the content needs to be submitted as either [Markdown](https://jupyterbook.org/en/stable/content/myst.html) (.md) files or [Jupyter Notebook](https://jupyterbook.org/en/stable/file-types/notebooks.html) (.ipynb) (not to be confused with Jupyter Book).  The difference between the two is as follows:
* **Markdown files (MD)** are text files that can be written in any text editor using a [syntax](https://commonmark.org/help/tutorial/) that allows the content to be easily converted in HTML (web page format). (See [Creating Markdown Files](Creating-Markdown-Files))
* **Jupyter Notebook (JN)** files are [Python files](https://jupyter.org/) allowing for both text and executable Python code that can be run in the browser via the [Binder](https://mybinder.org/) or [Google Colab](https://colab.research.google.com/) websites. JN files allow for a more interactive user experience but require a knowledge of Python to develop. (See [Creating Jupyter Notebooks](Creating-Jupyter-Notebooks))

## Creating your Contribution
Contributions to the Cookbook must contain at least one MD file or JN file and can include content such as files (text, Word, Excel, etc.), images (.png only), and/or videos (links to YouTube).  All content should be saved into one folder using the [structure outlined here](Structure-and-Naming-of-IFCC-Contribution-Folders).  This is important as it will simplify the addition of your contribution into the main structure of the project.

You contribution folder is just a folder on your computer, however its exact location is important on how you intend to submit your contribution. If you intend to submit your contribution via a [GitHub PR](How-to-Submit-a-Contribution-to-the-IFCC#submit-a-pr-to-the-ifcc-github-repository) then the folder must be part of the local clone of the Cookbook repository.  However, for those that submit via a [GitHub Contribution Issue](How-to-Submit-a-Contribution-to-the-IFCC#submit-a-contribution-issue-to-the-github-repository) the folder can be anywhere on your hard drive.  For options on working with the contribution folder in different pieces of software please see this [document](Software-for-Creating-Jupyter-Notebooks).

