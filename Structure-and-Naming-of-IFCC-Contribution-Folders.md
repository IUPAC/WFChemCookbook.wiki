All files needed for a Cookbook contribution are organized in a contribution folder. This document describes the structure of the contribution folder and guidelines for file naming (naming conventions).  An example contribution folder is shown below:

![contrib_folder](https://github.com/IUPAC/WFChemCookbook/assets/540150/69c8a527-51d3-4636-83a0-2db9ed724628)

Contributors should create a short name of their contribution with a suggested max length of 18 characters, using `_` for spaces.  This is then appended to the three character code for the content type being submitted and separated by a `_`.

The list of category names and codes are:
* ingredients: `ing`
* menus: `men`
* recipes: `rec`
* school: `sch`
* standards: `std`
* techniques: `tec`
* utensils: `utn`

Naming convention for the ‘contribution name’:
* `<catcode>_<short_name>`
* From example above: tec_iupac_units_excel

The contribution folder should be named with the contribution name.  Inside the Markdown (MD) or Jupyter Notebook (JN) file should be saved in a folder with the category name appropriate for the contribution (e.g. `techniques` above).  The contribution name should also be used as the name of the MD or JN file with the appropriate extension (`tec_iupac_units_excel.md` above).

Inside the contribution folder supplementary files should be organized similarly to the folder structure above.  If these files are referenced in the MD or JN files they should be done using relative path links (except for videos) as indicated below:

* Files: `‘../files/’ + filename`
* Images: `‘../images/’ + filename`
* Videos: No folder, just use the short YouTube video URL (e.g. https://youtu.be/seKOq-VMJgY)

If there are multiple image files used in the MD or JN file they should be named with the contribution name and appended with `‘_fig1’`, `‘_fig2’`, etc. to give unique names.  Figures 1 and 2 in the example above are named `‘...excel_fig1.png’` and `‘...excel_fig2.png’` respectively.