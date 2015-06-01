# Importing Expression Data

As per the old instructions for jActiveModules listed here: http://wiki.cytoscape.org/Presentations/07_Complexes#Identify_perturbed_complexes_using_expression_data:_jActiveModules

In the original version of jActiveModules (for Cytoscape 2.x, http://wiki.cytoscape.org/Presentations/07_Complexes#Identify_perturbed_complexes_using_expression_data:_jActiveModules), the input required gene expression data as well as the p-values from the microarray data. Gene expression data could be imported separately as follows: File → Import → Attribute/Expression Matrix.

In Cytoscape 3, the procedure is slightly different. To import expression data, just use the standard table import (File-Import-Table-File...). There is no separate Attribute/Expression Matrix option in Cytoscape 3. jActiveModules can use any type of expression value - values not on a 0 to 1 scale will be normalized to that scale prior to processing.